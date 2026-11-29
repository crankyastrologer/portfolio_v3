---
title: removing the overhead — part 2
date: 2026-11
tag: systems
excerpt: "Fusion: when, why and how. The fused Triton decoder runs SmolLM2-135M at 1.71 ms/token — 1.98× faster than the HF graph and 60% of the total-traffic roofline, with exact token parity."
---

## Summary

In [part one](/notes/megakernel-part-1) we noted that the fixed CUDA graph HuggingFace decode step took 3.39 ms/token against a theoretical memory floor of 1.02 ms — only a third as fast. The optimized libraries like vLLM and llama.cpp were faster, but they too only reached less than half.

The problem was we were launching 1,372 kernels per token and around 1,100 of them were elementwise. Each of those kernels runs for only about 1–2 µs, but when we launch thousands of them and each has to do such a small operation, the overhead adds up and meaningfully reduces throughput. So to solve this we fused them all.

The fused Triton decoder now produces the same 50 greedy tokens in 1.71 ms — 1.98× faster, 60% of the total-traffic roofline, exact token parity at 128, 512 and 2048-token prompts.

Now if we break down how those 1.66 ms are saved, things become interesting. The weight GEMVs cost 1.5946 ms before and 1.5906 ms after, a negligible change, even though they now also do the RMSNorm scaling, the residual add, the SiLU, and the sum-of-squares for the next norm. We recovered most of our performance by removing the launches and the host gap.

Which sets up Part 3: once the launches are gone, what remains is a weight stream running at 64% of the weight-only floor, and the missing 36% is ramp, tail, and wave quantization.

## 1. A decode step, drawn to scale

<figure>
  <img src="/images/megakernel/fig7_step_timeline.png" alt="One decode step, drawn to scale" />
  <figcaption>Top: fused Triton, 254 kernels over 1.90 ms. Second: HF CUDA graph, 1,372 kernels over 3.16 ms. Bottom: how kernel time distributes across SM-coverage bands, where coverage is min(blocks, 24)/24 per kernel.</figcaption>
</figure>

As you can see, the HF row looks like a comb. Of its 1,372 kernels, 1,100 are elementwise, and most put one to three thread blocks on a 24-SM GPU. Their individual cost is a fixed ~1.2 µs, and when we are moving such a small amount, most of the cost isn't computing, it is switching.

Due to this it spends 40% of its time running with less than a quarter of the SMs occupied, while the fused step spends 3% of its time there and most of it above 75% occupancy.

## 2. What not to fuse: reductions

A reduction is an operation in which we compute a smaller set of values using all elements of an array. Think mean: we reduce the whole array to one floating output. There are many such reductions:

| stage | reduction |
|---|---|
| RMSNorm | sum(x^2) over 576 elements |
| q/k/v GEMV | over K = 576 |
| attention | online softmax over the KV cache |
| gate/up GEMV | over K = 576 |
| down GEMV | over K = 1,536 |
| SiLU·up | none (elementwise pairing) |

Triton gives a kernel no way to synchronise between CTAs. So if a stage's output must be read by a different block than the one that produced it, the kernel boundary is doing real work. Fusing across it means either recomputing the reduction in every consumer, or materialising the intermediate and paying for a sync. In a one-kernel-per-stage design there is no third option, because there is no grid-wide barrier.

The RMSNorm scale is the smallest possible version of this problem: one scalar, needed by all 30 qkv blocks. Recomputing it in each block costs 100 µs per 30 layers, more than launching a separate kernel to compute it once (+46 µs), which is itself more than having the previous kernel leave it behind (+7 µs). The design that looks most fused is the slowest, and not because the arithmetic is expensive: the 576-element sum is a CTA-wide barrier at the top of every block, so the weight stream waits for the slowest warp before it can use its first tile.

<figure>
  <img src="/images/megakernel/fig9_norm_design.png" alt="Where the RMSNorm reduction lives" />
  <figcaption>The qkv stage, 30 layers, cold-cache microbenchmark with a 256 MB read-only flush. Lower is better.</figcaption>
</figure>

The fix is to move the reduction to the producer. gemv_res already computes y = residual + Wx in its epilogue, so it also writes one partial sum(y_bf16²) per output block. The next kernel sums 18 floats, computes rstd = rsqrt(ss/K + eps), and starts streaming immediately. The cost is 7 µs across 30 layers — 0.4% of the step.

## 3. What one fused layer looks like

Seven kernels per layer instead of ~37–45:

```text
x
├─ qkv_gemv              norm scaling + packed [Wq; Wk; Wv] GEMV     1
├─ rope_kv_append        rotate q, rotate k into cache, copy v        1
├─ split-K attention     partial softmax over KV                       2
├─ gemv_res              o_proj + residual + next-norm partials        1
├─ rms_gate_up_swiglu    norm scaling + gate/up GEMV + SiLU·up         1
└─ gemv_res              down_proj + residual + next-norm partials     1
```

That is 210 of the 254 kernels in a step. The other 44: 30 copy the attention output from fp32 to bf16 (the attention kernel writes fp32), and 14 run once per token - embed_lookup, bump_seq, norm_stats, the final RMSNorm (8 small torch kernels), lm_head, argmax, and one memcpy. The whole thing is captured in one CUDA graph per generated token, and the graph is self-feeding: the final argmax writes the token buffer that embed_lookup reads on the next replay, so there is no host copy and no .item().

You can read more about the choices I took and how I fused in the [kernel comparison](https://github.com/crankyastrologer/megakernel/blob/main/results/phase2_comparison.md).

## 4. Breakdown of the optimizations

<figure>
  <img src="/images/megakernel/fig4_phase2_waterfall.png" alt="Deleting kernels, not making the math faster" />
  <figcaption>Every term is a measured delta from the HF graph to the fused step at 128 tokens. The last bars are measurement accounting: CUPTI inflates kernel durations, and the HF step contains a 0.26 ms host gap.</figcaption>
</figure>

| category | HF graph | fused | delta |
|---|---:|---:|---:|
| weight GEMVs | 1.5946 | 1.5906 | **−0.004** |
| elementwise / other | 1.3297 | 0.0888 | **−1.241** |
| attention | 0.1684 | 0.1955 | +0.027 |
| sampling | 0.0114 | 0.0133 | +0.002 |
| host gap | 0.2563 | ~0 | **−0.256** |
| kernels / step | 1,372 | 254 | **−1,118** |
| **wall** | **3.360** | **1.695** | **−1.665** |

These are the profiler run, 3.360 → 1.695 ms. The 1.71 ms fused headline comes from the verification sweep and is within 1% of it. The HF graph appears with four values in this post: 3.39 is the Part 1 headline, 3.360 is this profiler run, 3.16 is kernel time only in the figure (the step also contains a 0.26 ms host gap), and 3.15/3.19 are the batch sweep, which ran in a separate process.

The weight row is the point. The fused GEMVs absorbed the norm scaling, the residual add, the SiLU·up multiply and the partial-sum epilogue, and cost the same as HF's pure GEMMs. Nothing got faster per byte. **1,118 launches disappeared.**

## 5. What we couldn't fix here

<figure>
  <img src="/images/megakernel/fig5_projection_gap.png" alt="Where the 0.57 ms above the weight floor lives" />
  <figcaption>Solid = weight bytes / 263.5 GB/s. Hatched = measured minus that floor.</figcaption>
</figure>

| projection | MB | floor | measured | % of floor | CTAs | overhead / kernel |
|---|---:|---:|---:|---:|---:|---:|
| gate+up | 106.2 | 0.403 | 0.585 | 69% | 48 | 6.1 µs |
| down | 53.1 | 0.201 | 0.321 | 63% | 18 | 4.0 µs |
| lm_head | 56.6 | 0.215 | 0.291 | 74% | cutlass | — |
| qkv | 33.2 | 0.126 | 0.219 | 57% | 30 | 3.1 µs |
| o_proj | 19.9 | 0.076 | 0.174 | **44%** | **18** | 3.3 µs |
| **total** | 269.0 | **1.021** | **1.590** | **64%** | 121 | **~4 µs** |

Well, there are 2 inefficiencies that are the chief culprits:

- **Wave quantization:** You run the blocks in waves across the SMs. If the number of blocks is not divisible by the number of SMs, some SMs can remain free in the final wave, leading to wasted compute. At 18 CTAs on 24 SMs that is 0.75 of a wave, so 6 SMs stay idle for the whole kernel. qkv at 30 CTAs pays a 6-CTA tail, and only gate+up at 48 CTAs is a clean 2 waves. This assumes one block per SM, which is how these GEMVs are shaped: 32 output rows per block, 4 to 8 warps. If two blocks co-reside on one SM, the tail becomes one SM doing double work instead of a serial second wave, and the kernel still ends when the busiest SM finishes.
- **Remaining overhead of the kernels:** though we have removed the launch overhead, the ramp and tail of the remaining 121 kernels are still there and account for ~0.49 ms of the 0.57 ms gap.

## 6. The elephant in the room: batching

<figure>
  <img src="/images/megakernel/fig8_batch_plane.png" alt="Batch plane" />
  <figcaption>Per-request latency against aggregate decode throughput. Each point is a batch size, from B=1 to B=8; the green star is the fused batch-1 path.</figcaption>
</figure>

| B | HF graph 128 | vLLM 128 | HF graph 2048 | vLLM 2048 |
|---:|---:|---:|---:|---:|
| 1 | 318 tok/s @ 3.15 ms | 350 @ 2.86 | 314 @ 3.19 | 366 @ 2.73 |
| 2 | 551 @ 3.63 | 784 @ 2.55 | 486 @ 4.11 | 651 @ 3.07 |
| 4 | 1,075 @ 3.72 | 1,601 @ 2.50 | 879 @ 4.55 | 1,218 @ 3.29 |
| 8 | 2,139 @ 3.74 | **2,954 @ 2.71** | 1,468 @ 5.45 | **2,051 @ 3.90** |

Each line is one engine. Right is more tokens per second, up is slower per request.

The first thing to notice is that our point is not on either curve. We are at 585 tokens per second with 1.71 ms per request. That is the lowest latency on the chart and also the lowest throughput ceiling. B=1 and B=8 are different problems.

At batch 1 the ordering flips. These are the same 50 tokens on the same GPU, against vLLM's Part 1 numbers:

| prompt | vLLM (ms/token) | fused (ms/token) | ratio |
|---:|---:|---:|---:|
| 128 | 2.30 | 1.71 | **1.35×** |
| 512 | 2.18 | 1.73 | **1.26×** |
| 2048 | 2.41 | 1.99 | **1.21×** |

These ratios use the per-prompt runs from Part 1. The batch sweep above reports vLLM at 2.86 and 2.73 ms for B=1 because it was loaded with max_model_len=2114 across the whole sweep, so the lower, more conservative vLLM number is the fair one. It is also worth saying that vLLM is a general-purpose engine serving any model at any batch size, while this decoder is nine hand-written Triton kernels for one 135M model at batch 1. Read the table as a latency comparison, not a verdict on vLLM.

At B=8 vLLM does 2,954 tokens per second at 128 tokens and 2,051 at 2048. We do 585 and 499, and the fused path is batch-1 by construction: there is no batch dimension to scale. So vLLM is ahead by 5.0× and 4.1×, while still answering every request in a few milliseconds.

The reason is boring. The 269 MB of weights are read once per step whether B is 1 or 8. If weights were the only traffic, B requests per step would give 979 × B tokens per second, so 7,835 at B=8. We get 2,954 instead because the KV cache and attention grow with B as well. At 2048 that still puts vLLM at 63% of the total-traffic roofline, the closest anything in this post gets to the memory roofline once KV is counted.

## 7. What's left, and the Phase 3 target

At 128 tokens the profiled step is:

```text
1.590  weight GEMVs (incl. lm_head)   floor 1.021   -> 64%
0.196  attention                      0.20 at 128, 0.51 at 2048
0.103  everything else (rope, cast, argmax, embed)
-----
1.889  kernel sum      1.695 wall (CUPTI inflates the sum ~11%)
```

The floor at 128 is roughly 1.02 + 0.20 + 0.02 ≈ 1.24 ms. That is the end of the line without cutting bytes.

Phase 3 is three milestones, each an experiment rather than an assumption:

- A. One MLP block in one kernel. rmsnorm → gate/up → SiLU·up → down → residual, 24 CTAs, weights prefetched for the next stage while the current one computes, intermediate kept in shared memory instead of written and read back. Phase 2's version is 0.906 ms of profiled kernel time for 30 layers against a 0.604 ms floor; target ≤ 0.80.
- B. One persistent kernel per decoder layer. Add attention and the KV append; keep the 24 CTAs alive across stages; replace grid barriers with ticketed counters and measure the delta.
- C. The whole model in one cooperative kernel. Barriered first, then replace one g.sync() at a time and report where the gain stops. This is the part where "one megakernel is not enough" gets tested rather than asserted.

If the persistent layer kernel reaches 85% of the weight floor, the arithmetic at 128 tokens is:

```text
weights at 85% of floor   1.021 / 0.85 = 1.20
attention                               0.20
argmax + head norm                      0.02
-----
                                       ~1.42 ms
```

At 2048 the same sum with 0.51 ms of attention gives ~1.73 ms: 72% and 59% of the weight roofline (73% and 70% of total traffic), with the same exact-parity gate. The 1.4 depends on rope and the attention cast moving into the persistent kernel. If they do not, add about 0.07 ms and it is the 1.5 ms case.

The risk is that grid-wide barriers (60–90 of them) and occupancy tails eat the launch savings, and C loses to B. That would still be a useful result: it would put a number on how much of the remaining gap is intrinsic to the weight stream at this model size.

---

## Appendix: how the numbers were measured

**Hardware.** RTX 4060 Laptop, 24 SMs, 32 MB L2, 8 GB GDDR6, inside WSL2 Ubuntu. The display runs on the integrated GPU, so the 4060 is idle outside the benchmarks. The 38 W power cap means clocks are not fixed; every timing run starts with a 0.3 s matmul burn, and clocks are logged.

**Roofline.** A Triton streaming-read kernel over a 512 MB buffer gives 263.5 GB/s at 9022 MHz memory (best of six block/warp configs, median of 50). 269.03 MB of weights / 263.5 GB/s = 1.021 ms floor. Percentages use that denominator; nvidia-smi later reported 7001 MHz after decode runs, so the absolute percentages are conservative.

**Timing.** Fresh decoder per measurement, 10 warm-up steps discarded, 50 measured steps, one CUDA event pair per step, one synchronise at the end. Median and p95 over the 50. Graph capture, prefill, and the first replay are outside the timed region. The full-step loop does not flush L2 per step: the weights are 269 MB against a 32 MB L2, so each step is effectively cold, but the last ~32 MB can be resident.

**Profiling.** torch.profiler with CUDA activity, 5 steps, exported as a chrome trace. CUPTI inflates kernel durations by ~10% under WSL, so kernel sums exceed wall time; use the trace for attribution and the events for the headline. nsys produces a report with no CUDA kernel data in this WSL2 setup.

**Parity.** Fused vs manual eager, 50 greedy tokens, prompts of 128, 512 and 2048 tokens. First mismatch is None in all three. This is a strong gate, not a proof for every input.

**Batch sweep caveat.** vLLM was loaded with max_model_len=2114 for the whole B=1..8 sweep, so its B=1 numbers (2.86/2.73 ms) differ from the Part 1 per-prompt runs (2.30/2.41 ms). Use the within-sweep trend, not the absolute B=1 value. The fused points come from the main decoder harness rather than this sweep.

**Reproduce.**

```bash
.venv/bin/python tests/test_fused_parity.py          # 50-token exact gate
.venv/bin/python scripts/phase2_verify.py \
    --prompt-lengths 128,512,2048 --steps 50 \
    --modes graph,graph_fused --json results/phase2_verify.json
.venv/bin/python scripts/make_phase2_figures.py      # figures 4-9
./scripts/run_batch_vllm.sh --batches 1,2,4,8 \
    --prompt-lengths 128,512,2048 --json results/batch_vllm.json
```

Code and raw results: [github.com/crankyastrologer/megakernel](https://github.com/crankyastrologer/megakernel). Code paths: `kernels/triton/decode.py`, `bench/fused.py`, `bench/fastattn.py`. Docs: [phase2 notebook](https://github.com/crankyastrologer/megakernel/blob/main/results/phase2_notebook.md), [kernel comparison](https://github.com/crankyastrologer/megakernel/blob/main/results/phase2_comparison.md), [verification protocol](https://github.com/crankyastrologer/megakernel/blob/main/results/phase2_verification.md), [figure notes](https://github.com/crankyastrologer/megakernel/blob/main/results/figures_phase2.md).

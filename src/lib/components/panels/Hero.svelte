<script lang="ts">
  import Pulse from '../base/Pulse.svelte';
  import { LINKS } from '$lib/data';
  let { onContact }: { onContact: () => void } = $props();
</script>

<section class="cd-hero">
  <div class="cd-hero-top">
    <span class="cd-hero-tag">// ansh-verma.about()</span>
    <span class="cd-hero-status">
      <Pulse />
      shipping @ LivePerson
    </span>
  </div>
  <h1 class="cd-h1">
    i build <span class="cd-accent">inference</span> servers and<br />
    <span class="cd-accent">evals</span> that judge agent traces —<br />
    down to the <span class="cd-accent">cuda kernels</span>.
  </h1>
  <p class="cd-sub">
    ML engineer, 1.5 years in. Recent work: beating vLLM at batch 1 on a small
    model with fused kernels (Part 2), an open-source OpenAI-compatible inference
    server, and Judge-as-a-Service at LITT. Open to roles. India or remote.
  </p>
  <div class="cd-cta-row">
    <a class="cd-cta cd-cta-primary" href={LINKS.resume} target="_blank" rel="noreferrer">cat resume.pdf<span class="cd-arr">→</span></a>
    <button class="cd-cta" onclick={onContact}>./contact</button>
  </div>
</section>

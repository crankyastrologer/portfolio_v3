<script lang="ts">
  import { LINKS, NOTES } from '$lib/data';

  const tags = ['all', ...Array.from(new Set(NOTES.map(n => n.tag)))];
  let activeTag = $state('all');
  let filtered = $derived(activeTag === 'all' ? NOTES : NOTES.filter(n => n.tag === activeTag));

  const blogLd = $derived(JSON.stringify({
    '@context': 'https://schema.org',
    '@type': 'Blog',
    name: 'Ansh Verma — notes',
    url: `${LINKS.site}/notes`,
    description: 'Notes on LLM inference, CUDA kernels, evaluation, and systems engineering.',
    blogPost: NOTES.map(n => ({
      '@type': 'BlogPosting',
      headline: n.title,
      description: n.excerpt,
      url: `${LINKS.site}/notes/${n.slug}`,
      datePublished: `${n.t.replace('.', '-')}-01`,
      keywords: n.tag,
      author: { '@type': 'Person', name: 'Ansh Verma', url: LINKS.site },
    })),
  }));
</script>

<svelte:head>
  <title>notes — Ansh Verma</title>
  <meta name="description" content="Notes on LLM inference, CUDA kernels, evaluation, and systems engineering." />
  <link rel="canonical" href="{LINKS.site}/notes" />

  <meta property="og:type"        content="website" />
  <meta property="og:site_name"   content="Ansh Verma" />
  <meta property="og:url"         content="{LINKS.site}/notes" />
  <meta property="og:title"       content="notes — Ansh Verma" />
  <meta property="og:description" content="Notes on LLM inference, CUDA kernels, evaluation, and systems engineering." />
  <meta property="og:image"       content="{LINKS.site}/og.png" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta property="og:image:alt"   content="notes — Ansh Verma" />

  <meta name="twitter:card"        content="summary_large_image" />
  <meta name="twitter:title"       content="notes — Ansh Verma" />
  <meta name="twitter:description" content="Notes on LLM inference, CUDA kernels, evaluation, and systems engineering." />
  <meta name="twitter:image"       content="{LINKS.site}/og.png" />
  <meta name="twitter:image:alt"   content="notes — Ansh Verma" />

  {@html `<script type="application/ld+json">${blogLd}<\/script>`}
</svelte:head>

<main class="notes-index">
  <header class="notes-index-head">
    <div class="notes-index-kicker">// writing</div>
    <h1 class="notes-index-title">notes<span class="cd-accent">/</span></h1>
    <p class="notes-index-sub">
      Longer-form notes on inference infrastructure, CUDA kernels, evaluation,
      and the systems in between. Mostly things I had to measure to understand.
    </p>

    <div class="notes-filters" role="tablist" aria-label="filter notes by tag">
      {#each tags as tag}
        <button
          class="notes-filter"
          class:is-active={activeTag === tag}
          role="tab"
          aria-selected={activeTag === tag}
          onclick={() => activeTag = tag}
        >{tag}</button>
      {/each}
      <span class="notes-count">{filtered.length} {filtered.length === 1 ? 'entry' : 'entries'}</span>
    </div>
  </header>

  <div class="notes-list">
    {#each filtered as n}
      <a class="notes-card" href="/notes/{n.slug}" data-sveltekit-preload-data="hover">
        <div class="notes-card-meta">
          <span class="notes-card-date">{n.t}</span>
          <span class="notes-card-tag">{n.tag}</span>
        </div>
        <h2 class="notes-card-title">{n.title}</h2>
        <p class="notes-card-excerpt">{n.excerpt}</p>
        <span class="notes-card-cta">read<span class="cd-arr">→</span></span>
      </a>
    {/each}
  </div>

  {#if filtered.length === 0}
    <p class="notes-empty">no notes in this tag yet.</p>
  {/if}
</main>

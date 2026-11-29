<script lang="ts">
  import { page } from '$app/state';
  import { NOTES, LINKS } from '$lib/data';
  import ContactModal from '$lib/components/overlays/ContactModal.svelte';
  let { children } = $props();
  let contactOpen = $state(false);

  let isIndex = $derived(page.url.pathname.replace(/\/$/, '') === '/notes');
  let meta    = $derived((page.data as any)?.metadata as Record<string, string> | undefined);
  let slug    = $derived((page.data as any)?.slug as string | undefined);
  let others  = $derived(NOTES.filter(n => n.slug !== slug).slice(0, 3));
</script>

<div class="note-shell">
  <header class="note-nav">
    <a href="/" class="note-back">← ansh.site</a>
    {#if isIndex}
      <span class="note-bcrumb">
        <span class="note-dim">/</span>
        <span>notes</span>
      </span>
    {:else if meta}
      <span class="note-bcrumb">
        <span class="note-dim">/</span>
        <a href="/notes" class="note-bcrumb-link">notes</a>
        <span class="note-dim"> /</span>
        <span>{slug}</span>
      </span>
    {/if}
  </header>

  {#if isIndex}
    {@render children()}

    <footer class="note-footer notes-index-footer">
      <hr class="note-rule" />
      <div class="note-byline">
        <span>ansh verma</span>
        <span class="note-dim">· writing about systems</span>
      </div>
      <button class="note-reply note-reply-btn" onclick={() => contactOpen = true}>
        thoughts? send a note →
      </button>
      <p class="note-contact-alt">
        or email <a href="mailto:{LINKS.email}">{LINKS.email}</a>
      </p>
    </footer>
  {:else}
    <article class="note-article">
      {#if meta}
        <div class="note-meta">
          <span class="note-date">{meta.date}</span>
          <span class="note-tag">{meta.tag}</span>
        </div>
        <h1 class="note-title">{meta.title}</h1>
        {#if meta.excerpt}
          <p class="note-excerpt">{meta.excerpt}</p>
        {/if}
        <hr class="note-rule" />
      {/if}

      <div class="note-body">
        {@render children()}
      </div>
    </article>

    <footer class="note-footer">
      <hr class="note-rule" />

      <div class="note-byline">
        <span>ansh verma</span>
        {#if meta?.date}<span class="note-dim">· {meta.date}</span>{/if}
      </div>

      <button class="note-reply note-reply-btn" onclick={() => contactOpen = true}>
        thoughts? send a note →
      </button>
      <p class="note-contact-alt">
        or email <a href="mailto:{LINKS.email}">{LINKS.email}</a>
      </p>

      {#if others.length}
        <div class="note-more-head">more notes</div>
        <div class="note-more">
          {#each others as n}
            <a class="note-more-item" href="/notes/{n.slug}" data-sveltekit-preload-data="hover">
              <span class="note-tag">{n.tag}</span>
              <span class="note-more-title">{n.title}</span>
            </a>
          {/each}
        </div>
        <a class="note-more-all" href="/notes">all notes →</a>
      {/if}

      <a href="/" class="note-back" style="margin-top: 32px; display: inline-block;">← ansh.site</a>
    </footer>
  {/if}
</div>

<ContactModal open={contactOpen} onClose={() => contactOpen = false} />

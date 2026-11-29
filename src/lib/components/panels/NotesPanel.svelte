<script lang="ts">
  import { NOTES } from '$lib/data';
</script>

<div class="cd-panel">
  <div class="cd-panel-head">
    <span class="cd-panel-title">notes/</span>
    <span class="cd-dim">{NOTES.length} entries</span>
  </div>
  <div class="cd-notes">
    {#each NOTES.slice(0, 4) as n}
      <a class="cd-note" href="/notes/{n.slug}" data-sveltekit-preload-data="hover">
        <span class="cd-dim cd-note-t">{n.t}</span>
        <span class="cd-note-title">{n.title}</span>
        <span class="cd-tag">{n.tag}</span>
        <span class="cd-note-arr">→</span>
      </a>
    {/each}
    <a class="cd-notes-all" href="/notes" data-sveltekit-preload-data="hover">
      all notes <span class="cd-arr">→</span>
    </a>
  </div>
</div>

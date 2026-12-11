<script>
  let { children } = $props();
</script>

<!-- Two-line min-height holds the slot open between cues so the article
     text below doesn't shift as captions come and go. -->
<p class="min-h-[2lh]">{@render children?.()}</p>

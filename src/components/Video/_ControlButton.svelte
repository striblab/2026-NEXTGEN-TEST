<!--
@component
Bare icon button for the video controls; contrast comes from the overlay's
bottom gradient, not a box. `label` is the accessible name —
the icon passed as children must be `aria-hidden`. The layers around it
ignore pointer events, so the button opts back in.
-->

<script>
  /**
   * @type {{
   *   label: string;
   *   onClick: () => void;
   *   class?: string;
   *   children: import('svelte').Snippet;
   * }}
   */
  let { label, onClick, class: className = "", children } = $props();
</script>

<button
  type="button"
  aria-label={label}
  class="pointer-events-auto rounded-md w-10 h-10 flex justify-center items-center focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-text-reversed {className}"
  onclick={onClick}
>
  {@render children()}
</button>

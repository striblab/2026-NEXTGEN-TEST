<!--
@component
One part in the desktop rail: a 3px highlight line beside the "PART N"
eyebrow and the part title. Three states:
- current: green line (or `highlightColor`), semibold,
  `aria-current="page"`; not a link, since it would only reload this page
- other: a link in tertiary gray that turns primary on hover
- unpublished (`href: null`): greyed, non-interactive text
-->

<script>
  /**
   * @type {{
   *   part: import("./TableOfContents.svelte").SeriesPart;
   *   isCurrent: boolean;
   *   highlightColor?: string;
   * }}
   */
  let { part, isCurrent, highlightColor } = $props();
</script>

{#snippet contents(/** @type {string} */ textClass)}
  <!-- relative lifts the line above the list's absolutely positioned track -->
  <span
    class="relative w-[3px] shrink-0 self-stretch rounded-full {isCurrent &&
    !highlightColor
      ? 'bg-brand-02'
      : ''}"
    style:background-color={isCurrent ? highlightColor : undefined}
  ></span>
  <span class="flex min-w-0 flex-1 flex-col gap-2 pt-1 {textClass}">
    <span class="typography-utility-label-small-caps">{part.eyebrow}</span>
    <span
      class={isCurrent
        ? "typography-utility-label-semibold-medium"
        : "typography-utility-label-medium"}
    >
      {part.label}
      {#if !isCurrent && !part.href}
        <span class="sr-only">(coming soon)</span>
      {/if}
    </span>
  </span>
{/snippet}

{#if isCurrent}
  <span aria-current="page" class="flex gap-3">
    {@render contents("text-text-on-light-primary")}
  </span>
{:else if part.href}
  <a
    href={part.href}
    class="group flex gap-3 rounded-sm focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-border-state-focus"
  >
    {@render contents(
      "text-text-on-light-tertiary group-hover:text-text-on-light-primary",
    )}
  </a>
{:else}
  <span class="flex gap-3">
    {@render contents("text-text-state-disabled-on-light")}
  </span>
{/if}

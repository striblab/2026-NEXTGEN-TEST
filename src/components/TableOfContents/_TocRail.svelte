<!--
@component
Desktop (`lg`+) layout of TableOfContents: an optional series header over a
vertical list of `_TocItem`s, with a faint 3px track running the list's full
height behind the current part's highlight.
-->

<script>
  import TocItem from "./_TocItem.svelte";

  /**
   * @type {{
   *   series: import("./TableOfContents.svelte").Series;
   *   currentId: string;
   *   hasHeader?: boolean;
   *   hasDescription?: boolean;
   *   highlightColor?: string;
   * }}
   */
  let {
    series,
    currentId,
    hasHeader = true,
    hasDescription = false,
    highlightColor,
  } = $props();
</script>

<div class="flex w-[196px] flex-col gap-5">
  {#if hasHeader}
    <div class="flex flex-col gap-2">
      <p
        class="typography-utility-text-regular-x-large text-text-on-light-primary text-balance"
      >
        {series.title}
      </p>
      {#if hasDescription}
        <p
          class="typography-utility-text-regular-x-small text-text-on-light-secondary"
        >
          {series.description}
        </p>
      {/if}
    </div>
  {/if}

  <ol
    class="relative flex flex-col gap-4 before:absolute before:inset-y-0 before:left-0 before:w-[3px] before:rounded-full before:bg-border-on-light-strong-02/10"
  >
    {#each series.parts as part (part.id)}
      <li>
        <TocItem
          {part}
          isCurrent={part.id === currentId}
          {highlightColor}
        />
      </li>
    {/each}
  </ol>
</div>

<!--
@component
Below-`lg` layout of TableOfContents: a 54px disclosure bar that opens a
scrollable list over the content beneath it. The bar drops its top border
once it sticks to the top of the viewport, and casts a shadow while stuck
or open. The panel lists every part except the current one. Closes
on Escape, an outside click, or focus leaving it; following a link leaves
the page.
-->

<script>
  import ChevronIcon from "./_ChevronIcon.svelte";

  /**
   * @type {{
   *   parts: import("./TableOfContents.svelte").SeriesPart[];
   *   label: string;
   *   eyebrow: string;
   *   stickyTop?: number;
   * }}
   */
  let { parts, label, eyebrow, stickyTop = 0 } = $props();

  const panelId = $props.id();

  let isOpen = $state(false);
  let isStuck = $state(false);
  let isElevated = $derived(isOpen || isStuck);

  /** @type {HTMLElement | null} */
  let container = $state(null);
  /** @type {HTMLButtonElement | null} */
  let toggleButton = $state(null);

  $effect(() => {
    if (!container) return;
    const element = container;
    // Insetting the root's top edge by the sticky offset (+1px) means a stuck
    // bar is never fully inside it; one merely partway on screen still sits
    // below that line, which the rect check rules out.
    const observer = new IntersectionObserver(
      ([entry]) => {
        isStuck =
          entry.intersectionRatio < 1 &&
          entry.boundingClientRect.top <= stickyTop + 1;
      },
      { rootMargin: `-${stickyTop + 1}px 0px 0px 0px`, threshold: [1] },
    );
    observer.observe(element);
    return () => observer.disconnect();
  });

  function handleToggle() {
    isOpen = !isOpen;
  }

  /** @param {MouseEvent} event */
  function handleWindowClick(event) {
    // The path is fixed at dispatch. By now the toggle may have re-rendered
    // the chevron, detaching the clicked node, so contains() would say no.
    if (isOpen && container && !event.composedPath().includes(container)) {
      isOpen = false;
    }
  }

  /**
   * Closes the panel when keyboard focus leaves the component, so focus
   * can't land on body content hidden beneath the open panel.
   * @param {FocusEvent} event
   */
  function handleFocusOut(event) {
    const nextFocus = /** @type {Node | null} */ (event.relatedTarget);
    if (isOpen && nextFocus && !container?.contains(nextFocus)) {
      isOpen = false;
    }
  }

  /** @param {KeyboardEvent} event */
  function handleWindowKeydown(event) {
    if (isOpen && event.key === "Escape") {
      isOpen = false;
      toggleButton?.focus();
    }
  }
</script>

<svelte:window onclick={handleWindowClick} onkeydown={handleWindowKeydown} />

<div
  bind:this={container}
  onfocusout={handleFocusOut}
  class="relative bg-background-light-default {isElevated
    ? 'shadow-global'
    : ''}"
>
  <button
    bind:this={toggleButton}
    type="button"
    aria-expanded={isOpen}
    aria-controls={panelId}
    onclick={handleToggle}
    class="flex w-full items-center justify-between p-4 gap-4 border-b border-border-on-light-subtle-02 px-4 text-left text-text-on-light-primary focus-visible:outline-2 focus-visible:-outline-offset-2 focus-visible:outline-border-state-focus md:px-6 {isStuck
      ? ''
      : 'border-t'}"
  >
    <span class="flex min-w-0 flex-1 flex-col gap-1">
      <span class="typography-utility-label-small-caps">{eyebrow}</span>
      <span class="typography-utility-label-semibold-medium">{label}</span>
    </span>
    <span class="shrink-0 text-icon-on-light-primary">
      <ChevronIcon direction={isOpen ? "up" : "down"} />
    </span>
  </button>

  <!-- Clips only the top edge, so the panel slides out from under the bar
       while its shadow still shows on the other three sides. -->
  <div
    class="pointer-events-none absolute inset-x-0 top-full [clip-path:inset(0_-32px_-32px_-32px)]"
  >
    <!-- Opening shows the panel at once, so its links are focusable from the
         first frame; closing transitions visibility too, holding it visible
         until the slide ends and then dropping it from the tab order. Open
         eases out and close eases in, as on startribune.com's dropdown. -->
    <ol
      id={panelId}
      class="pointer-events-auto max-h-[300px] overflow-y-auto bg-background-light-default shadow-global motion-reduce:transition-none [scrollbar-color:var(--color-icon-state-disabled-on-light)_transparent] [scrollbar-width:thin] {isOpen
        ? 'visible translate-y-0 transition-[translate] duration-[600ms] ease-out'
        : 'invisible -translate-y-full transition-[translate,visibility] duration-[350ms] ease-in'}"
    >
      {#each parts as part (part.id)}
        <li class="px-4 md:px-6">
          {#if part.href}
            <a
              href={part.href}
              class="flex h-[54px] items-center border-b border-border-on-light-subtle-01 typography-utility-label-medium text-text-on-light-primary focus-visible:outline-2 focus-visible:-outline-offset-2 focus-visible:outline-border-state-focus"
            >
              {part.eyebrow}: {part.label}
            </a>
          {:else}
            <span
              class="flex h-[54px] items-center border-b border-border-on-light-subtle-01 typography-utility-label-medium text-text-state-disabled-on-light"
            >
              {part.eyebrow}: {part.label}
              <span class="sr-only">&nbsp;(coming soon)</span>
            </span>
          {/if}
        </li>
      {/each}
    </ol>
  </div>
</div>

<!--
@component
### TableOfContents component
Series navigation: links the parts of a multi-part series, each its own
article page. Renders a sticky dropdown bar below `lg`, and a static
vertical rail on `lg` and up. Both layouts are in the prerendered HTML;
CSS breakpoints pick one, so server and client markup always agree.

The current article's label is bolded and isn't a link. Other articles in
the series whose `href` is `null` aren't published yet: they show greyed
and non-interactive.

`currentId` sets which label is bolded: pass this article's `id` from
`src/data/series.json`. Hardcode it per project.

#### Placement
Place this component in the same `Grid` as the article body. These classes
put the rail in the left gutter on desktop, with some additional right
margin on desktop devices:
`additionalClasses="grid-row-full lg:[grid-column:full-start/col-start_4] lg:row-start-1 lg:justify-self-end lg:mr-6 xl:mr-[116px]"`

#### Properties
- `series`: { title, description?, parts: SeriesPart[] } — e.g. `src/data/series.json`.
  Each part is `{ id, eyebrow, label, href }`; `href` is an absolute URL or `null`.
- `currentId`: string — required: the part this page is. Renders nothing
  if it matches no part.
- `showHeader`: boolean — rail header with the series title (default true).
- `showDescription`: boolean — rail description (default: on when
  `series.description` is set).
- `highlightColor`: string — any CSS color for the current part's line in
  the desktop rail, e.g. `"#c8102e"` or `"var(--color-cobalt-blue-500)"`
  (default: the `brand-02` green).
- `stickyTop`: number — px of site chrome the bar sticks beneath (default 0).
- `additionalClasses`: string — placement classes for the `<nav>`.

#### Example
```svelte
<Grid>
  <TableOfContents
    {series}
    currentId="part-1"
    additionalClasses="grid-row-full lg:[grid-column:full-start/col-start_4] lg:row-start-1 lg:justify-self-end lg:mr-6 xl:mr-[116px]"
  />
  <GridRow variant="inline" additionalClasses="gap-y-5 lg:row-start-1">
    …
  </GridRow>
</Grid>
```
-->

<script module>
  /**
   * @typedef {Object} SeriesPart
   * @property {string} id Stable key, e.g. "part-2".
   * @property {string} eyebrow e.g. "Part 2".
   * @property {string} label The part's title.
   * @property {string | null} href Absolute URL, or null if unpublished.
   */

  /**
   * @typedef {Object} Series
   * @property {string} title
   * @property {string} [description]
   * @property {SeriesPart[]} parts
   */
</script>

<script>
  import TocRail from "./_TocRail.svelte";
  import TocDropdown from "./_TocDropdown.svelte";

  /**
   * @type {{
   *   series: Series;
   *   currentId: string;
   *   showHeader?: boolean;
   *   showDescription?: boolean;
   *   highlightColor?: string;
   *   stickyTop?: number;
   *   additionalClasses?: string;
   * }}
   */
  let {
    series,
    currentId,
    showHeader = true,
    showDescription,
    highlightColor,
    stickyTop = 0,
    additionalClasses = "",
  } = $props();

  let current = $derived(series.parts.find((part) => part.id === currentId));
  let otherParts = $derived(
    series.parts.filter((part) => part.id !== currentId),
  );
  let hasDescription = $derived(
    Boolean(series.description) && (showDescription ?? true),
  );
</script>

{#if current}
  <nav
    aria-label="{series.title}: series navigation"
    class="sticky z-100 self-start lg:static {additionalClasses}"
    style:top="{stickyTop}px"
  >
    <div class="hidden lg:block">
      <TocRail
        {series}
        {currentId}
        hasHeader={showHeader}
        {hasDescription}
        {highlightColor}
      />
    </div>
    <div class="lg:hidden">
      <TocDropdown
        parts={otherParts}
        label="{current.eyebrow}: {current.label}"
        eyebrow={series.title}
        {stickyTop}
      />
    </div>
    <!-- Unsticks Arc's site header (and the dev shell's copy) so the TOC
         owns the top edge. Nested <style> skips Svelte scoping and the CSS
         prefixer, which would confine a normal block to #proj-body. -->
    <style>
      #global-header {
        position: static;
      }
    </style>
  </nav>
{/if}

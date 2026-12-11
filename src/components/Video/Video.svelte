<!--
@component
### Video component
Native `<video>` playing Arc-hosted progressive MP4(s) over CloudFront. Fully
prop-driven: pass a `sources` ladder (+ `poster` / `aspectRatio`) resolved at
build time by `scripts/resolve-video.js`, which writes one `<uuid>.json` per
video whose keys are these props — so you spread it straight in:
`<Video {...someClip} />`.

The browser loads the first `<source>` whose media query matches (smallest file
covering the viewport), else the no-media fallback: responsive payload that works
from prerendered HTML — no JS selection, no adaptive-bitrate ramp.

#### Optional properties
- `sources`: Array<{ src: string; media?: string; width?: number; height?: number }>
  — MP4 renditions; the browser picks the first whose `media` matches, else the
  no-`media` fallback. Keys on CSS px, not device px (high-DPR screens get a
  slightly softer file — the trade for the data saving on an ambient loop). The
  fallback's `width`/`height` become the element's attributes, so the box keeps
  its shape even if the CMS strips the inline `aspect-ratio`.
- `poster`: string — still shown before playback (Arc promo_image). Baked into
  the prerendered HTML so there's no blank flash above the fold.
- `aspectRatio`: string — e.g. "9 / 16". Reserves the box, so no layout shift.
- `description`: string — what the clip shows (Arc's description, already in
  the resolved JSON). The `<video>`'s accessible name. A bare clip
  (`showControls={false}`) without one is hidden from screen readers as
  decorative.
- `showControls`: boolean — `true` (default) layers the overlay on the video
  (mute and play-pause along the bottom edge, a progress bar beneath them,
  replay in place of play once a non-looping clip ends) and renders captions
  below it. `false` drops both, leaving the bare video — the
  ambient/background-loop case. Either way the clip sits in a `<figure>`,
  with `credit` as its caption.
- `showPauseControl`: boolean — on a bare video (`showControls={false}`),
  still render a lone play/pause button (default true). WCAG 2.2.2 requires a
  way to stop motion that runs past five seconds, and it is the only way to
  start a clip whose autoplay the browser blocked.
- `containerStyles`: string — classes on the wrapper around the video. Pass `""`
  for a full-bleed ambient clip.
- `shouldLoop`: boolean — loop playback continuously (default false). A clip
  that doesn't loop shows the replay control, if `showControls` is on.
- `credit`: string — caption text.
- `hasCenteredCaption`: boolean — center the credit text (default false). Useful
  on a full-bleed clip, where a left-aligned caption sits on the viewport edge.
- `autoplayInView`: boolean — play/pause as it scrolls in/out of view (default true).
- `autoplayThreshold`: number 0-1 — how far up the viewport the video's top
  edge must travel before `autoplayInView` starts it, as a fraction of the
  viewport height (0.5 = mid-screen). It pauses once it's fully above the
  viewport or its top drops back below that line. Default `0`: play as soon as
  any part scrolls in. Independent of the video's height, so a clip taller
  than the screen still triggers.
- `parsedCaptions`: Array<{ start: number; end: number; text: string }> — VTT cues
  pre-parsed at build time by `resolve-video.js`. Drives the `activeCaption` derived
  (the cue text for the current playback moment).
- `isAboveFold`: boolean — the clip is on screen at load, e.g. the hero
  (default false). Renders `preload="auto"`, so it buffers from the
  prerendered HTML and starts as soon as the component hydrates. Otherwise
  the clip renders `preload="none"` and downloads nothing until it nears the
  viewport.
- `preloadMargin`: string — how far outside the viewport a below-the-fold clip
  starts buffering, as an IntersectionObserver `rootMargin` (px or %). Default
  `"200%"` (two viewports).

#### Getting Arc video data
To generate the data this component expects from an Arc Video Center asset, find your asset's UUID {@link https://startribunemedia.arcpublishing.com/videocenter/x/vodxsearch here}.
Then from the CLI, use the command:

```
npm run resolve:video YOURUUID
```

This places a JSON named after your UUID in the src/data directory.
Import that file into the Video.svelte's parent component, and spread its attributes
over your Video.svelte instance as in the eaxmples below.

#### Example
```svelte
<Video {...someClip} credit="Video by Star Tribune" />

<Video {...someClip} showControls={false} shouldLoop />
```

Autoplay note: Browsers block unmuted autoplay. 
`muted` is a plain attribute, not `bind:`, so it survives prerender
-->

<script>
  import { onMount } from "svelte";
  import { fade } from "svelte/transition";
  import Overlay from "./_Overlay.svelte";
  import ImageCaption from "../Image/_ImageCaption.svelte";
  import ElevatedCaption from "./_ElevatedCaption.svelte";

  /**
   * @type {{
   *   sources?: Array<{ src: string; media?: string; width?: number; height?: number }>;
   *   poster?: string;
   *   aspectRatio?: string;
   *   description?: string;
   *   showControls?: boolean;
   *   showPauseControl?: boolean;
   *   containerStyles?: string;
   *   shouldLoop?: boolean;
   *   credit?: string;
   *   hasCenteredCaption?: boolean;
   *   autoplayInView?: boolean;
   *   autoplayThreshold?: number;
   *   preloadMargin?: string;
   *   isAboveFold?: boolean;
   *   parsedCaptions?: Array<{ start: number; end: number; text: string }>;
   * }}
   */
  let {
    sources = [],
    poster = "",
    aspectRatio = "",
    description = "",
    showControls = true,
    showPauseControl = true,
    containerStyles = "",
    shouldLoop = false,
    credit = "",
    hasCenteredCaption = false,
    autoplayInView = true,
    autoplayThreshold = 0,
    preloadMargin = "200%",
    isAboveFold = false,
    parsedCaptions = [],
  } = $props();

  /** @type {HTMLElement | null} */
  let container = $state(null);
  /** @type {HTMLVideoElement | null} */
  let video = $state(null);

  let isMuted = $state(true);
  let isPaused = $state(true);
  let duration = $state(0);
  let currentTime = $state(0);
  let hasEnded = $state(false);

  let isNearViewport = $state(false);
  let isHydrated = $state(false);

  // Read only by syncAutoplay, so they need no reactivity
  let isInView = false;
  let hasUserPaused = false;
  let prefersReducedMotion = false;

  const progress = $derived.by(() => {
    // Last timeupdate can land short of duration, so pin to 1 on end
    if (hasEnded) return 1;
    if (!duration || isNaN(currentTime)) return 0;
    return Math.min(currentTime / duration, 1);
  });
  const preload = $derived(isAboveFold || isNearViewport ? "auto" : "none");
  const showReplay = $derived(showControls && !shouldLoop && hasEnded);

  const activeCaption = $derived(
    parsedCaptions.find((c) => currentTime >= c.start && currentTime < c.end)
      ?.text ?? "",
  );

  const fallbackSource = $derived(
    sources.find((source) => !source.media) ?? sources.at(-1),
  );

  /**
   * Starts or stops playback. A rejected play() (autoplay blocked, or
   * interrupted by a source swap) is swallowed: the element stays paused and
   * the bound `isPaused` puts the play button in front of the reader.
   * @param {boolean} shouldPlay
   */
  function setPlaying(shouldPlay) {
    if (!video) return;
    if (shouldPlay) video.play().catch(() => {});
    else video.pause();
  }

  function rewindIfEnded() {
    if (video && hasEnded && !shouldLoop) video.currentTime = 0;
  }

  function syncAutoplay() {
    const shouldPlay = isInView && !hasUserPaused && !prefersReducedMotion;
    if (shouldPlay) rewindIfEnded();
    setPlaying(shouldPlay);
  }

  function restart() {
    if (video) video.currentTime = 0;
    hasUserPaused = false;
    setPlaying(true);
  }

  function handleTogglePlay() {
    if (!video) return;
    hasUserPaused = !video.paused;
    if (!hasUserPaused) rewindIfEnded();
    setPlaying(!hasUserPaused);
  }

  $effect(() => {
    if (video) video.muted = isMuted;
  });

  onMount(() => {
    isHydrated = true;
    const motionQuery = matchMedia("(prefers-reduced-motion: reduce)");
    prefersReducedMotion = motionQuery.matches;
    /** @param {MediaQueryListEvent} event */
    const handleMotionChange = (event) => {
      prefersReducedMotion = event.matches;
      syncAutoplay();
    };
    motionQuery.addEventListener("change", handleMotionChange);

    /** @type {IntersectionObserver | undefined} */
    let autoplayObserver;
    if (autoplayInView) {
      const triggerLine = Math.min(Math.max(autoplayThreshold, 0), 1);
      autoplayObserver = new IntersectionObserver(
        (entries) => {
          isInView = entries[0].isIntersecting;
          syncAutoplay();
        },
        { rootMargin: `0px 0px -${triggerLine * 100}% 0px` },
      );
      if (container) autoplayObserver.observe(container);
    } else {
      isInView = true;
      syncAutoplay();
    }

    /** @type {IntersectionObserver | undefined} */
    let preloadObserver;
    if (!isAboveFold) {
      preloadObserver = new IntersectionObserver(
        (entries) => {
          if (!entries[0].isIntersecting) return;
          isNearViewport = true;
          preloadObserver?.disconnect();
        },
        { rootMargin: preloadMargin },
      );
      if (container) preloadObserver.observe(container);
    }

    return () => {
      autoplayObserver?.disconnect();
      preloadObserver?.disconnect();
      motionQuery.removeEventListener("change", handleMotionChange);
    };
  });
</script>

<figure class="mx-auto w-full">
  <div class="mb-2 {containerStyles}">
    <div class="relative" bind:this={container}>
      {#if isHydrated && (showControls || showPauseControl)}
        <div
          class="pointer-events-none absolute inset-0 z-10"
          in:fade={{ duration: 200 }}
        >
          <Overlay
            {isMuted}
            {isPaused}
            isPauseOnly={!showControls}
            {showReplay}
            {progress}
            onMute={() => {
              isMuted = !isMuted;
            }}
            onReplay={restart}
            onTogglePlay={handleTogglePlay}
          />
        </div>
      {/if}
      <video
        bind:this={video}
        bind:duration
        bind:currentTime
        bind:paused={isPaused}
        bind:ended={hasEnded}
        class="block w-full h-full"
        {poster}
        width={fallbackSource?.width}
        height={fallbackSource?.height}
        aria-label={description || undefined}
        aria-hidden={!showControls && !description ? "true" : undefined}
        style:aspect-ratio={aspectRatio}
        style:background={poster && `center / cover no-repeat url("${poster}")`}
        muted
        playsinline
        {preload}
        loop={shouldLoop}
      >
        {#each sources as source (source.src)}
          <source src={source.src} media={source.media} type="video/mp4" />
        {/each}
      </video>
    </div>
  </div>

  {#if showControls && parsedCaptions.length}
    <ElevatedCaption>{activeCaption}</ElevatedCaption>
  {/if}

  {#if credit}
    <ImageCaption
      additionalClasses="md:px-0 {hasCenteredCaption
        ? 'px-4 md:text-center'
        : ''}"
    >
      {credit}
    </ImageCaption>
  {/if}
</figure>

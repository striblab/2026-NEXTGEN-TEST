<script>
  import ControlButton from "./_ControlButton.svelte";
  import VolumeIcon from "./_VolumeIcon.svelte";
  import MuteIcon from "./_MuteIcon.svelte";
  import ReplayIcon from "./_ReplayIcon.svelte";
  import PlayIcon from "./_PlayIcon.svelte";
  import PauseIcon from "./_PauseIcon.svelte";

  /**
   * @type {{
   *   isMuted: boolean;
   *   isPaused?: boolean;
   *   isPauseOnly?: boolean;
   *   progress?: number;
   *   showReplay?: boolean;
   *   onMute?: () => void;
   *   onReplay?: () => void;
   *   onTogglePlay?: () => void;
   * }}
   */
  let {
    isMuted,
    isPaused = false,
    isPauseOnly = false,
    progress = 0,
    showReplay = false,
    onMute = () => {},
    onReplay = () => {},
    onTogglePlay = () => {},
  } = $props();

  // Bumped on every backward move (replay, loop wrap) to remount the fill. A
  // fresh element has no prior transform to transition from, so it snaps
  // instead of sweeping back — toggling the transition off can't guarantee
  // that, since the browser may coalesce the reset and next tick in one frame
  let previousProgress = 0;
  let rewindCount = 0;
  const rewindKey = $derived.by(() => {
    if (progress < previousProgress) rewindCount += 1;
    previousProgress = progress;
    return rewindCount;
  });
</script>

<div
  class="pointer-events-none absolute h-full w-full z-10 flex flex-col justify-end transition-colors duration-300"
  style:background-color={isPaused && !isPauseOnly
    ? "rgba(0,0,0,.4)"
    : "rgba(0,0,0,0)"}
>
  <div
    class="bg-linear-to-t from-surface-reversed/85 to-transparent to-85% pt-30"
  >
    <div class="p-3 pb-1 grid grid-cols-2">
      {#if !isPauseOnly}
        <ControlButton
          class="justify-self-start"
          label={isMuted ? "Unmute video" : "Mute video"}
          onClick={onMute}
        >
          {#if isMuted}
            <MuteIcon />
          {:else}
            <VolumeIcon />
          {/if}
        </ControlButton>
      {/if}

      <!-- One button whose role shifts, not a swapped element: replacing the
           focused button when the clip ends would drop keyboard focus -->
      <ControlButton
        class="col-start-2 justify-self-end"
        label={showReplay
          ? "Replay video"
          : isPaused
            ? "Play video"
            : "Pause video"}
        onClick={showReplay ? onReplay : onTogglePlay}
      >
        {#if showReplay}
          <ReplayIcon />
        {:else if isPaused}
          <PlayIcon />
        {:else}
          <PauseIcon />
        {/if}
      </ControlButton>
    </div>

    {#if !isPauseOnly}
      <!-- Display only, no scrubbing. scaleX keeps the per-timeupdate change on
           the compositor; the linear transition smooths the ~4Hz updates. -->
      <div aria-hidden="true" class="h-1.5 w-full bg-neutral-100/30">
        {#key rewindKey}
          <div
            class="h-full w-full origin-left bg-neutral-100 transition-transform duration-250 ease-linear"
            style:transform="scaleX({progress})"
          ></div>
        {/key}
      </div>
    {/if}
  </div>
</div>

<script>
  /** @type {{ direction?: "up" | "down"; size?: number }} */
  let { direction = "down", size = 24 } = $props();
</script>

<!-- One path, rotated rather than swapped, so "up" animates from "down" -->
<svg
  viewBox="0 0 24 24"
  width={size}
  height={size}
  fill="currentColor"
  aria-hidden="true"
  xmlns="http://www.w3.org/2000/svg"
  class="transition-transform duration-500 ease-[ease] motion-reduce:transition-none {direction ===
  'up'
    ? '-rotate-180'
    : ''}"
>
  <path
    fill-rule="evenodd"
    clip-rule="evenodd"
    d="M19.8536 8.99999L18.45 7.59644L12 14.0464L5.55004 7.59644L4.14648 8.99999L12 16.8535L19.8536 8.99999Z"
  />
</svg>

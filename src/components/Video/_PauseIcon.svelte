<script>
  let { size = 24, color = "#FFF" } = $props();
</script>

<svg
  viewBox="0 0 16 16"
  width={size}
  height={size}
  fill={color}
  aria-hidden="true"
  xmlns="http://www.w3.org/2000/svg"
>
  <rect x="3.5" y="2.5" width="3" height="11" rx=".5" />
  <rect x="9.5" y="2.5" width="3" height="11" rx=".5" />
</svg>

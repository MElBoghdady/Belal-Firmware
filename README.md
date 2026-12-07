# Belal-Firmware

Public firmware distribution for the ProjectPrayerClock wall clock.

**This repository holds release artifacts that devices fetch over the air. Do not edit
`manifest.json` by hand** -- it is generated and pushed by `scripts/make_release.py` in the
firmware source repository, together with the matching GitHub Release.

## Layout

- `manifest.json` -- what the clock polls. Stable URL:
  `https://raw.githubusercontent.com/MElBoghdady/Belal-Firmware/main/manifest.json`
- **Releases** -- one per firmware version, each carrying one image per model:
  `firmware-belal-pro.bin`, `firmware-belal.bin`, `firmware-belal-lite.bin`. Immutable; the
  manifest points at the newest ones. A clock reads its own entry in `variants` (by
  `PRODUCT_SLUG`) and refuses the update if its model is not listed, so no unit can install
  another model's image. The top-level `firmware_url`/`size`/`sha256` still describe the full
  build, for clocks released before the `variants` map existed.

The clock verifies `sha256` before it will boot a downloaded image, and the bootloader rolls
back automatically if the new firmware does not reach a healthy state.

# MNO-Prayer-Clock-Firmware

Public firmware distribution for the ProjectPrayerClock wall clock.

**This repository holds release artifacts that devices fetch over the air. Do not edit
`manifest.json` by hand** -- it is generated and pushed by `scripts/make_release.py` in the
firmware source repository, together with the matching GitHub Release.

## Layout

- `manifest.json` -- what the clock polls. Stable URL:
  `https://raw.githubusercontent.com/MElBoghdady/MNO-Prayer-Clock-Firmware/main/manifest.json`
- **Releases** -- one per firmware version, each carrying `firmware.bin`. Immutable; the
  manifest's `firmware_url` points at the newest one.

The clock verifies `sha256` before it will boot a downloaded image, and the bootloader rolls
back automatically if the new firmware does not reach a healthy state.

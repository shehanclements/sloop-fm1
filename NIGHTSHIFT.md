# NIGHTSHIFT development

NIGHTSHIFT is a custom M-VAVE FM-1 firmware project based on the SLOOP/Felucca source in this repository.

## Development rules

- Keep upstream SLOOP history and the `main` branch untouched. Work on `nightshift-development`.
- Preserve the upstream license notices and third-party attributions.
- Do not publish or install a firmware package until it has been built with the required JieLi toolchain and AC79 SDK, passed the available host tests, and been checked against the target FM-1 hardware revision.
- Treat flash-chip compatibility as a release blocker. In particular, verify the device's flash JEDEC ID before selecting or installing a package.

## NIGHTSHIFT direction

Target workflow: a colourful, retro handheld groovebox for grime, UK garage, jungle, drum & bass and techno.

Planned work, in order:

1. Make the existing sample-slice engine available in firmware builds and verify its preset/UI/test integration.
2. Shape a fast breakbeat workflow: load a user sample, detect or choose slices, trigger/reorder slices, and sequence the result.
3. Build genre-focused factory material and practical bass/melody workflows using the existing synthesis engines.
4. Apply the NIGHTSHIFT visual identity without compromising readability on the FM-1 display.
5. Validate performance, memory use, sample handling, persistence, MIDI and installation/recovery on real hardware.

## First source change

The `FELUCCA_SLICE` compile-time switch in `firmware/src/core.h` is enabled on the NIGHTSHIFT branch. The upstream source already contains the SLICE engine and four factory presets; enabling the switch also exposes the engine name and its preset-bank entries through the existing conditional code.

This is a source change only. It is **not** a tested firmware build. The required JieLi toolchain and AC79 SDK are needed to produce the installable `.fwsc` package. Run the repository's documented build and host tests before treating this change as verified.

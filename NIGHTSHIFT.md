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

## First source investigation

The upstream source already contains a substantial SLICE engine (`firmware/src/eng_slice.c`) and four factory presets. The engine, its engine-table entry, its preset names and its four preset-bank entries are all guarded by `FELUCCA_SLICE`.

I tested the configuration change at source level and found that simply turning the switch on would also add new engine/preset renders to the regression suite and CPU baseline. Those expected results must be generated and reviewed before enabling it by default. The NIGHTSHIFT branch therefore deliberately keeps the upstream default unchanged for now; this avoids presenting an unverified configuration as a working firmware change.

The next implementation step is to create a dedicated slice-enabled test/build path, generate and review its golden-render and CPU baselines, and only then enable the engine in the NIGHTSHIFT firmware configuration. No installable NIGHTSHIFT package has been built yet.

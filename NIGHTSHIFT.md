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

## Verified host-test progress (15 December 2026)

The dedicated GitHub Actions workflow `NIGHTSHIFT slice host test` completed successfully on the development branch (run 15, commit `f071dbac`). It compiled the optional engine with AddressSanitizer and UndefinedBehaviorSanitizer and completed every check without sanitizer diagnostics.

Verified in that run:

- Built-in BREAK onset table matches the decoder states (138 states).
- Built-in BREAK onset detection: 10 detected onsets, 11 slices, no missed hits.
- Uploaded USR1 sample loads and its slice table matches the decoder states.
- USR1 AUTO detection: 20 detected onsets, no missed or extra hits.
- Equal 4 / 8 / 16 / 32 divisions cover both sample sources exactly, including the final boundary.
- Reverse playback matches forward playback reversed, sample-for-sample.
- Keyboard mapping, empty user slots, ONE / GATE / LOOP playback modes pass.
- Ten demo WAVs render above the minimum level and without clipping.

The run exposed undefined signed-left-shift operations in the SLICE output and shared audio mixer. Those operations were changed to equivalent multiplication; the successful sanitizer run above is after those fixes.

This is a host-side DSP verification only. It does not verify the FM-1 target build, real-time CPU budget, flash persistence, physical sample loading, display workflow, or hardware/flash-chip compatibility. `FELUCCA_SLICE` therefore remains disabled in the normal firmware configuration until target build and regression baselines are available.

## First source investigation

The upstream source already contains a substantial SLICE engine (`firmware/src/eng_slice.c`) and four factory presets. The engine, its engine-table entry, its preset names and its four preset-bank entries are all guarded by `FELUCCA_SLICE`.

I tested the configuration change at source level and found that simply turning the switch on would also add new engine/preset renders to the regression suite and CPU baseline. Those expected results must be generated and reviewed before enabling it by default. The NIGHTSHIFT branch therefore deliberately keeps the upstream default unchanged for now; this avoids presenting an unverified configuration as a working firmware change.

A dedicated host-test path has now been added to `tests/run_tests.sh`. It generates a deterministic drum loop, converts it to the same user-sample slot format used by the FM-1, compiles `tests/slice_test.c` with `FELUCCA_SLICE=1`, and checks BREAK/user-sample onset detection, decoder states, reverse playback, key mapping, playback modes and demo renders. This is source integration only: the test has not yet been executed in this environment. The separate slice-enabled render and target-CPU regression baselines still need to be generated and reviewed before enabling the engine in the NIGHTSHIFT firmware configuration. No installable NIGHTSHIFT package has been built yet.

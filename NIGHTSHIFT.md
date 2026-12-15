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

## Verified development progress (15 December 2026)

The dedicated GitHub Actions workflow `NIGHTSHIFT slice host test` has passed on the development branch, including the target FM-1 build and the AddressSanitizer / UndefinedBehaviorSanitizer host test.

Verified SLICE behaviour:

- Built-in BREAK onset table matches the decoder states (138 states).
- BREAK and uploaded USR1 AUTO detection find the expected hits.
- Equal 4 / 8 / 16 / 32 divisions cover both sources exactly, including the final boundary.
- Reverse playback matches forward playback reversed, sample-for-sample.
- Keyboard mapping, empty slots, ONE / GATE / LOOP playback modes pass.
- Demo WAVs render above the minimum level without clipping.
- The fourth user slot (USR4), stored at its separate flash address, is now included as a SLICE source; the host test copies a valid sample into the USR4 mirror, checks its decoder-state table and renders a sequenced USR4 demo.

The target build produces the FM-1 image and diagnostic artifacts. The latest verified image is 579,872 bytes in the 909,244-byte application slot. The target budget analyser was corrected to ignore unconditional cleanup jumps (which had been mistaken for loop backedges) and to exclude the top-level ISR aggregator; its reviewed baseline was rebased to the corrected measurements. This is a static regression proxy, not a cycle-accurate measurement or a substitute for real-device timing.

The NIGHTSHIFT neon palette has been added as an appended option, preserving the numbering of existing saved palettes. It can be selected from the device's COLOR menu.

## Remaining release gates

- Review and resolve the target DSP budget warnings with a trustworthy measurement or a more accurate static analysis.
- Run the full host regression suite with SLICE enabled and review the golden-render / CPU baselines before enabling it in the standard configuration.
- Check the FM-1 hardware revision and read the flash JEDEC ID before choosing an install package.
- Verify physical sample upload, persistence, display workflow, MIDI, audio timing and recovery on the actual device.

No installable NIGHTSHIFT package is being presented as ready until those checks pass.

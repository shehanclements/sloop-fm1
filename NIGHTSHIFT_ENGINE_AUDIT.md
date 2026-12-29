# NIGHTSHIFT — Engine and workflow audit

This audit records the existing SLOOP/Felucca capabilities inspected before extending the audio engine. It is intended to prevent duplicate DSP work and to keep new features within the FM-1's RAM, flash and real-time CPU limits.

## Existing foundations confirmed in source

### Breaks and sampling
- `ENGI_SLICE` is a dedicated sample-slicing engine (`firmware/src/eng_slice.c`).
- Sources include the built-in BREAK and user sample slots USR1–USR3.
- Slice divisions are 4, 8, 16, 32 or AUTO. AUTO onset detection is performed when a user slot is scanned, outside the audio ISR.
- Playback supports ONE, GATE and LOOP, reverse playback, pitch, decay and tone.
- Existing factory patterns include CHOP, STUTTER and sequential SLICES.
- `slicer.c` is a separate tempo-synchronised 16-step gate/stutter insert with per-track patterns and a drum-track path.

### Bass and synthesis
- `eng_analog.c` already includes an acid 303-style preset, a resonant state-variable filter, filter envelope, glide/legato and drive.
- Existing analogue presets include SUB BASS, REESE and WOBBLE.
- `eng_fm6.c` provides a six-operator FM engine with patch bank, LFO and per-part state.
- SAMPLE, GRAIN and other engines are already registered in `engines.c`.

### Sequencing and arrangement
- `seq.c` provides the transport clock, per-track sequencing, swing, note recording, ties, ratchets/rolls, MIDI clock handling and slicer synchronisation.
- Song/scene arrangement is already implemented and should be preserved.

## NIGHTSHIFT changes made in this phase

- Added the NIGHT built-in display palette in `gfx.c`.
- Changed the on-device firmware identity to NIGHTSHIFT 0.1.0 and the About title to NIGHTSHIFT.
- Added two analogue factory presets:
  - `UKG BASS`: square-wave, mono/legato bass with restrained detune, filter resonance and glide.
  - `JUNGLE REESE`: detuned saw bass with filter modulation and drive.
- Added both presets to the preset browser's `BANK` table in `ui.c`. The existing `tests/ui_pages_test.c` checks that every engine preset is represented exactly once, so this table must remain in sync with engine preset additions.
- Added `AMEN GATE` to the SLICE engine: 16-slice BREAK source, gated playback, softened decay/tone and a restrained FX send. It is exposed in the preset browser. This gives the built-in break a ready-to-play chopped/gated starting point without adding another sample buffer or DSP engine.

## Validation status and next engineering work

- Source edits are committed on `nightshift-dev`.
- The preset browser coverage rule has been inspected, but the host test suite has not yet been executed in this environment.
- A reproducible AC79 firmware build is still pending; no binary should be flashed on the basis of source inspection alone.
- Next: run the host regression suite and baseline target build in the supported JieLi toolchain environment, then design a dedicated breakbeat performance workflow around the existing SLICE engine and verify it against device memory and CPU budgets.

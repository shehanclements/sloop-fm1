# NIGHTSHIFT — Development plan

NIGHTSHIFT is a performance-focused custom firmware direction for the M-VAVE FM-1.

## Starting point

- Base: this repository's SLOOP/Felucca firmware, on the `main` snapshot used to create the `nightshift-dev` branch.
- Hardware target: M-VAVE FM-1 (JieLi AC79 family).
- Host development machine: Apple Silicon MacBook Air (M1).
- Build outputs and install process remain the upstream `.fwsc` workflow until a tested replacement is justified.
- License: preserve GPL-3.0 obligations and all third-party notices. Do not copy or redistribute restricted assets without checking their terms.

NIGHTSHIFT is a fork and a set of deliberate changes, not a ground-up rewrite. Keep the existing stable audio, storage, MIDI, sequencer, sample and update-loader foundations wherever possible.

## Product direction

Primary musical focus: grime, UK garage, jungle / drum & bass, techno and electronic pop.

### Core experience

1. Fast pattern-based groovebox workflow with reliable transport and pattern chaining.
2. Drum and WAV sample workflow, including slicing, rolls, retriggering and resampling where hardware resources permit.
3. Breakbeat lab: practical transient/step slicing and per-slice sequencing for Amen-style breaks. This is a feature direction, not a promise that any particular copyrighted break is bundled.
4. Bass lab: strong sub, FM bass, Reese / growl / wobble shaping, modulation and performance controls.
5. Acid machine: resonant 303-style voice and hands-on sequencing, implemented by extending existing synthesis capabilities only after DSP and CPU profiling.
6. Performance FX, song arrangement and dependable save/restore.
7. A colourful, Game Boy-inspired visual identity with high-contrast, colour-coded tracks and readable screens.

## Engineering rules

- Preserve the upstream firmware's boot, recovery, storage and update safety paths.
- Make changes in small, reviewable commits on `nightshift-dev`; never develop directly on `main`.
- Establish a clean baseline build and run the existing host test suite before changing DSP or sequencing.
- For every audio change, run regression, CPU-budget and relevant engine tests. Update golden outputs only when a deliberate sonic change is understood and documented.
- Keep UI/editor protocol changes in sync where required.
- Do not assume an FM-1 firmware image is safe to flash until it has built reproducibly and passed tests.
- Keep the original firmware backup and a known recovery path available before any device test.

## Milestones

### M0 — Baseline and toolchain
- Confirm source revision and branch.
- Set up macOS prerequisites and JieLi toolchain / AC79 SDK.
- Build the unmodified firmware and run tests.
- Record exact build commands, tool versions and any failures.

### M1 — NIGHTSHIFT identity
- [x] Map the existing screen palette and editor theme mechanisms.
- [x] Add a built-in NIGHT palette (deep indigo through electric cyan).
- [x] Change the on-device About identity and firmware version to NIGHTSHIFT 0.1.0.
- [ ] Verify display readability on the physical FM-1 and complete a reproducible firmware build.

### M2 — Groove workflow
- [x] Audit the existing sequencer, arranger, sample slicer, SLICER insert and synthesis engines (see NIGHTSHIFT_ENGINE_AUDIT.md).
- [x] Add UKG BASS and JUNGLE REESE factory sounds and expose them in the preset browser.
- [ ] Run the host regression suite, including preset-browser coverage, and validate the target build.
- [ ] Identify and implement the next high-value breakbeat performance gap with regression coverage.

### M3 — Breakbeat and sample workflow
- Audit the existing SAMPLE, GRAIN and SLICER engines and sample memory limits.
- Prototype slice editing / performance controls using existing infrastructure.
- Measure RAM, flash and CPU use on host and hardware.

### M4 — Bass and acid
- Audit existing FM6, ANALOG and modulation paths.
- Prototype a dedicated bass/acid performance page before adding a new DSP engine.
- Benchmark polyphony, latency and worst-case CPU load.

### M5 — Performance, song mode and release
- Complete pattern / song workflow and FX mapping.
- Run full regression, soak and device testing.
- Produce a clearly versioned firmware package, source snapshot and recovery instructions.

## Immediate next actions

1. Complete the baseline toolchain setup on macOS.
2. Build and test the current upstream-derived source without feature changes.
3. Document the baseline result before beginning M1.

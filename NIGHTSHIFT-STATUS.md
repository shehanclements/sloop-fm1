# NIGHTSHIFT status tracker

Last audited: 16 December 2026  
Branch: `nightshift-development`  
Audited commit: `733e108f72d1e8cb0b1e03d02544250ed0a2a54b`

This tracker measures progress toward the NIGHTSHIFT product brief, not the amount of upstream SLOOP/Felucca code present in the repository. Existing upstream capabilities are not counted as NIGHTSHIFT work unless NIGHTSHIFT-specific integration or validation is demonstrated.

## Weighted progress

| Workstream | Weight | Earned | Evidence / acceptance |
|---|---:|---:|---|
| Development foundation and branch safety | 5 | 5 | Dedicated development branch; upstream `main` remains separate; GPL and third-party notices retained; reproducible CI build workflow exists. |
| SLICE engine and sample-source integration | 15 | 15 | BREAK and USR1–USR4 sources; AUTO and equal divisions; reverse playback; ONE/GATE/LOOP; source scanning outside audio ISR; target build and sanitizer-backed engine tests pass. |
| Breakbeat workflow and controls | 20 | 8 | SLICE is selectable as an engine with SRC/DIV/START/PTCH/MODE/REV/DCAY/TONE controls and four starter presets (BREAK 16, CHOP 8, REVERSE, USR SLICE). The dedicated fast chop/reorder/preview workflow is not complete. |
| Sequencing and song workflow specific to NIGHTSHIFT | 10 | 3 | Slices can be triggered by keys and sequenced; the USR4 test renders a sequenced demo. No NIGHTSHIFT-specific pattern-chain/song workflow has been demonstrated beyond the inherited SLOOP foundation. |
| NIGHTSHIFT bass and melody toolkit | 15 | 0 | No NIGHTSHIFT-specific Reese/growl/wobble bass design workflow, macro system, or genre patch bank verified yet. Existing upstream synth engines are not counted as new NIGHTSHIFT work. |
| Genre-focused factory content | 10 | 1 | Four SLICE starter presets exist. A cohesive grime/UKG/jungle/DnB/techno kit, break, bass and melody library is not yet present. |
| Visual identity and device UI | 10 | 3 | Neon palette is selectable in COLOR menu and preserves prior palette indices. Most screens and product identity still use the upstream SLOOP presentation; a cohesive NIGHTSHIFT UI pass remains. |
| Software QA and performance | 10 | 5 | Latest GitHub Actions run passed the target build, SLICE tests under ASan/UBSan, and the NIGHTSHIFT-enabled host regression job. Important qualification: that run used GOLDEN_UPDATE and BUDGET_UPDATE, so it generated baseline candidates rather than proving those candidates had been independently reviewed and accepted. The target DSP budget step is currently non-blocking (`|| true`); warnings remain a gate. |
| Physical hardware validation and release readiness | 5 | 0 | No verified test on the user's exact FM-1 hardware revision, flash JEDEC ID, sample upload/persistence, live audio/MIDI timing, or recovery procedure. No install-ready release. |
| **Total** | **100** | **40** | **40% weighted development progress; not 40% release readiness.** |

## Verified CI evidence

Latest audited run: [NIGHTSHIFT slice host test #57](https://github.com/shehanclements/sloop-fm1/actions/runs/49695957618)  
Commit: `733e108f72d1e8cb0b1e03d02544250ed0a2a54b`  
Result: both `fm1-target-build` and `slice-host-test` jobs completed successfully.

The workflow built NIGHTSHIFT-enabled FM-1 firmware using the JieLi pi32v2 toolchain and AC79 SDK, ran SLICE engine tests with AddressSanitizer/UndefinedBehaviorSanitizer, and ran the NIGHTSHIFT-enabled host regression suite. Build and test artifacts were uploaded for review, explicitly not as a release.

## Remaining work, in priority order

1. Review target DSP budget output and remove the non-blocking budget bypass only when the checks are trustworthy and passing.
2. Review and commit approved NIGHTSHIFT golden-render and CPU baselines; rerun regression without baseline-update flags.
3. Build the dedicated break workflow: sample load, onset preview/adjustment, slice audition, reorder/assign, quick pattern capture and pattern chaining.
4. Build the NIGHTSHIFT bass/melody workflow and original genre-focused factory content.
5. Apply a consistent NIGHTSHIFT visual identity across the actual device screens, not only the palette.
6. Test on the target FM-1: hardware revision, flash JEDEC ID, sample upload and persistence, controls/display, MIDI, audio timing, memory/performance, and recovery.
7. Only after all gates pass, prepare and label a hardware-matched install package.

## Scoring rules

A workstream earns points only for demonstrated acceptance criteria. Partial credit is listed explicitly; upstream SLOOP features do not count as completed NIGHTSHIFT features merely because they are available in the base firmware. The percentage changes only when evidence changes. A successful CI build is not equivalent to physical hardware validation or a release.

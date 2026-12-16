# NIGHTSHIFT status tracker

Last audited: 16 December 2026  
Branch: `nightshift-development`  
Audited commit: `5cc5e1530ce2a3c28bb1f9936623b59b7e31ad76`

This tracker measures progress toward the NIGHTSHIFT product brief, not the amount of upstream SLOOP/Felucca code present in the repository. Existing upstream capabilities are not counted as NIGHTSHIFT work unless NIGHTSHIFT-specific integration or validation is demonstrated.

## Weighted progress

| Workstream | Weight | Earned | Evidence / acceptance |
|---|---:|---:|---|
| Development foundation and branch safety | 5 | 5 | Dedicated development branch; upstream `main` remains separate; GPL and third-party notices retained; reproducible CI build workflow exists. |
| SLICE engine and sample-source integration | 15 | 15 | BREAK and USR1–USR4 sources; AUTO and equal divisions; reverse playback; ONE/GATE/LOOP; source scanning outside audio ISR; target build and sanitizer-backed engine tests pass. |
| Breakbeat workflow and controls | 20 | 12 | SLICE has SRC/DIV/START/PTCH/MODE/REV/DCAY/TONE controls, eight genre starters and a dedicated CHOP map. The map shows each slice, pattern usage and the live sequencer playhead; physical keys audition slices and ordinary sequencer notes provide reorder/sequence editing. A full waveform/onset-edit workflow remains incomplete. |
| Sequencing and song workflow specific to NIGHTSHIFT | 10 | 3 | Slices can be triggered by keys and sequenced; the USR4 test renders a sequenced demo. No NIGHTSHIFT-specific pattern-chain/song workflow has been demonstrated beyond the inherited SLOOP foundation. |
| NIGHTSHIFT bass and melody toolkit | 15 | 3 | Four original FM6 presets are integrated: NS SUB, NS REESE, NS GRIME and NS UKG STB. This is a starter bank, not yet a full bass-design macro or melody workflow. |
| Genre-focused factory content | 10 | 4 | Eight SLICE starters and four original FM6 presets now cover initial Amen/jungle/UKG/DnB and bass/stab directions. A cohesive multi-genre kit, break, bass and melody library is not yet present. |
| Visual identity and device UI | 10 | 6 | NIGHTSHIFT neon palette remains selectable; ABOUT and firmware version are branded NIGHTSHIFT; the boot splash now uses an original multicolour pixel-text logo. Most screens still use the upstream layout and need a cohesive NIGHTSHIFT UI pass. |
| Software QA and performance | 10 | 6 | The target build and static DSP budget analysis pass on the latest completed build (app image 580,800 bytes of a 909,244-byte slot); the budget check is now a blocking CI step. The latest full host regression is still running. GOLDEN_UPDATE and BUDGET_UPDATE remain enabled, so approved baseline gating is still outstanding; static analysis is not cycle-accurate timing. |
| Physical hardware validation and release readiness | 5 | 0 | No verified test on the user's exact FM-1 hardware revision, flash JEDEC ID, sample upload/persistence, live audio/MIDI timing, or recovery procedure. No install-ready release. |
| **Total** | **100** | **54** | **54% weighted development progress; not 54% release readiness.** |

## Verified CI evidence

Latest completed target build: [NIGHTSHIFT slice host test #77](https://github.com/shehanclements/sloop-fm1/actions/runs/49711815807)  
Commit: `694e02a08c5a7fbb090c5e79740bd4edba5afc01`  
Result at last audit: target build and blocking static DSP budget check passed; SLICE tests passed under AddressSanitizer/UndefinedBehaviorSanitizer. Full host regression was still running when the reviewed-baseline changes were committed.

The target image was 581,312 bytes in a 909,244-byte application slot. Static checks reported all monitored render paths within their configured budgets. This is a static regression proxy, not cycle-accurate hardware timing. The full host suite now uses committed NIGHTSHIFT-specific golden, CPU and target-budget baselines; it no longer regenerates baselines during normal CI. The default SLOOP target-budget baseline is kept separate from the optional SLICE build.

## Remaining work, in priority order

1. Validate the static DSP budget model against real-device timing; the CI check is now blocking and uses a reviewed NIGHTSHIFT-specific baseline.
2. Run the full suite against the newly committed NIGHTSHIFT golden-render, CPU and target-budget baselines; investigate any regressions.
3. Build the dedicated break workflow: sample load, onset preview/adjustment, slice audition, reorder/assign, quick pattern capture and pattern chaining; the current eight presets are only the starting point.
4. Expand the four-patch NIGHTSHIFT FM6 starter bank into a complete bass/melody workflow and original genre-focused factory content.
5. Apply a consistent NIGHTSHIFT visual identity across the actual device screens, not only the palette.
6. Test on the target FM-1: hardware revision, flash JEDEC ID, sample upload and persistence, controls/display, MIDI, audio timing, memory/performance, and recovery.
7. Only after all gates pass, prepare and label a hardware-matched install package.

## Scoring rules

A workstream earns points only for demonstrated acceptance criteria. Partial credit is listed explicitly; upstream SLOOP features do not count as completed NIGHTSHIFT features merely because they are available in the base firmware. The percentage changes only when evidence changes. A successful CI build is not equivalent to physical hardware validation or a release.

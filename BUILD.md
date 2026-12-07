# Build AH3X Toolkit 3.01

The 3.01 release builds from this source identify themselves as `3.01` in the startup log.

Windows x86 target. Linux reference toolchain: Python 3, ziglang==0.12.0 and GNU ld with i386pe support.

```sh
bash Build_Linux_Zig.sh build/normal normal noexpiry
bash Build_Linux_Zig.sh build/recording recording noexpiry
```

MSYS2 MINGW32: Build_MINGW32.sh accepts the same arguments and uses i686-w64-mingw32 GCC. Both scripts run the PE32 verifier. Both production variants include the same replay controls; recording additionally enables the existing R2/Generic Diagnostic R4 capture ABI, initially OFF. NoExpiry is the default. Do not use the optional expiry build argument unless a time-limited release is explicitly requested.

The F1 menu follows the game's Text Language setting by default. TRAINING
contains the global language selector, saved as `[gui] language` (0: follow
game, 1: Japanese, 2: English). The Japanese text uses the
12-dot M+ Gothic and M+ Fixed BDFs from the supplied `xfonts-mplus` archive.
The original fonts and license are in `source/third_party/mplus_bitmap`.
After editing Japanese strings in `settings_gui_text.h` or
`settings_help_core.h`, run `python3 tools/generate_gui_mplus12.py` before building.
The generated subset is compiled into the DLL.

Verified native anchors are in replay_seek_signatures.h and replay_takeover_signatures.h. Target 4GB/LAA game executable SHA-256: 7ef533b6cae71906684f1611ae345ef77ee94a1a1655d242ddd9cf5cda6330bf. Native address operands relocate; the verified native contract must match. No game executable or Angel DLL is bundled.

## Validation

```sh
python3 -m pip install pefile unicorn capstone
mkdir -p checks
gcc -std=c99 -O2 -Isource/dll/src tests/test_training_delay_core.c -o /tmp/ah3x_training_delay
/tmp/ah3x_training_delay
python3 tests/verify_training_delay.py build/normal/d3d9.dll checks/TRAINING_DELAY_NORMAL_PE.json
python3 tests/verify_training_delay.py build/recording/d3d9.dll checks/TRAINING_DELAY_RECORDING_PE.json
gcc -std=c99 -O2 -Isource/dll/src tests/test_replay_gui.c -o /tmp/ah3x_replay_gui
/tmp/ah3x_replay_gui
gcc -std=c99 -O2 -Isource/dll/src tests/test_help_layout.c -o /tmp/ah3x_help_layout
/tmp/ah3x_help_layout
python3 tests/verify_replay_controls.py build/normal/d3d9.dll checks/REPLAY_NORMAL_PE.json
python3 tests/verify_replay_controls.py build/recording/d3d9.dll checks/REPLAY_RECORDING_PE.json
python3 tests/verify_pause_render.py build/normal/d3d9.dll checks/PAUSE_RENDER_NORMAL_PE.json
python3 tests/verify_pause_render.py build/recording/d3d9.dll checks/PAUSE_RENDER_RECORDING_PE.json
python3 tests/verify_proxy_pe.py build/normal/d3d9.dll checks/PROXY_NORMAL_PE.json
python3 tests/verify_proxy_pe.py build/recording/d3d9.dll checks/PROXY_RECORDING_PE.json
```

The PE tests run actual compiled x86 code with mocked Win32 APIs and native game state at preferred and relocated DLL bases. They do not launch Windows/the game/Angel. Internal GNU ld symbols locate production functions; no test-only export is added. The existing 17 exports, no-static-import design, relocation, ASLR and NX are retained.

The replay tests cover ON/9 defaults and preserved explicit OFF, old-key removal, modifier rejection, F9 rising edges and 999/1000ms selection, selected-count eviction, 32MiB candidate-inclusive accounting, full collected-span restoration, immutable script payload preservation, allocation failure retention, F2/F3 including stopped actor/effect timing, paused autosave scheduling, paused rewind/forward, native pause guards, accelerated checkpoint scheduling, replay hash/pointer guards and round/network discard. The native-scene test executes the supplied-executable update instruction fixture with mocked callees to verify paused rendering, menu polling, single-step, unmodified native flags and foreign-patch rejection. The help test checks per-line centering within1px across nine viewports and scales1..3. The host GUI test covers INI migration/range/roundtrip, count 1..9, unavailable dropdown when OFF, safe placement, and Training/character-page isolation. Proxy tests retain forwarding/reset/foreign-patch regression checks.

## Training delay verification

The tests execute the compiled Toolkit wrapper and the supplied executable's complete native logical-input latch (held, press and release calculation). OS calls, physical accessor, memset and security-cookie checks are mocked. Each native query still calls the mapped input accessor exactly once. Coverage includes all 0..9 delays, both human sides, native seven-side query ordering, zero-delay and non-Training passthrough, recorded-dummy bypass, configuration/reset/focus/pause/dialog discontinuities, repeated polling at the same tick, two game/DLL load bases, foreign code and install failure rollback. The host GUI test covers matching-mode gates and nonoverlapping standard/compact controls from 480 to1440px height. No live device latency or online behavior is measured. See TRAINING_DELAY_DESIGN.md.

## Source map

- replay_seek_runtime.h: serialized whole-scene update hook and F10 +300F batches.
- slow_playback_runtime.h: per-mode native update pacing and verified shared Training/Replay scene gate.
- replay_frame_control.h: Toolkit-owned F2/F3 state and native paused-query CALL wrapper; full rendering preserved, no snapshot storage.
- replay_snapshot_runtime.h / replay_snapshot_regions.h: F9, optional 300F history and guarded native spans.
- replay_takeover_runtime.h: existing selected-side input takeover and original opponent replay forwarding.
- settings_core.h / settings_gui_core.h / settings_gui_runtime.h: saved settings, matching-mode availability and GUI.
- training_delay_core.h / training_delay_runtime.h / training_delay_signatures.h: Training-only mapped logical-input queue and verified native latch CALL hooks.
- help_display.h: reset-only Training help and Replay transport help.

The takeover binding, countdown, native parser/buffering, force/health and reset implementations are retained. The room-name change is restricted to the game-side key comparison; no Steam API hooks, extra requests, or cache fallback are added. Snapshot allocation APIs are resolved through the loader; no external backend or static import is introduced. See SNAPSHOT_DESIGN.md for lifecycle and pause details.

## Angel Replay HITBOX verification

After building, run the following with the actual supplied Angel DLL paths. They are not bundled:

```sh
python3 tests/verify_angel_hitbox.py build/normal/d3d9.dll checks/ANGEL_HITBOX_NORMAL_PE.json /path/to/old/dinput8.dll /path/to/new/dinput8.dll
python3 tests/verify_angel_hitbox.py build/recording/d3d9.dll checks/ANGEL_HITBOX_RECORDING_PE.json /path/to/old/dinput8.dll /path/to/new/dinput8.dll
```

pefile and unicorn are required. Tests scan relocated real images without passing renderer addresses, run actual early gates and original-call epilogues, preserve original arguments and GP/flags/SSE state, preserve Show/Fill preferences, verify Replay-only behavior and original forwarding, move the renderer to an unlisted RVA, and reject foreign/ambiguous/bad-owner/bad-epilogue layouts. Protection and instruction-cache failures preserve/restore the complete Angel image. The actual geometry body is intercepted; no live game/D3D/Angel rendering is claimed.

Production integration: angel_hitbox_shape.h and angel_hitbox_runtime.h. Module probing is deferred to observation outside DllMain. The runtime resolves GetModuleHandleW/GetTickCount and does not load Angel automatically. Existing replay snapshot/takeover/pause implementations remain unchanged.

## Room host-name parser verification

```sh
python3 tests/verify_room_host_name.py build/normal/d3d9.dll checks/ROOM_HOST_NORMAL_PE.json
python3 tests/verify_room_host_name.py build/recording/d3d9.dll checks/ROOM_HOST_RECORDING_PE.json
```

`room_host_name_runtime.h` redirects only CALL 0043A9B5 after checking its comparison loop, key literal/table, switch destination, native comparator and unchanged bounded value-copy path. `room_host_fixture.json` contains the relevant supplied-executable instruction/data fragments for reproducible tests without bundling the executable. OS APIs and the bounded formatter are mocked; native key iteration and comparison instructions and compiled Toolkit code run in x86 emulation at preferred/relocated DLL and game bases. No online/live Windows verification is claimed.

## Reason-specific rewind notices (2.06)

```sh
python3 tests/verify_rewind_notices.py build/normal/d3d9.dll checks/REWIND_NOTICE_NORMAL_PE.json
python3 tests/verify_rewind_notices.py build/recording/d3d9.dll checks/REWIND_NOTICE_RECORDING_PE.json
```

The compiled draw path reaches a mocked text sink with the matching reason, remains centered at324..3840px viewport widths, and retains the latched reason after a later error reset. A simulated memory-region mismatch still refuses before state writes. The snapshot validation code is unchanged. Native Training-record feasibility is a separate isolated experiment, not production implementation:

```sh
python3 research/probe_native_training_record.py /path/to/AALib.exe /tmp/training_record_feasibility.json
```

This loads the supplied-hash executable into Unicorn and temporarily changes only three emulator limit operands. It never writes to the executable or live game. Physical input, singleton access and mode-exit side effects are mocked.

## Native Training recording extension (2.07)

```sh
python3 tests/verify_training_record.py build/normal/d3d9.dll checks/TRAINING_RECORD_NORMAL_PE.json
python3 tests/verify_training_record.py build/recording/d3d9.dll checks/TRAINING_RECORD_RECORDING_PE.json
```

training_record_runtime.h installs three1800F immediate operands only after relocation-aware contracts match. training_record_fixture.json contains supplied-hash native fragments. Tests execute the actual compiled installer plus original native record/read/advance, Training/network predicates and recording reset functions at preferred/relocated bases, with physical input/singleton/mode-exit effects mocked. Each mode/side run records and replays1800frames, queries all9actions, and guards the other side/header/tail/packed container. Short-record behavior is compared with the unpatched native routines. Non-Training gates, re-record/entry metadata reset, existing entry-detour preservation, foreign contract/limit rejection, first/second page protection failure and either flush failure are covered. No live Windows/game/network/Angel execution is claimed.

## CPU reset-binding compatibility (2.08)

```sh
python3 tests/verify_training_cpu_reset.py build/normal/d3d9.dll checks/CPU_RESET_NORMAL_PE.json
python3 tests/verify_training_cpu_reset.py build/recording/d3d9.dll checks/CPU_RESET_RECORDING_PE.json
```

The compiled installer checks complete relocated native binding and mask-builder bodies plus Training/configuration contracts. Only18 JNE opcode bytes become JMP; all displacement bytes, native mode/CPU predicates and shortcut dispatch remain intact. Tests reproduce the original CPU-only failure, compare9logical inputs/14bindings/both sides/modes/macros, retain real reset selection, combine the30s recorder with native corrected input and playback, and check foreign edits, protection/cache failures and post-protection races. Hardware/UI/Win32 are mocked; no live controller/game/Angel validation is claimed.

## Replay opening (2.09)

The replay controls test includes opening-only eligibility, retention through the start of live play, refusal of an unverified opening phase, first-live fallback, cadence, F9 before the first 300F interval, native pause and F3. The pause/render test also runs the original scene's branching instructions when restoring to the movement-only phase. The native instruction fixtures come from the supplied executable. Win32 and scene callees are mocked.

## Slow playback (2.10)

```sh
python3 tests/verify_slow_playback.py build/normal/d3d9.dll checks/SLOW_PLAYBACK_NORMAL_2_10.json
python3 tests/verify_slow_playback.py build/recording/d3d9.dll checks/SLOW_PLAYBACK_RECORDING_2_10.json
```

The x86 test uses the common native scene fixture to check all five speeds in both modes, draw submission on each update, logical input and recorder pacing, replay cursor and snapshot timing, F2/F3/F9/F10, network/menu/transition gating, and install rollback. The GUI test covers independent configuration, dropdown availability and layout. Game/Win32 callees are mocked.

## Slow playback button buffering (2.11)

```sh
python3 tests/verify_slow_input.py build/normal/d3d9.dll checks/SLOW_INPUT_NORMAL_2_11.json
python3 tests/verify_slow_input.py build/recording/d3d9.dll checks/SLOW_INPUT_RECORDING_2_11.json
```

Training samples the existing mapped input mask on held updates and merges only A–E presses through the verified native logical latch before the optional input delay. The Training recorder's native mask call receives the same buffered bits while recording. Replay applies the buffer only inside the current takeover side's input path. The test executes the native scene, mask builder, battle press/release latch and recorder writer with mocked dependencies. Coverage includes a short tap, macro mapping, held/release edges, mode/menu/focus/reset/device invalidation, input delay, dummy playback and takeover isolation, and recorder hook rollback. The GUI test checks alignment, click targets and layout at 1280×720 and smaller heights.

## Replay takeover keyboard settings (2.12)

The game stores the Keyboard Setting scan codes separately from Controller Setting. Replay takeover reads both for the selected local input slot and combines their logical inputs after mapping. It uses the game's last keyboard/device samples. The keyboard, default input view and physical pad are checked separately. When the physical pad is unavailable, the default view can supply pad bits after the keyboard contribution is removed. Both the countdown and the live/slow playback path use the same input reader.

```sh
cc -std=c99 -O2 -Wno-attributes tests/test_replay_takeover_keyboard.c -o /tmp/ah3x-keyboard-test
/tmp/ah3x-keyboard-test /path/to/AALib.exe
```

The host test compares instruction signatures against the supplied executable and uses simulated device memory. It covers both keyboard profiles, remapping, extended keys, combinations, pad coexistence, no-pad operation, and the compatibility path. The regression fixture reproduces U selecting D on the original 2.12 route and checks the default and remapped U behavior on the revised route.

## Angel compatibility and 30-launch log history (2.13)

Both normal and recording builds use the same source. The compatibility tests use
an externally supplied game executable and Angel DLL; those inputs are not bundled.
Install `unicorn` and `pefile` for x86 emulation. Run these for each built DLL:

```sh
python tests/verify_angel_entry_compat.py d3d9.dll /path/to/dinput8.dll /path/to/AALib.exe /tmp/entry.json
python tests/verify_log_history.py d3d9.dll /tmp/log-history.json
python tests/verify_angel_hitbox.py d3d9.dll /tmp/hitbox.json /path/to/dinput8.dll
```

The entry tests run compiled production guards at preferred and relocated bases,
with actual supplied Angel/native instruction bytes and modeled initialized
RawDetour objects and trampolines. They cover native-first/Angel-first layouts,
the new shared UD2 target and the previous adjacent-target layout, both supported
trampoline returns, modified code/links/return refusal, and unchanged Angel bytes.
The text gateway no longer relies on a fixed release timestamp, image size or RVA.
The log tests exercise 36 launches, a launch exceeding 256 KiB, split prefix reads,
short reads/writes, legacy migration, injected file-operation failures and source
length changes. They execute production x86 with modeled files and Win32 APIs.
These are not live Windows/game tests. The startup label removal does not remove
the corrected keyboard poller. No Angel DLL or game executable is distributed.


## Training Reversal

Use the supplied Angel DLL and AALib.exe to run the Reversal regression on each
DLL. Game and Angel binaries are external inputs and are not bundled.

```sh
python tests/verify_training_reversal.py d3d9.dll /path/to/dinput8.dll /path/to/AALib.exe /tmp/reversal.json
```

The emulator executes the compiled menu hooks, native setting cycle and pause
toggle. It checks the five native opponent actions, the independent No/Play/
Recording Start row, the native cursor and render loops, help-bar replacement,
both verified close paths, and the START/CANCEL confirmation. It checks
keyboard and controller selection, cancellation with a retained clip, clean
refusal of foreign instructions, and rollback after a failed cache flush.
The gameplay fixture checks both local sides, the shared command writer, the
300-update limit, the automatic switch to Play, and Jumping/High Jump setting
preservation. It also checks command dispatch after hit or block and mirrored
directions. Graphics submission, Win32, physical input, low-level ring writes,
and fighter transitions are modeled.

## Training 2P Controller

Run the 2P tests with your local game executable and compatible Angel DLL.

```sh
python3 tests/verify_training_p2.py build/normal/d3d9.dll /path/to/dinput8.dll /path/to/AALib.exe checks/TRAINING_P2_NORMAL_PE.json
python3 tests/verify_training_p2.py build/recording/d3d9.dll /path/to/dinput8.dll /path/to/AALib.exe checks/TRAINING_P2_RECORDING_PE.json
```

The tests cover the opponent-action menu, 0–9F input delay, and how
recording completion and settings confirmation switch between Reversal
playback and 2P manual control.

## Replay HUD player IDs

```sh
python tests/verify_replay_player_ids.py d3d9.dll /path/to/dinput8.dll /path/to/AALib.exe /tmp/replay-ids.json
```

The x86 test executes the game's player-ID HUD branch for both slots. It
checks native text forwarding, suppression in the Replay Theater scene
with or without the playback flag, preservation of model name data and
the shared font entry, and installer refusal and rollback. The font and
platform operations are modeled. The replay layout test checks the compact
and standard checkbox positions, default, and INI round trip.


## Countdown input (2.14)

The Replay takeover and Reversal REC countdowns sample mapped directions and
attack inputs during the final second. The first ordinary native command writer
installs those samples with the game's held/press bits and per-fighter search
positions. Reversal stores the countdown prefix separately from the live
300-frame clip and reapplies it, mirrored if appropriate, after hit or guard
recovery. The native matcher enforces the original command timing.

The Reversal test runs the actual native command matcher on a test motion,
with modeled device input and actor transitions. It verifies opposite facing,
guard and hit recovery, ring wrap, no pre-countdown held-button press, and the
native final-button window. It also covers the Replay writer's stopped-frame
path and verifies that the countdown segment reaches its first usable update.

The Reversal test also runs the supplied game's guard-cancel and ABC command
definitions, command matching and defensive dispatch. It covers neutral D,
both horizontal directions, ABC, a blocked D attempt with insufficient
gauge, no playback during hitstop or ordinary hitstun, and continued playback
from the following sample. It models downstream battle and visual effects.

The same test starts REC from the native Training pause during an active guard
stop. It holds neutral D, either horizontal direction plus D, and ABC through
the countdown. It resets the native command history boundaries at the first
live guard update and checks native acceptance, preservation of the accepted
sample for PLAY, and one countdown sound for each actual selector movement.

Recovery playback tests use the native common recovery action IDs and
vary the duration and cancel-gate state independently. They exercise the
installed command/action dispatch calls, including a permitted window
where the native move arbiter declines the sample. Recovery timing and
the arbiter's external behavior are modeled.
The frame meter timeline test covers the green indicator on a native TECH
window, its suppression during hitstop, and a cancel that becomes an attack
before the Middle sample.

```sh
cc -std=c99 -O2 tests/test_frame_meter_recovery.c -o /tmp/ah3x-tech-meter
/tmp/ah3x-tech-meter
```

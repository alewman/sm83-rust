# Status (2026-12-02)

Every module of sm83-python is transcribed (at `95f2b8b`), all five rungs pass against the
reference pin `40c387f` (sm83-python main, 2026-11-26) and every seeded fault is caught.

## Re-run at the new pin (2026-12-02)

The reference moved from `1f312fa` (= `95f2b8b` after sm83-python's history rewrite) to
`40c387f`. Its `src/` changed in comments only (the author-respect re-citations; `git diff
1f312fa 40c387f -- src` is 11 lines in four files, all comments), so the crate's code did not
move; the comment in `src/core.rs` at the wake was re-cited the same way (docs/provenance.md
"Author respect") and SPDX headers were added to the 34 source files. The whole ladder was run
on that tree (bd4573c plus those changes, committed after as the 2026-12-02 commits), Linux
x86_64, rustc 1.93.1, the reference on PyPy 7.3.20, three cores:

| Gate | Result |
| --- | --- |
| `cargo test --release` | 17 + 1 pass |
| rung 1 | 23 of 23 traces identical |
| rung 2 | 498 files, 498,000 cases, 0 failed |
| rung 3 | 22 of 22 |
| rung 4 | 57 of 57 identical; the committed `conformance/scenarios/` regenerate byte-identical from the new pin |
| rung 5 | 16 of 16 replays identical, the same counts as below (halt_bug: both stop at line 195,426, C07E vs MAME C07D) |
| faults | 12 caught, 0 missed (`cargo test` alone catches 8: `daa-carry-threshold`, `jr-drives-pc`, `stop-if-zero` and `add-sp-h-off-by-one` need the rungs; the 2026-11-12 text below says 9, though `tests/` changed only in comments since: that count is not reproduced and no log of it survives) |

Logs (local, not committed): `external/logs-2026-12-02/` (`summary.txt` and one log per gate).
Rung 4's 17 timer-woken HALT scenarios are fidelity only: the reference once ran the program on a die
simulation now set aside for its author's wishes, and its hardware timing is HYPOTHESIS until a real-console run (docs/provenance.md
"Author respect", row 7).

## What passed (2026-11-12, at `105b8c1`, reference `95f2b8b`)

| Rung | Result | Command |
| --- | --- | --- |
| 1 | 23 of 23 traces identical: blargg `cpu_instrs` 01-11 and 11 Mooneye CPU ROMs in the harness (first 200,000 boundaries each), die all-opcodes ROM on the mock SoC (12,000 boundaries) | `scripts/rung1.sh` |
| 2 | SingleStepTests sm83: 498 files, 498,000 cases, 0 failed | `scripts/rung2.sh` |
| 3 | 22 of 22: blargg 01, 03-11 "Passed", 02 "Failed #4" (no timer, as documented); Mooneye daa, reg_f, ie_push, if_ie_registers, ei_sequence, ei_timing, rapid_di_ei, intr_timing, reti_intr_timing, div_timing, pop_timing pass. Instruction and M-cycle counts equal to the reference harness's (checked on 01, 02, 06, daa, pop_timing) | `scripts/rung3.sh` |
| 4 | 57 of 57 scenarios identical: test_special_states.py's scenarios (35 runs); every opcode and CB opcode from 4 random states each (random IE/IF/IME/EI-pending/HALT-bug, in-cycle `halt_sees`/`late` requests, STOP answers), 16 files; 8 seeded interrupt workouts of 20,000 boundaries (per workout about 1,600-2,100 dispatches, 4,500-5,200 halted cycles, 220-250 HALT bugs, 34-47 EI;HALT dispatches, 11-15 STOPs); the die HALT entry programs (15) and the timer-woken HALT ROM at 17 wake moments on the mock SoC | `scripts/rung4.sh` |
| 5 | 16 of 16 replays identical (strict and report) on fresh MAME 0.285 `--io` traces: blargg 03 (732,726 lines), 06 (625,119), halt_bug (both stop at the same divergence, line 195,426, PC C07E vs MAME C07D: MAME fails halt_bug), Tetris (8.40 M), Kirby's Dream Land (7.51 M), Castlevania (1.78 M), Dr. Mario (1.68 M), Super Mario Land (1.49 M) | `scripts/rung5.sh` |
| faults | 12 of 12 seeded one-line faults caught (late, halt_sees, JR address, halted address, HALT length, EI delay, DAA, IE write order, EI;HALT PC, stop_if, ADD SP flags, dispatch M2 address). A first DAA mutation was equivalent (adding $60 keeps the low nibble) and was replaced | `scripts/seeded_faults.py` |

Rust tests (`cargo test`): `tests/special_states.rs` (17 tests transcribed from the
reference's test_special_states.py) and the doc example. They catch 9 of the 12 faults on
their own, which matters because CI cannot run the lockstep rungs.

No divergence from sm83-python was found; nothing suggests the reference is wrong.

Re-checked at `105b8c1` (2026-11-12, docs-only changes since): `cargo test --release` 17 + 1
pass, `cargo fmt --check` and `cargo clippy --release --all-targets -- -D warnings` (clippy
0.1.99) clean, rung 3 22 of 22, rung 2 with `LIMIT=100` 49,800 of 49,800.

## Setup, exact commands

```sh
PYTHON=pypy3 scripts/fetch_sm83python.sh "" ../sm83-python   # or the GitHub default
scripts/fetch_references.sh
JOBS=10 scripts/rung1.sh
scripts/rung2.sh
scripts/rung3.sh
JOBS=10 scripts/rung4.sh
# rung 5 traces, recorded with the reference's own recorder (MAME 0.285 at /usr/games/mame):
#   python3 -I ../sm83-python/scripts/mame_trace.py gameboy ROM --io --seconds 20 \
#       --out external/mame_traces/NAME
scripts/rung5.sh
python3 scripts/seeded_faults.py
```

## Open

- CI runs fmt, clippy, tests, a rung-2 sample and rung 3. Rungs 1, 4 and 5 need the
  reference (and MAME, and commercial ROMs for rung 5) and run by hand.
- The MAME traces and the commercial ROMs are local only (external/, not committed).

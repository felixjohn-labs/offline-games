# Offline Games — Verification & Failure-Mode Notes



Independent developer running multi-day autonomous engineering loops on game systems. The current testbed is a suite of 8 offline mobile games, each shipped as a single self-contained HTML5 file: no network calls, no external assets, playable from a local file.

## What exists

| # | System | Scale |
|---|---|---|
| 49 | Light-reflection puzzle | 174 levels / 28 chapters, unique-solution verified |
| 50 | Sliding-block puzzle | 170 boards / 27 volumes, BFS hints |
| 51 | Gear-train puzzle | 146 levels / 24 layers, meshing verified, equal-diameter reversal mechanic |
| 52 | Turn-based exploration RPG | 138 spirits, 126 artifacts, 120 encounters, 42 side quests |
| 53 | Downhill skiing | 111 courses, 61 upgrades, 12 championships |
| 54 | Two-character cooperative puzzle | 158 levels / 21 chapters, path-verified |
| 55 | Air-traffic control simulation | 110 airspaces, 25 compound incident types |
| 56 | Ruin-expedition game | 33 ruins / 99 floors, 204 collectibles |

The four puzzle titles total **648 levels, each machine-verified as solvable (648/648)**.

## Verification harness

Every model-generated change is scored before it ships:

- **Solvability proofs** for every puzzle level (search-based, not sampled playthroughs)
- **Dual-viewport runtime checks** at 390×844 and 360×780 with zero-error gates
- **Static validation** of each single-file build (57/57 checks passing on the current release)
- **Budget accounting** per run, reconciled against provider usage

## Failure modes observed in long-horizon loops

These are the problems this testbed is built to surface:

1. **Local pass, global break.** Content passes per-level checks but breaks global solvability, balance, or cross-system invariants hundreds of levels into a run. State drift, not single-step errors, is the dominant failure.
2. **Self-checks that pass incorrectly.** A verification stage can report success while checking counts rather than positions, syntax, or filenames — the artifact looks clean and still fails on load.
3. **Budget accounting divergence.** Disconnected API calls with missing usage records made internal cost estimates diverge materially from actual billed usage, so a run overshot its intended cap before the ledger showed it. Fix in place: smaller batches, less parallelism, balance probes between batches, and headroom reserved for unrecorded calls.
4. **Headless-clean ≠ device-playable.** Builds with zero headless runtime errors were inert when opened through a phone's static file preview, which does not execute scripts the same way. Real-device open paths are now part of the acceptance check.

## Why this is a useful evaluation surface

The suite gives a frontier model a long-horizon task with immediate, objective scoring: every level either has a solvability proof or it does not, every build either passes both viewports with zero errors or it does not, and every run produces failure logs showing where reasoning drifted, where self-checks passed incorrectly, and where accounting diverged from reality.

Contact: founder@felixjohn.top · https://felixjohn.top

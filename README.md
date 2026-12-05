# Weaving Loom Setup Planner

Loom setup for independent weaving studios. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8876/ in Chrome.

    python -m weaving_loom_setup_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Compile a woven pattern into a checked loom setup, then extend the compiler to larger looms, repeat sections and setup changes.

**Score.** Count wrong shaft or pedal minima and wrong cells against independent exhaustive cases. Target zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Compile and verify the smallest setup for a weaving pattern. Match exact feasibility, minimum pedal count and cell readback on 300 exhaustive small patterns. The worked pattern uses three shafts and three pedals. | 80 | [#1](https://github.com/jortega0033/weaving-loom-setup-planner/issues/1) |
| 2 | Larger shaft profiles. One hundred known patterns replay on 12- and 16-shaft profiles. | 89 | [#9](https://github.com/jortega0033/weaving-loom-setup-planner/issues/9) |
| 3 | Repeat section compiler. Eighty split repeats give the same grid at their seam. | 86 | [#10](https://github.com/jortega0033/weaving-loom-setup-planner/issues/10) |
| 4 | Multi-block drafting. Sixty hand-checked block drafts preserve their repeat boundaries. | 91 | [#11](https://github.com/jortega0033/weaving-loom-setup-planner/issues/11) |
| 5 | Retie changes across jobs. Fifty tiny job queues match exact retie counts. | 87 | [#12](https://github.com/jortega0033/weaving-loom-setup-planner/issues/12) |
| 6 | Portable studio setup sheets. Thirty bundles replay every pick and change offline. | 88 | [#13](https://github.com/jortega0033/weaving-loom-setup-planner/issues/13) |

Phase 1 is estimated at 80 engineer hours. The full program is estimated at 521 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/weaving-loom-setup-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).

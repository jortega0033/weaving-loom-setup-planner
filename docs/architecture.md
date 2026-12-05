# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `weaving_loom_setup_planner/server.py` | WL-01 | Loopback entry point and static resource allowlist. |
| `weaving_loom_setup_planner/contracts.py` | WL-01 | Define the drawdown and loom limits. |
| `weaving_loom_setup_planner/threading.py` | WL-02 | Group threads and build lift masks. |
| `weaving_loom_setup_planner/treadles.py` | WL-03 | Find the exact smallest pedal setup. |
| `weaving_loom_setup_planner/reference.py` | WL-04 | Verify a draft with independent search and readback. |
| `weaving_loom_setup_planner/browser.py` | WL-05 | Build pattern entry and loom setup review. |
| `weaving_loom_setup_planner/verification.py` | WL-06 | Save and replay checked loom drafts. |

The verifier reads a plain threading and tie table. It reconstructs the result without using the search or its mask normalization.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.

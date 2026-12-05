# Weaving Loom Setup Planner

Phase 1 of [the program](https://github.com/jortega0033/weaving-loom-setup-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Know whether the loom can weave the pattern | Return an exact minimum setup or a proved limit failure | 300 exhaustive cases agree on feasibility and size |
| Know which threads and pedals to set | Show threading, ties and pedal presses beside the original grid | Readback reproduces every cell |
| Hand the draft to another weaver | Save a checked setup and export the same instructions | The worked plan matches after offline restart |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite saves immutable source revisions and checked results with a versioned export.

Phase 1 uses binary rising-shed patterns with up to 128 threads, 256 picks, eight shafts and six pedals. A pick presses one or two distinct pedals, or none for an empty row. The studio enters the pattern and loom limits locally.

### Core method

1. Read each vertical drawdown column as the full sequence of lifts for one warp thread. Equal columns may share a shaft. Distinct columns cannot share. Use first-thread order to number the shaft classes.
2. At the minimum shaft count, convert each distinct pick to a lift mask. A pedal ties to a nonempty shaft mask. Any pedal used for a pick must be a subset of its lift mask. A zero lift needs no pedal.
3. For each pick, enumerate a single exact mask and unordered pairs of different subset masks with the right union. Search for a set of pedals that supplies one option to every pick. Branch on the unsatisfied pick with the fewest options. Memoize selected mask sets, exclude duplicate pedals and prune by the current cap. Try pedal counts from the lower bound up and keep the first feasible count. Break ties with ordered mask IDs and then ordered pedal presses.
4. An independently written reference enumerates thread partitions and pedal sets directly on tiny patterns. Verify each returned setup by replaying the pedal presses over its thread-to-shaft table. An exhausted bound and an interrupted search have distinct statuses.

### Data contracts

- Draft has rectangular 0/1 rows, stable pick IDs and the declared loom cap. Reject ragged rows, unknown cell values and out-of-range caps at source.
- Checked setup retains canonical shaft IDs, sorted pedal ties, presses by pick, the input hash and grid readback. The proof records which complete pedal bounds were exhausted.
- Limits are evaluated on the minimum shaft threading first. Phase 1 reports feasibility for that threading and does not search for an alternative with extra physical shafts.

### Local workflow and failure boundaries

Open the five-pick example, check the woven grid and export the loom setup. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Three thread columns demand lift sets A, B, AB, C and AC, where A, B and C are singleton shaft lifts. Three shafts and three pedals are necessary. The two combined rows each use two pedals. Swapping the B and C presses changes the readback.
2. A 2 by 2 all-zero pattern uses one shaft and zero pedals. Different column signatures exceed a one-shaft cap even if the lift rows can be replayed.
3. WL-Large contains 192 picks made by cycling six basis lifts and their 15 distinct pair unions. The basis over eight shafts is {1,7}, {2,8}, {3}, {4}, {5}, {6,7,8}. Eight distinct columns and six private shafts establish the minima. The six given basis lifts supply a witness. Repeat paired thread columns to make 64 threads.

Match exact feasibility, minimum pedal count and cell readback on 300 exhaustive small patterns. The worked pattern uses three shafts and three pedals.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/weaving-loom-setup-planner/issues/1) lists the finish line. Estimated effort is 80 engineer hours.

1. Match exact feasibility, minimum pedal count and cell readback on 300 exhaustive small patterns. The worked pattern uses three shafts and three pedals.
2. Finish the pinned 192-pick case with eight shafts and six pedals within 45 seconds. Record CPU, fixture hash and complete status. A capped search reports unfinished.
3. Save the worked draft in offline Chrome. Reopen it and export the same threading, pedal ties and grid readback.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 WL-01 Define the drawdown and loom limits | The current scaffold | 12 |
| 2 | #3 WL-02 Group threads and build lift masks | #2 WL-01 | 13 |
| 3 | #4 WL-03 Find the exact smallest pedal setup | #3 WL-02 | 16 |
| 4 | #5 WL-04 Verify a draft with independent search and readback | #2 WL-01 | 14 |
| 5 | #6 WL-05 Build pattern entry and loom setup review | #4 WL-03, #5 WL-04 | 13 |
| 6 | #7 WL-06 Save and replay checked loom drafts | #5 WL-04, #6 WL-05 | 12 |

WL-02 depends on the drawdown contract. WL-04 starts after the same contract. WL-03 joins those two threads at the comparison gate.

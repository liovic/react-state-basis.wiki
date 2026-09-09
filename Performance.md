Dev-only cost. Production wrappers are no-ops.

Numbers below are from the example app and synthetic ranker runs (Feb 2026). Your app will differ.

## Recording

Each instrumented variable has a fixed `Uint8Array` ring. A write overwrites one slot. Filtered heap comparisons show **no new `Uint8Array` constructors** between snapshots:

<img width="800" alt="Uint8Array filter empty" src="https://github.com/user-attachments/assets/782814e7-a14b-4e2e-85b0-5249e155a7df" />

<img width="800" alt="Uint8Array filter empty, second pair" src="https://github.com/user-attachments/assets/12c4ee38-e558-4348-9b78-0ed722cae55e" />

The graph is a sparse `Map` of edges. Virtual event nodes older than the interaction window are dropped so a long session does not keep every click forever.

A full-heap comparison over a long run can still grow for other reasons (React, DevTools, `PerformanceMeasure`). This snapshot went 59 MB → 114 MB; almost all of the delta is `PerformanceMeasure`, not rings:

<img width="800" alt="heap comparison" src="https://github.com/user-attachments/assets/22fcebb5-ab35-463b-9695-ea004eca182f" />

Treat that as “rings are stable,” not “the tab’s heap never moves.”

## When work runs

- Sampling: `requestAnimationFrame` (one bit per frame).
- Pairwise work: `requestIdleCallback`, and only for variables that wrote since the last pass.
- Ranking / full report: when you ask for it (`printBasisReport`), not every frame.

## Report cost (synthetic)

`benchmarkRanker()`, 100 runs:

| Graph | Average per report |
|---|---|
| 18 nodes | ~0.31 ms |
| ~30k nodes | ~27 ms |

<img width="800" alt="18 node ranker" src="https://github.com/user-attachments/assets/a35ac3a0-1016-46c5-be73-f70791e3b9bc" />

<img width="800" alt="30k node ranker" src="https://github.com/user-attachments/assets/04491527-d5c0-426e-b23f-889edde4df9f" />

30k nodes is a torture graph, not a typical UI. Still on-demand.

## Interaction

Burst in the example app, Chrome local metrics: INP **48 ms** (pointer on `button.secondary`). That is inside Chrome’s “good” band for this recording. It is not a promise about every app.

<img width="800" alt="INP 48ms" src="https://github.com/user-attachments/assets/2511b309-e613-4a62-9143-eaa3affb6b9c" />

Per-frame bookkeeping in that kind of burst was in the low tenths of a millisecond when we looked. Re-measure if you change the engine.
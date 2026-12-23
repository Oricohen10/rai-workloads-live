# RAI Workloads · Live Part 2

**Live demo:** https://oricohen10.github.io/rai-workloads-live/

Part 2 of the NVIDIA (DSX OS / Run:ai) home assignment, Run, Stop, Copy and Delete in the Workloads table, built as working code from the RAI Mini Design System.

- Every color, space and radius is a design-system token (`--rai-sys-…`, `--rai-comp-…`), with Light and Dark modes
- Icons are the original SVGs from the RAI Mini Icon Library
- Layout matches the Figma frames at 1400 × 900

## What to try

- Hover a row: Run or Stop by status, then Copy and Delete
- Select two rows (click anywhere on a row) and press RUN: the popup says what changes and what stays
- Run or Stop a single workload: no popup, it just happens
- Click the ⓘ next to Pending or Failed
- Click a column header to sort
- Make the window narrower: the table scrolls, Actions stays put, toolbar items move into More
- Switch Light / Dark and reset the data from the bar at the top

One self-contained `index.html`, no build step and no dependencies.

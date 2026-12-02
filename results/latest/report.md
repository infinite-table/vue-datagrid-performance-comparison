# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-02T03:14:23.432Z
- TanStack Table 9.3.1 · AG Grid 36.3.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.9 · Infinite Table 11.0.3
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1018-aws x64 · Intel(R) Xeon(R) 6975P-C × 4
- Served from http://localhost:5570/
- Grid body: 759-760 px high, with the same number of rows in view in every grid (to get there, the setup made the boxes taller: TanStack +2 px, AG Grid +3 px, Infinite +24 px)

The "Infinite vs ..." columns compare Infinite Table with one other grid: the ratio of the medians (Infinite / other, so < 1 means Infinite has the lower value), its 95% bootstrap confidence interval, and the grid that does better. A grid is only named when the interval excludes 1; "≈" means no significant difference. When the other grid has zeros among its values (e.g. 0% blank samples) a ratio means nothing, so the difference of the medians (Infinite − other) and its interval are shown instead, and a grid is only named when that interval excludes 0.

# 1,000,000 rows

Scroll range - browsers cap element sizes (Chrome ~16.7M-33.5M px, depending on the version), so a grid has to map the scrollbar onto the rows when the content is taller than that. One that doesn't can't reach its last rows: its scrolling results are for the rows it can reach, and the same wheel gesture goes over fewer rows in it.

| | TanStack | AG Grid | PrimeVue | Element Plus | Infinite |
|---|---:|---:|---:|---:|---:|
| Last row reachable with the scrollbar | **no** - stops at row 838,860 | yes (1,000,000) | **no** - stops at row 838,881 | **no** - stops at row 838,861 | yes (1,000,000) |
| Native scroll range | 33,553,630 px | 31,999,240 px | 33,553,632 px | 33,553,668 px | 31,999,240 px |
| Content px per scrollbar px | 1.000 | 1.250 | 1.000 | 1.000 | 1.250 |

## mount - 1,000,000 rows

Mount the grid with all the rows (data already in memory). "Visible" = from setState to the end of the first frame committed with the whole viewport (first/last visible row and column) showing the right content. "Settled" = until the first frame committed after the grid's last DOM mutation. Memory is the JS heap retained by the grid after GC (heap after mount - heap before mount).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Time to first rows painted (lower is better) | 626 ms (±12.0) | 2349 ms (±30.6) | 878 ms (±34.9) | 49.2 ms (±3.26) | 494 ms (±17.8) | 0.79 × (0.76–0.85) **Infinite** | 0.21 × (0.20–0.22) **Infinite** | 0.56 × (0.52–0.61) **Infinite** | 10.0 × (9.48–11.4) **Element Plus** |
| Time until settled (lower is better) | 626 ms (±12.0) | 2452 ms (±30.8) | 878 ms (±34.9) | 49.2 ms (±3.26) | 505 ms (±14.9) | 0.81 × (0.79–0.87) **Infinite** | 0.21 × (0.20–0.22) **Infinite** | 0.58 × (0.55–0.62) **Infinite** | 10.3 × (9.69–11.6) **Element Plus** |
| Main thread: layout (lower is better) | 3.74 ms (±0.19) | 8.95 ms (±0.67) | 13.3 ms (±2.39) | 4.74 ms (±0.38) | 3.82 ms (±0.59) | 1.02 × (0.91–1.30) ≈ | 0.43 × (0.38–0.55) **Infinite** | 0.29 × (0.25–0.51) **Infinite** | 0.81 × (0.72–1.04) ≈ |
| Main thread: style recalc (lower is better) | 1.39 ms (±0.21) | 10.4 ms (±0.19) | 10.3 ms (±2.39) | 2.46 ms (±0.03) | 6.83 ms (±0.82) | 4.92 × (3.85–6.02) **TanStack** | 0.66 × (0.64–0.80) **Infinite** | 0.66 × (0.63–1.31) ≈ | 2.78 × (2.71–3.36) **Element Plus** |
| Main thread: all tasks (lower is better) | 628 ms (±12.0) | 2357 ms (±32.1) | 931 ms (±18.0) | 52.6 ms (±2.95) | 533 ms (±16.8) | 0.85 × (0.84–0.92) **Infinite** | 0.23 × (0.22–0.24) **Infinite** | 0.57 × (0.55–0.61) **Infinite** | 10.1 × (9.79–11.3) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 670 MB (±0.00) | 21.6 MB (±0.07) | 2.77 MB (±0.00) | 90.8 MB (±0.00) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.23) **PrimeVue** | 32.8 × (32.8–32.8) **Element Plus** |
| DOM elements in grid (lower is better) | 352 (±0.00) | 637 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.95 × (0.95–0.95) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3905 ms (±120) | 4457 ms (±295) | 10086 ms (±412) | 957 ms (±36.3) | 1450 ms (±53.5) | 0.37 × (0.35–0.39) **Infinite** | 0.33 × (0.31–0.37) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 1.52 × (1.45–1.63) **Element Plus** |
| Ascending: click to settled (lower is better) | 3905 ms (±120) | 4457 ms (±295) | 10086 ms (±412) | 957 ms (±36.3) | 1452 ms (±53.6) | 0.37 × (0.35–0.39) **Infinite** | 0.33 × (0.31–0.37) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 1.52 × (1.45–1.63) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3782 ms (±187) | 4299 ms (±150) | 10162 ms (±473) | 1007 ms (±29.9) | 1544 ms (±65.9) | 0.41 × (0.38–0.43) **Infinite** | 0.36 × (0.33–0.38) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.53 × (1.42–1.60) **Element Plus** |
| Descending: click to settled (lower is better) | 3782 ms (±187) | 4299 ms (±150) | 10162 ms (±473) | 1007 ms (±29.9) | 1544 ms (±65.9) | 0.41 × (0.38–0.43) **Infinite** | 0.36 × (0.33–0.38) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.53 × (1.42–1.60) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3907 ms (±119) | 4462 ms (±295) | 10099 ms (±412) | 1056 ms (±61.7) | 1475 ms (±55.0) | 0.38 × (0.36–0.40) **Infinite** | 0.33 × (0.31–0.38) **Infinite** | 0.15 × (0.14–0.15) **Infinite** | 1.40 × (1.30–1.51) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 3783 ms (±187) | 4302 ms (±151) | 10174 ms (±474) | 1103 ms (±26.1) | 1541 ms (±64.5) | 0.41 × (0.38–0.43) **Infinite** | 0.36 × (0.33–0.38) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.40 × (1.30–1.46) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3361 ms (±186) | 4398 ms (±305) | 8847 ms (±472) | 618 ms (±18.2) | 565 ms (±9.36) | 0.17 × (0.16–0.19) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.91 × (0.87–0.94) **Infinite** |
| Ascending: click to settled (lower is better) | 3361 ms (±186) | 4398 ms (±305) | 8847 ms (±472) | 618 ms (±18.2) | 567 ms (±9.30) | 0.17 × (0.16–0.19) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.92 × (0.88–0.95) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3293 ms (±161) | 4194 ms (±400) | 8919 ms (±452) | 675 ms (±22.2) | 548 ms (±16.4) | 0.17 × (0.15–0.18) **Infinite** | 0.13 × (0.11–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.81 × (0.75–0.84) **Infinite** |
| Descending: click to settled (lower is better) | 3293 ms (±161) | 4194 ms (±400) | 8919 ms (±452) | 675 ms (±22.2) | 548 ms (±16.4) | 0.17 × (0.15–0.18) **Infinite** | 0.13 × (0.11–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.81 × (0.75–0.84) **Infinite** |
| Ascending: main thread, all tasks (lower is better) | 3699 ms (±221) | 4403 ms (±305) | 8861 ms (±471) | 743 ms (±35.4) | 592 ms (±11.7) | 0.16 × (0.15–0.17) **Infinite** | 0.13 × (0.12–0.15) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.80 × (0.74–0.83) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3294 ms (±160) | 4198 ms (±401) | 8939 ms (±454) | 790 ms (±23.6) | 542 ms (±16.6) | 0.16 × (0.15–0.17) **Infinite** | 0.13 × (0.11–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.69 × (0.64–0.72) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 13.4 ms (±0.34) | 26.5 ms (±0.80) | 260 ms (±6.62) | 33.8 ms (±0.46) | 31.8 ms (±0.64) | 2.38 × (2.25–2.42) **TanStack** | 1.20 × (1.14–1.22) **AG Grid** | 0.12 × (0.12–0.13) **Infinite** | 0.94 × (0.90–0.96) **Infinite** |
| Jump to rows painted (worst jump) (lower is better) | 32.2 ms (±2.58) | 59.6 ms (±2.93) | 400 ms (±13.5) | 55.6 ms (±2.58) | 54.7 ms (±1.27) | 1.70 × (1.57–1.91) **TanStack** | 0.92 × (0.86–0.98) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.98 × (0.95–1.07) ≈ |
| Jump to settled (median of jumps) (lower is better) | 13.4 ms (±0.34) | 26.5 ms (±0.80) | 260 ms (±6.62) | 33.8 ms (±0.46) | 31.8 ms (±0.64) | 2.38 × (2.25–2.42) **TanStack** | 1.20 × (1.14–1.22) **AG Grid** | 0.12 × (0.12–0.13) **Infinite** | 0.94 × (0.90–0.96) **Infinite** |
| Main thread, all tasks (all jumps) (lower is better) | 178 ms (±4.49) | 308 ms (±6.50) | 2924 ms (±19.2) | 457 ms (±6.34) | 478 ms (±7.68) | 2.68 × (2.55–2.77) **TanStack** | 1.55 × (1.47–1.56) **AG Grid** | 0.16 × (0.16–0.16) **Infinite** | 1.05 × (1.01–1.07) **Element Plus** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±17.3) | 57.0 % (±7.23) | 12.8 % (±0.27) | 50.0 % (±0.06) | 80.6 % (±9.03) | 0.81 × (0.64–1.31) ≈ | 1.42 × (1.01–1.62) **Infinite** | 6.28 × (4.97–6.39) **Infinite** | 1.61 × (1.28–1.64) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±17.1) | 42.1 % (±7.51) | 77.5 % (±1.47) | 49.5 % (±0.06) | 19.4 % (±9.03) | +19.4 (-18.9 to +36.2) ≈ | 0.46 × (0.37–1.02) ≈ | 0.25 × (0.23–0.47) **Infinite** | 0.39 × (0.36–0.73) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.15) | 0.56 % (±0.50) | 9.63 % (±1.59) | 0.55 % (±0.12) | 0.00 % (±0.00) | 0.00 (-0.34 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 59.7 fps (±0.42) | 5.77 fps (±0.09) | 59.7 fps (±0.14) | 54.8 fps (±1.17) | 0.91 × (0.90–0.94) **TanStack** | 0.92 × (0.90–0.95) **AG Grid** | 9.50 × (9.18–9.79) **Infinite** | 0.92 × (0.90–0.95) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.7 ms (±0.04) | 337 ms (±14.5) | 16.8 ms (±0.04) | 16.8 ms (±7.61) | 1.01 × (1.00–1.99) ≈ | 1.01 × (1.00–1.99) ≈ | 0.05 × (0.05–0.10) **Infinite** | 1.00 × (1.00–1.99) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 33.4 ms (±20.4) | 367 ms (±38.4) | 33.4 ms (±0.04) | 117 ms (±0.09) | 6.94 × (6.94–6.95) **TanStack** | 3.49 × (1.75–6.95) **AG Grid** | 0.32 × (0.28–0.37) **Infinite** | 3.49 × (3.49–3.50) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.54 % (±0.45) | 60.0 % (±2.24) | 0.54 % (±0.24) | 4.76 % (±2.04) | +4.76 (+1.71 to +5.99) **TanStack** | +4.22 (+1.16 to +5.45) **AG Grid** | 0.08 × (0.03–0.10) **Infinite** | 8.86 × (3.19–11.1) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±7.42) | 2464 ms (±61.3) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-16.6 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 66.1 ms (±0.79) | 347 ms (±4.38) | 91.1 ms (±1.84) | 101 ms (±2.89) | 63.1 ms (±1.45) | 0.95 × (0.93–0.99) **Infinite** | 0.18 × (0.18–0.19) **Infinite** | 0.69 × (0.67–0.72) **Infinite** | 0.63 × (0.59–0.65) **Infinite** |
| Main thread: style recalc (lower is better) | 31.7 ms (±1.04) | 110 ms (±9.96) | 59.9 ms (±2.51) | 92.6 ms (±1.51) | 190 ms (±4.47) | 6.00 × (5.59–6.25) **TanStack** | 1.73 × (1.49–1.85) **AG Grid** | 3.17 × (2.99–3.33) **PrimeVue** | 2.05 × (1.99–2.14) **Element Plus** |
| Main thread: all tasks (lower is better) | 771 ms (±17.1) | 1471 ms (±18.9) | 3301 ms (±76.1) | 1982 ms (±24.1) | 1533 ms (±30.6) | 1.99 × (1.89–2.07) **TanStack** | 1.04 × (1.03–1.09) **AG Grid** | 0.46 × (0.46–0.49) **Infinite** | 0.77 × (0.75–0.80) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±10.8) | 100 % (±0.00) | 96.8 % (±0.02) | 80.4 % (±0.09) | 92.7 % (±4.43) | 0.93 × (0.87–1.19) ≈ | 0.93 × (0.87–0.97) **AG Grid** | 0.96 × (0.90–1.00) **PrimeVue** | 1.15 × (1.09–1.20) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±10.4) | 0.00 % (±0.00) | 3.23 % (±0.02) | 18.9 % (±0.09) | 7.33 % (±4.43) | +7.33 (-14.8 to +12.7) ≈ | +7.33 (+3.45 to +12.7) **AG Grid** | 2.27 × (1.07–3.93) **PrimeVue** | 0.39 × (0.18–0.67) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.39) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.68 % (±0.00) | 0.00 % (±0.00) | 0.00 (-0.70 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.00) | 1.00 × (1.00–1.01) ≈ | 1.01 × (1.00–1.01) **AG Grid** | 1.01 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 37.1 ms (±2.07) | 56.4 ms (±4.74) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 18.7 ms (±0.79) | 0.50 × (0.47–0.56) **Infinite** | 0.33 × (0.30–0.38) **Infinite** | +18.7 (+18.2 to +20.1) **PrimeVue** | +18.7 (+18.2 to +20.1) **Element Plus** |
| Main thread: style recalc (lower is better) | 11.3 ms (±0.51) | 30.3 ms (±0.92) | 0.00 ms (±0.00) | 7.46 ms (±0.81) | 24.7 ms (±0.90) | 2.19 × (2.10–2.38) **TanStack** | 0.81 × (0.78–0.87) **Infinite** | +24.7 (+24.3 to +26.4) **PrimeVue** | 3.31 × (2.94–3.89) **Element Plus** |
| Main thread: all tasks (lower is better) | 318 ms (±11.8) | 367 ms (±25.2) | 32.8 ms (±3.85) | 957 ms (±23.0) | 417 ms (±11.0) | 1.31 × (1.26–1.40) **TanStack** | 1.14 × (1.02–1.23) **AG Grid** | 12.7 × (10.8–14.6) **PrimeVue** | 0.44 × (0.43–0.47) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.03 % (±0.67) | 2.57 % (±0.81) | 0.00 % (±0.00) | 2.40 % (±0.62) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 10.1 % (±3.35) | 12.9 % (±4.06) | 0.00 % (±0.00) | 12.0 % (±3.11) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: correct samples (higher is better) | 80.0 % (±0.00) | 80.0 % (±0.00) | 100 % (±0.00) | 80.0 % (±0.00) | 100 % (±0.00) | 1.25 × (1.25–1.25) **Infinite** | 1.25 × (1.25–1.25) **Infinite** | 1.00 × (1.00–1.00) ≈ | 1.25 × (1.25–1.25) **Infinite** |

## correctness-horizontal - 1,000,000 rows

Same kind of horizontal wheel gesture. After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: correct samples (higher is better) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 100 % (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |

## visual-blank-vertical - 1,000,000 rows

Fast vertical wheel gesture (20000px/s) while recording what the compositor actually displays (CDP screencast). Each frame is checked for blank areas: vertical runs of the body with no text where rows should be. Unlike the correctness probe, this also catches the compositor scrolling ahead of the main thread. Screencast capture skips frames under load and adds overhead - compare the grids, not absolute numbers.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Captured frames with blank rows (lower is better) | 7.46 % (±2.02) | 14.8 % (±3.26) | 94.7 % (±0.62) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 1.96 % (±0.82) | 7.56 % (±1.01) | 89.2 % (±0.62) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 12.0 rows (±3.13) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 66.0 (±0.84) | 52.0 (±0.89) | 75.0 (±0.89) | 61.0 (±1.48) | 72.0 (±1.30) | 1.09 × (1.06–1.12) **Infinite** | 1.38 × (1.33–1.42) **Infinite** | 0.96 × (0.95–1.00) ≈ | 1.18 × (1.14–1.23) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 477 ms (±10.3) | 138 ms (±4.89) | 704 ms (±28.1) | 21.6 ms (±1.48) | 390 ms (±27.7) | 0.82 × (0.74–0.89) **Infinite** | 2.84 × (2.56–3.13) **AG Grid** | 0.55 × (0.50–0.61) **Infinite** | 18.1 × (15.6–19.7) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 655 ms (±9.32) | 150 ms (±5.09) | 889 ms (±24.8) | 32.9 ms (±18.4) | 454 ms (±19.9) | 0.69 × (0.65–0.73) **Infinite** | 3.02 × (2.79–3.19) **AG Grid** | 0.51 × (0.48–0.54) **Infinite** | 13.8 × (6.26–15.9) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 477 ms (±10.3) | 138 ms (±4.89) | 704 ms (±28.1) | 21.6 ms (±1.48) | 390 ms (±27.7) | 0.82 × (0.74–0.89) **Infinite** | 2.84 × (2.56–3.13) **AG Grid** | 0.55 × (0.50–0.61) **Infinite** | 18.1 × (15.6–19.7) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.07 ms (±0.10) | 2.84 ms (±0.34) | 9.07 ms (±0.73) | 6.70 ms (±1.83) | 2.19 ms (±0.05) | 0.54 × (0.52–0.56) **Infinite** | 0.77 × (0.68–0.90) **Infinite** | 0.24 × (0.22–0.27) **Infinite** | 0.33 × (0.21–0.37) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.46 ms (±0.07) | 0.00 ms (±0.00) | 1.08 ms (±0.07) | 16.6 ms (±0.24) | +16.6 (+16.3 to +16.9) **TanStack** | 11.4 × (10.5–11.9) **AG Grid** | +16.6 (+16.3 to +16.9) **PrimeVue** | 15.4 × (14.0–16.2) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2606 ms (±48.9) | 695 ms (±26.0) | 3728 ms (±115) | 204 ms (±15.2) | 2026 ms (±137) | 0.78 × (0.70–0.84) **Infinite** | 2.92 × (2.63–3.19) **AG Grid** | 0.54 × (0.49–0.59) **Infinite** | 9.94 × (8.69–10.8) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3947 ms (±210) | 5381 ms (±463) | 8485 ms (±571) | 684 ms (±23.8) | 536 ms (±15.5) | 0.14 × (0.12–0.14) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.78 × (0.74–0.83) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 4137 ms (±171) | 5737 ms (±404) | 8835 ms (±575) | 702 ms (±24.4) | 694 ms (±22.5) | 0.17 × (0.15–0.18) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 0.99 × (0.92–1.04) ≈ |
| Update to settled (median of updates) (lower is better) | 3947 ms (±210) | 5381 ms (±463) | 8485 ms (±571) | 684 ms (±23.8) | 536 ms (±15.5) | 0.14 × (0.12–0.14) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.78 × (0.74–0.83) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 27.5 ms (±0.22) | 15.3 ms (±0.74) | 14.6 ms (±0.22) | 10.3 ms (±0.98) | 8.61 ms (±0.25) | 0.31 × (0.31–0.33) **Infinite** | 0.56 × (0.51–0.59) **Infinite** | 0.59 × (0.58–0.62) **Infinite** | 0.84 × (0.69–0.88) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 19.8 ms (±2.74) | 0.16 ms (±0.01) | 17.3 ms (±2.18) | 7.42 ms (±0.49) | 18.7 ms (±0.92) | 0.95 × (0.92–1.28) ≈ | 118 × (110–131) **AG Grid** | 1.09 × (0.86–1.21) ≈ | 2.53 × (2.28–2.81) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 21395 ms (±901) | 27488 ms (±2362) | 42590 ms (±2835) | 3674 ms (±69.1) | 2843 ms (±60.0) | 0.13 × (0.12–0.14) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.77 × (0.75–0.80) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1416 ms (±19.6) | 273 ms (±12.8) | 567 ms (±4.46) | 48.9 ms (±0.60) | 299 ms (±14.6) | 0.21 × (0.20–0.22) **Infinite** | 1.10 × (1.00–1.16) ≈ | 0.53 × (0.49–0.56) **Infinite** | 6.12 × (5.73–6.48) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1619 ms (±62.0) | 283 ms (±12.7) | 704 ms (±7.60) | 57.1 ms (±4.02) | 372 ms (±18.1) | 0.23 × (0.21–0.24) **Infinite** | 1.32 × (1.18–1.39) **AG Grid** | 0.53 × (0.50–0.55) **Infinite** | 6.52 × (5.63–6.83) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1416 ms (±19.6) | 273 ms (±12.8) | 567 ms (±4.46) | 48.9 ms (±0.60) | 299 ms (±14.6) | 0.21 × (0.20–0.22) **Infinite** | 1.10 × (1.00–1.16) ≈ | 0.53 × (0.49–0.56) **Infinite** | 6.12 × (5.73–6.48) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 3.82 ms (±0.32) | 5.01 ms (±0.16) | 9.74 ms (±0.33) | 6.08 ms (±0.51) | 4.11 ms (±0.12) | 1.08 × (0.94–1.18) ≈ | 0.82 × (0.78–0.88) **Infinite** | 0.42 × (0.40–0.45) **Infinite** | 0.68 × (0.58–0.73) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.14 ms (±0.17) | 0.63 ms (±0.06) | 7.27 ms (±0.21) | 1.51 ms (±0.11) | 17.4 ms (±0.64) | 15.2 × (11.7–16.7) **TanStack** | 27.8 × (23.1–29.1) **AG Grid** | 2.39 × (2.26–2.50) **PrimeVue** | 11.5 × (10.2–12.4) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6597 ms (±177) | 1639 ms (±59.7) | 2968 ms (±25.7) | 351 ms (±3.00) | 1554 ms (±81.1) | 0.24 × (0.22–0.25) **Infinite** | 0.95 × (0.87–1.02) ≈ | 0.52 × (0.49–0.56) **Infinite** | 4.43 × (4.18–4.76) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1916 ms (±19.8) | 844 ms (±20.4) | 0.44 × (0.43–0.46) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2267 ms (±31.9) | 1022 ms (±18.9) | 0.45 × (0.44–0.46) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1916 ms (±19.8) | 844 ms (±20.4) | 0.44 × (0.43–0.46) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.32 ms (±0.20) | 1.25 ms (±0.05) | 0.54 × (0.51–0.64) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 10.8 ms (±0.66) | +10.8 (+9.76 to +11.5) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 10077 ms (±132) | 4409 ms (±72.3) | 0.44 × (0.43–0.45) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 673 ms (±31.1) | 188 ms (±39.2) | 965 ms (±123) | 26.3 ms (±7.97) | 460 ms (±49.9) | 0.68 × (0.61–0.77) **Infinite** | 2.45 × (2.02–3.68) **AG Grid** | 0.48 × (0.39–0.59) **Infinite** | 17.5 × (12.0–29.2) **Element Plus** |
| Update delay, p95 (lower is better) | 571 ms (±9.43) | 122 ms (±3.07) | 682 ms (±20.0) | 16.5 ms (±1.48) | 366 ms (±17.5) | 0.64 × (0.62–0.70) **Infinite** | 2.99 × (2.83–3.26) **AG Grid** | 0.54 × (0.51–0.59) **Infinite** | 22.3 × (20.0–25.8) **Element Plus** |
| Frames committed per second (higher is better) | 1.72 fps (±0.01) | 7.53 fps (±0.22) | 1.21 fps (±0.03) | 57.5 fps (±0.28) | 2.67 fps (±0.09) | 1.55 × (1.45–1.59) **Infinite** | 0.35 × (0.33–0.37) **AG Grid** | 2.20 × (2.05–2.31) **Infinite** | 0.05 × (0.04–0.05) **Element Plus** |
| Gap between frames, p95 (lower is better) | 989 ms (±13.5) | 185 ms (±17.7) | 1343 ms (±33.7) | 29.8 ms (±0.52) | 459 ms (±29.4) | 0.46 × (0.44–0.52) **Infinite** | 2.48 × (2.19–2.78) **AG Grid** | 0.34 × (0.32–0.38) **Infinite** | 15.4 × (14.7–17.2) **Element Plus** |
| Longest gap between frames (lower is better) | 1144 ms (±15.1) | 263 ms (±4.57) | 1557 ms (±36.5) | 137 ms (±30.1) | 498 ms (±37.9) | 0.44 × (0.41–0.49) **Infinite** | 1.89 × (1.78–2.12) **AG Grid** | 0.32 × (0.30–0.36) **Infinite** | 3.63 × (3.34–6.22) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4202 ms (±31.1) | 2519 ms (±60.0) | 4594 ms (±123) | 85.5 ms (±32.2) | 3794 ms (±39.7) | 0.90 × (0.88–0.91) **Infinite** | 1.51 × (1.43–1.53) **AG Grid** | 0.83 × (0.79–0.84) **Infinite** | 44.4 × (40.6–145) **Element Plus** |
| Main thread: layout (lower is better) | 5.78 ms (±0.11) | 16.0 ms (±1.73) | 9.52 ms (±0.52) | 153 ms (±7.53) | 5.18 ms (±0.21) | 0.90 × (0.82–0.91) **Infinite** | 0.32 × (0.26–0.34) **Infinite** | 0.54 × (0.49–0.57) **Infinite** | 0.03 × (0.03–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 8.42 ms (±2.65) | 0.00 ms (±0.00) | 24.1 ms (±1.84) | 37.2 ms (±5.39) | +37.2 (+33.9 to +48.0) **TanStack** | 4.42 × (2.69–5.70) **AG Grid** | +37.2 (+33.9 to +48.0) **PrimeVue** | 1.54 × (1.34–1.99) **Element Plus** |
| Main thread: all tasks (lower is better) | 4667 ms (±25.1) | 4172 ms (±41.4) | 4946 ms (±123) | 2546 ms (±60.9) | 4441 ms (±48.9) | 0.95 × (0.94–0.96) **Infinite** | 1.06 × (1.05–1.09) **AG Grid** | 0.90 × (0.86–0.92) **Infinite** | 1.74 × (1.66–1.78) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 7793 ms (±1454) | 6893 ms (±241) | 13960 ms (±709) | 978 ms (±108) | 709 ms (±143) | 0.09 × (0.07–0.15) **Infinite** | 0.10 × (0.08–0.14) **Infinite** | 0.05 × (0.04–0.07) **Infinite** | 0.73 × (0.59–0.97) **Infinite** |
| Update delay, p95 (lower is better) | 3806 ms (±227) | 5011 ms (±102) | 8869 ms (±446) | 675 ms (±11.0) | 563 ms (±28.2) | 0.15 × (0.13–0.16) **Infinite** | 0.11 × (0.11–0.12) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.83 × (0.79–0.90) **Infinite** |
| Frames committed per second (higher is better) | 0.17 fps (±0.02) | 0.09 fps (±0.00) | 0.06 fps (±0.00) | 1.21 fps (±0.03) | 1.73 fps (±0.05) | 10.3 × (10.0–15.0) **Infinite** | 18.8 × (18.0–19.8) **Infinite** | 31.0 × (29.1–32.9) **Infinite** | 1.43 × (1.38–1.51) **Infinite** |
| Gap between frames, p95 (lower is better) | 7578 ms (±520) | 10873 ms (±241) | 17940 ms (±709) | 1328 ms (±21.7) | 704 ms (±21.5) | 0.09 × (0.08–0.10) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.04 × (0.04–0.04) **Infinite** | 0.53 × (0.51–0.56) **Infinite** |
| Longest gap between frames (lower is better) | 7766 ms (±445) | 10873 ms (±241) | 17940 ms (±709) | 1543 ms (±28.7) | 732 ms (±12.9) | 0.09 × (0.08–0.10) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.04 × (0.04–0.04) **Infinite** | 0.47 × (0.46–0.49) **Infinite** |
| Long tasks: total blocking time (lower is better) | 11623 ms (±1431) | 10773 ms (±241) | 17840 ms (±709) | 4607 ms (±108) | 4210 ms (±123) | 0.36 × (0.35–0.49) **Infinite** | 0.39 × (0.38–0.41) **Infinite** | 0.24 × (0.23–0.25) **Infinite** | 0.91 × (0.88–0.95) **Infinite** |
| Main thread: layout (lower is better) | 3.54 ms (±0.84) | 6.85 ms (±0.32) | 6.76 ms (±0.10) | 15.9 ms (±0.42) | 13.8 ms (±0.43) | 3.88 × (3.39–7.31) **TanStack** | 2.01 × (1.91–2.14) **AG Grid** | 2.04 × (1.97–2.15) **PrimeVue** | 0.87 × (0.84–0.92) **Infinite** |
| Main thread: style recalc (lower is better) | 1.86 ms (±0.34) | 0.03 ms (±0.00) | 4.34 ms (±0.49) | 10.9 ms (±0.60) | 29.1 ms (±2.41) | 15.7 × (14.1–24.3) **TanStack** | 881 × (830–1054) **AG Grid** | 6.70 × (5.45–7.79) **PrimeVue** | 2.66 × (2.45–3.09) **Element Plus** |
| Main thread: all tasks (lower is better) | 11774 ms (±1454) | 10875 ms (±241) | 17964 ms (±688) | 5163 ms (±174) | 4690 ms (±141) | 0.40 × (0.38–0.54) **Infinite** | 0.43 × (0.42–0.45) **Infinite** | 0.26 × (0.25–0.28) **Infinite** | 0.91 × (0.88–0.98) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1104 ms (±40.2) | 425 ms (±48.0) | 785 ms (±108) | 62.8 ms (±14.6) | 418 ms (±53.4) | 0.38 × (0.29–0.41) **Infinite** | 0.98 × (0.72–1.09) ≈ | 0.53 × (0.38–0.61) **Infinite** | 6.66 × (4.39–8.87) **Element Plus** |
| Update delay, p95 (lower is better) | 1400 ms (±23.5) | 284 ms (±7.29) | 575 ms (±14.7) | 41.7 ms (±2.91) | 283 ms (±9.03) | 0.20 × (0.20–0.21) **Infinite** | 1.00 × (0.96–1.06) ≈ | 0.49 × (0.48–0.52) **Infinite** | 6.80 × (6.63–8.04) **Element Plus** |
| Frames committed per second (higher is better) | 0.59 fps (±0.00) | 3.38 fps (±0.14) | 1.47 fps (±0.03) | 23.4 fps (±0.38) | 3.39 fps (±0.09) | 5.75 × (5.47–5.90) **Infinite** | 1.00 × (0.95–1.09) ≈ | 2.31 × (2.20–2.41) **Infinite** | 0.15 × (0.14–0.15) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2410 ms (±40.6) | 508 ms (±49.0) | 1100 ms (±17.9) | 50.0 ms (±3.14) | 371 ms (±10.4) | 0.15 × (0.15–0.16) **Infinite** | 0.73 × (0.70–0.88) **Infinite** | 0.34 × (0.33–0.35) **Infinite** | 7.43 × (6.90–8.00) **Element Plus** |
| Longest gap between frames (lower is better) | 2504 ms (±44.3) | 531 ms (±19.4) | 1315 ms (±19.0) | 106 ms (±6.81) | 408 ms (±11.5) | 0.16 × (0.15–0.17) **Infinite** | 0.77 × (0.70–0.79) **Infinite** | 0.31 × (0.30–0.32) **Infinite** | 3.83 × (3.47–4.09) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4884 ms (±40.2) | 3629 ms (±64.7) | 4364 ms (±108) | 43.8 ms (±23.7) | 3546 ms (±46.5) | 0.73 × (0.71–0.74) **Infinite** | 0.98 × (0.95–1.00) **Infinite** | 0.81 × (0.78–0.83) **Infinite** | 81.0 × (38.5–113) **Element Plus** |
| Main thread: layout (lower is better) | 2.57 ms (±0.21) | 13.7 ms (±1.04) | 15.8 ms (±0.58) | 93.0 ms (±0.98) | 10.4 ms (±0.21) | 4.05 × (3.70–4.53) **TanStack** | 0.76 × (0.75–0.89) **Infinite** | 0.66 × (0.64–0.71) **Infinite** | 0.11 × (0.11–0.12) **Infinite** |
| Main thread: style recalc (lower is better) | 0.94 ms (±0.03) | 1.83 ms (±0.36) | 10.1 ms (±0.51) | 17.9 ms (±0.55) | 46.8 ms (±1.32) | 49.8 × (46.3–51.1) **TanStack** | 25.5 × (19.1–29.5) **AG Grid** | 4.63 × (4.38–5.12) **PrimeVue** | 2.61 × (2.47–2.76) **Element Plus** |
| Main thread: all tasks (lower is better) | 5085 ms (±38.6) | 4406 ms (±48.2) | 4766 ms (±108) | 4035 ms (±14.5) | 4399 ms (±54.1) | 0.87 × (0.84–0.87) **Infinite** | 1.00 × (0.97–1.01) ≈ | 0.92 × (0.89–0.94) **Infinite** | 1.09 × (1.07–1.10) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3233 ms (±66.8) | 1018 ms (±68.0) | 0.31 × (0.30–0.35) **Infinite** |
| Update delay, p95 (lower is better) | 1761 ms (±17.6) | 762 ms (±10.8) | 0.43 × (0.43–0.45) **Infinite** |
| Frames committed per second (higher is better) | 0.42 fps (±0.00) | 1.20 fps (±0.02) | 2.89 × (2.81–2.93) **Infinite** |
| Gap between frames, p95 (lower is better) | 3528 ms (±25.1) | 967 ms (±26.4) | 0.27 × (0.27–0.28) **Infinite** |
| Longest gap between frames (lower is better) | 3726 ms (±26.5) | 970 ms (±31.5) | 0.26 × (0.25–0.27) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7013 ms (±66.8) | 4673 ms (±67.6) | 0.67 × (0.66–0.68) **Infinite** |
| Main thread: layout (lower is better) | 1.10 ms (±0.10) | 1.45 ms (±0.04) | 1.32 × (1.13–1.41) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.2 ms (±0.38) | +11.2 (+11.0 to +11.9) **TanStack** |
| Main thread: all tasks (lower is better) | 7214 ms (±66.9) | 5001 ms (±66.2) | 0.69 × (0.68–0.71) **Infinite** |

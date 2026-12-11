# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-10T23:15:31.282Z
- TanStack Table 9.3.1 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.9 · Infinite Table 12.1.0
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1020-azure x64 · AMD EPYC 9V45 96-Core Processor × 4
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

Mount the grid with all the rows (data already in memory). "Visible" = from setState to the end of the first frame committed with the whole viewport (first/last visible row and column) showing the right content. "Settled" = until the first frame committed after the grid's last DOM mutation. Memory = what the grid retains after GC: the JS heap and the ArrayBuffers it adds (after mount - before mount), plus all of the page's WebAssembly memory - nothing but a grid would use WebAssembly on these pages, so it is all the grid's, rows it copied before the mount included.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Time to first rows painted (lower is better) | 499 ms (±7.74) | 1965 ms (±26.2) | 719 ms (±12.4) | 41.8 ms (±2.34) | 414 ms (±17.9) | 0.83 × (0.79–0.88) **Infinite** | 0.21 × (0.20–0.22) **Infinite** | 0.58 × (0.55–0.61) **Infinite** | 9.92 × (9.15–10.8) **Element Plus** |
| Time until settled (lower is better) | 499 ms (±7.74) | 2068 ms (±26.2) | 719 ms (±12.4) | 41.8 ms (±2.34) | 424 ms (±18.1) | 0.85 × (0.81–0.91) **Infinite** | 0.20 × (0.19–0.22) **Infinite** | 0.59 × (0.56–0.63) **Infinite** | 10.1 × (9.44–11.0) **Element Plus** |
| Main thread: layout (lower is better) | 3.44 ms (±0.12) | 5.63 ms (±0.19) | 12.7 ms (±1.63) | 4.13 ms (±0.11) | 3.40 ms (±0.09) | 0.99 × (0.91–1.01) ≈ | 0.60 × (0.57–0.63) **Infinite** | 0.27 × (0.26–0.37) **Infinite** | 0.82 × (0.79–0.86) **Infinite** |
| Main thread: style recalc (lower is better) | 1.54 ms (±0.16) | 11.3 ms (±0.14) | 10.2 ms (±1.54) | 2.68 ms (±0.09) | 6.16 ms (±0.27) | 3.99 × (3.28–4.31) **TanStack** | 0.54 × (0.52–0.59) **Infinite** | 0.60 × (0.58–0.90) **Infinite** | 2.30 × (2.18–2.48) **Element Plus** |
| Main thread: all tasks (lower is better) | 503 ms (±5.54) | 2001 ms (±24.1) | 790 ms (±26.1) | 44.9 ms (±2.20) | 443 ms (±18.3) | 0.88 × (0.85–0.95) **Infinite** | 0.22 × (0.21–0.24) **Infinite** | 0.56 × (0.54–0.62) **Infinite** | 9.87 × (9.29–10.9) **Element Plus** |
| Memory retained by grid: total (lower is better) | 303 MB (±0.01) | 659 MB (±0.00) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.8 MB (±0.00) | 0.30 × (0.30–0.30) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.01) | 659 MB (±0.00) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 90.8 MB (±0.00) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.19–4.20) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.08 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.05 × (0.05–0.05) **Infinite** | 0.04 × (0.02–0.04) **Infinite** | 1.52 × (1.52–1.52) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4056 ms (±400) | 3330 ms (±149) | 8098 ms (±169) | 887 ms (±64.8) | 1387 ms (±64.8) | 0.34 × (0.33–0.43) **Infinite** | 0.42 × (0.38–0.45) **Infinite** | 0.17 × (0.17–0.19) **Infinite** | 1.56 × (1.40–1.70) **Element Plus** |
| Ascending: click to settled (lower is better) | 4056 ms (±400) | 3330 ms (±149) | 8098 ms (±169) | 887 ms (±64.8) | 1390 ms (±65.0) | 0.34 × (0.33–0.43) **Infinite** | 0.42 × (0.38–0.45) **Infinite** | 0.17 × (0.17–0.19) **Infinite** | 1.57 × (1.40–1.70) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3737 ms (±311) | 3318 ms (±113) | 8106 ms (±124) | 910 ms (±87.0) | 597 ms (±42.5) | 0.16 × (0.14–0.18) **Infinite** | 0.18 × (0.16–0.20) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.66 × (0.55–0.72) **Infinite** |
| Descending: click to settled (lower is better) | 3737 ms (±311) | 3318 ms (±113) | 8106 ms (±124) | 910 ms (±87.0) | 597 ms (±42.5) | 0.16 × (0.14–0.18) **Infinite** | 0.18 × (0.16–0.20) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.66 × (0.55–0.72) **Infinite** |
| Ascending: main thread, all tasks (lower is better) | 4059 ms (±400) | 3335 ms (±149) | 8114 ms (±168) | 961 ms (±93.5) | 1417 ms (±66.6) | 0.35 × (0.34–0.44) **Infinite** | 0.42 × (0.39–0.46) **Infinite** | 0.17 × (0.17–0.19) **Infinite** | 1.47 × (1.25–1.61) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 3737 ms (±310) | 3321 ms (±113) | 8121 ms (±124) | 1045 ms (±82.9) | 591 ms (±42.4) | 0.16 × (0.14–0.18) **Infinite** | 0.18 × (0.16–0.19) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.57 × (0.50–0.64) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 2729 ms (±59.5) | 3357 ms (±156) | 6498 ms (±107) | 542 ms (±17.5) | 454 ms (±16.2) | 0.17 × (0.16–0.18) **Infinite** | 0.14 × (0.13–0.14) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.84 × (0.80–0.90) **Infinite** |
| Ascending: click to settled (lower is better) | 2729 ms (±59.5) | 3357 ms (±156) | 6498 ms (±107) | 542 ms (±17.5) | 456 ms (±16.3) | 0.17 × (0.16–0.18) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.84 × (0.80–0.91) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 2616 ms (±87.0) | 3410 ms (±84.2) | 6520 ms (±149) | 548 ms (±12.7) | 421 ms (±30.3) | 0.16 × (0.15–0.19) **Infinite** | 0.12 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.77 × (0.75–0.89) **Infinite** |
| Descending: click to settled (lower is better) | 2616 ms (±87.0) | 3410 ms (±84.2) | 6520 ms (±149) | 548 ms (±12.7) | 421 ms (±30.3) | 0.16 × (0.15–0.19) **Infinite** | 0.12 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.77 × (0.75–0.89) **Infinite** |
| Ascending: main thread, all tasks (lower is better) | 3131 ms (±229) | 3362 ms (±156) | 6515 ms (±107) | 587 ms (±49.8) | 480 ms (±16.6) | 0.15 × (0.15–0.18) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.82 × (0.74–0.93) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 2617 ms (±87.0) | 3413 ms (±84.3) | 6536 ms (±150) | 602 ms (±75.0) | 413 ms (±29.9) | 0.16 × (0.15–0.18) **Infinite** | 0.12 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.69 × (0.57–0.80) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 11.6 ms (±0.15) | 23.3 ms (±0.30) | 222 ms (±4.08) | 28.7 ms (±1.07) | 27.6 ms (±0.18) | 2.38 × (2.32–2.41) **TanStack** | 1.19 × (1.16–1.20) **AG Grid** | 0.12 × (0.12–0.13) **Infinite** | 0.96 × (0.91–0.99) **Infinite** |
| Jump to rows painted (worst jump) (lower is better) | 31.0 ms (±2.30) | 54.5 ms (±2.28) | 309 ms (±15.4) | 48.1 ms (±5.52) | 42.9 ms (±4.04) | 1.38 × (1.28–1.66) **TanStack** | 0.79 × (0.75–0.94) **Infinite** | 0.14 × (0.13–0.17) **Infinite** | 0.89 × (0.72–1.07) ≈ |
| Jump to settled (median of jumps) (lower is better) | 11.6 ms (±0.15) | 23.3 ms (±0.30) | 222 ms (±4.08) | 28.7 ms (±1.07) | 27.6 ms (±0.18) | 2.38 × (2.32–2.41) **TanStack** | 1.19 × (1.16–1.20) **AG Grid** | 0.12 × (0.12–0.13) **Infinite** | 0.96 × (0.91–0.99) **Infinite** |
| Main thread, all tasks (all jumps) (lower is better) | 159 ms (±2.03) | 289 ms (±3.75) | 2527 ms (±34.6) | 388 ms (±17.0) | 397 ms (±12.0) | 2.50 × (2.40–2.60) **TanStack** | 1.37 × (1.32–1.45) **AG Grid** | 0.16 × (0.15–0.17) **Infinite** | 1.02 × (0.94–1.06) ≈ |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±0.00) | 57.6 % (±4.97) | 15.8 % (±0.81) | 49.9 % (±0.08) | 77.2 % (±8.66) | 0.77 × (0.61–0.79) **TanStack** | 1.34 × (1.03–1.51) **Infinite** | 4.89 × (3.71–5.08) **Infinite** | 1.55 × (1.22–1.59) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±0.00) | 41.5 % (±5.08) | 80.2 % (±0.68) | 49.3 % (±0.08) | 22.3 % (±8.62) | +22.3 (+20.7 to +39.2) **TanStack** | 0.54 × (0.46–0.97) **Infinite** | 0.28 × (0.26–0.49) **Infinite** | 0.45 × (0.42–0.79) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.00) | 0.96 % (±0.30) | 3.38 % (±0.71) | 0.83 % (±0.15) | 0.00 % (±0.31) | 0.00 (0.00 to +0.57) ≈ | 0.00 × (0.00–0.67) **Infinite** | 0.00 × (0.00–0.19) **Infinite** | 0.00 × (0.00–1.03) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 59.4 fps (±0.29) | 7.04 fps (±0.28) | 59.4 fps (±0.18) | 56.8 fps (±0.71) | 0.95 × (0.92–0.95) **TanStack** | 0.96 × (0.93–0.96) **AG Grid** | 8.06 × (7.61–8.43) **Infinite** | 0.96 × (0.93–0.96) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 250 ms (±18.9) | 16.7 ms (±0.04) | 16.8 ms (±3.68) | 1.01 × (1.00–1.50) ≈ | 1.00 × (1.00–1.49) ≈ | 0.07 × (0.06–0.10) **Infinite** | 1.01 × (1.00–1.50) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 33.3 ms (±11.7) | 267 ms (±40.1) | 33.4 ms (±0.05) | 99.9 ms (±14.9) | 5.95 × (3.97–5.95) **TanStack** | 3.00 × (2.00–5.95) **AG Grid** | 0.37 × (0.25–0.40) **Infinite** | 2.99 × (2.00–3.00) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 1.09 % (±0.49) | 60.9 % (±1.44) | 1.08 % (±0.30) | 3.41 % (±1.12) | +3.41 (+2.27 to +5.26) **TanStack** | +2.32 (+1.19 to +4.18) **AG Grid** | 0.06 × (0.04–0.09) **Infinite** | 3.17 × (2.11–6.41) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 2104 ms (±41.4) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 64.6 ms (±6.05) | 302 ms (±21.0) | 106 ms (±2.19) | 104 ms (±6.99) | 70.2 ms (±4.26) | 1.09 × (0.90–1.17) ≈ | 0.23 × (0.20–0.25) **Infinite** | 0.66 × (0.60–0.71) **Infinite** | 0.67 × (0.59–0.73) **Infinite** |
| Main thread: style recalc (lower is better) | 34.1 ms (±2.96) | 101 ms (±8.84) | 74.7 ms (±3.14) | 99.9 ms (±12.3) | 198 ms (±12.1) | 5.80 × (4.86–6.29) **TanStack** | 1.96 × (1.62–2.07) **AG Grid** | 2.65 × (2.42–2.88) **PrimeVue** | 1.98 × (1.58–2.15) **Element Plus** |
| Main thread: all tasks (lower is better) | 726 ms (±50.9) | 1274 ms (±114) | 3036 ms (±28.5) | 2059 ms (±128) | 1544 ms (±68.2) | 2.13 × (1.83–2.21) **TanStack** | 1.21 × (1.02–1.27) **AG Grid** | 0.51 × (0.47–0.51) **Infinite** | 0.75 × (0.67–0.82) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±10.9) | 100 % (±12.7) | 96.7 % (±0.43) | 80.3 % (±0.00) | 93.8 % (±2.69) | 0.94 × (0.90–1.19) ≈ | 0.94 × (0.90–1.31) ≈ | 0.97 × (0.93–0.99) **PrimeVue** | 1.17 × (1.12–1.19) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±10.3) | 0.00 % (±12.0) | 3.25 % (±0.43) | 19.0 % (±0.00) | 6.21 % (±2.69) | +6.21 (-14.2 to +9.93) ≈ | +6.21 (-20.9 to +9.93) ≈ | 1.91 × (1.31–3.92) **PrimeVue** | 0.33 × (0.22–0.52) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.63) | 0.00 % (±0.78) | 0.00 % (±0.00) | 0.68 % (±0.00) | 0.00 % (±0.00) | 0.00 (-1.42 to 0.00) ≈ | 0.00 (-1.55 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.22) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.7 ms (±0.05) | 0.99 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.38) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (0.50–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.37) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (-0.82 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 37.2 ms (±1.90) | 55.2 ms (±7.99) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 20.1 ms (±1.25) | 0.54 × (0.47–0.60) **Infinite** | 0.36 × (0.28–0.41) **Infinite** | +20.1 (+19.1 to +22.2) **PrimeVue** | +20.1 (+19.1 to +22.2) **Element Plus** |
| Main thread: style recalc (lower is better) | 12.2 ms (±0.29) | 30.3 ms (±1.21) | 0.00 ms (±0.00) | 8.13 ms (±1.05) | 25.1 ms (±1.49) | 2.06 × (1.95–2.28) **TanStack** | 0.83 × (0.76–0.92) **Infinite** | +25.1 (+24.0 to +27.8) **PrimeVue** | 3.08 × (2.53–3.57) **Element Plus** |
| Main thread: all tasks (lower is better) | 305 ms (±7.46) | 365 ms (±40.5) | 17.3 ms (±4.05) | 869 ms (±37.7) | 380 ms (±21.9) | 1.24 × (1.18–1.38) **TanStack** | 1.04 × (0.85–1.15) ≈ | 22.0 × (14.5–24.3) **PrimeVue** | 0.44 × (0.41–0.48) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.78 % (±0.64) | 2.13 % (±0.61) | 0.00 % (±0.00) | 2.11 % (±0.88) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 13.9 % (±3.18) | 10.7 % (±3.06) | 0.00 % (±0.00) | 10.5 % (±4.38) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 6.15 % (±3.22) | 14.0 % (±3.87) | 94.6 % (±0.69) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 1.12 % (±1.20) | 6.99 % (±0.18) | 90.0 % (±0.61) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 5.00 rows (±4.56) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 67.0 (±1.87) | 57.0 (±0.89) | 74.0 (±0.55) | 64.0 (±2.07) | 73.0 (±1.14) | 1.09 × (1.04–1.14) **Infinite** | 1.28 × (1.26–1.34) **Infinite** | 0.99 × (0.97–1.01) ≈ | 1.14 × (1.11–1.21) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 365 ms (±11.6) | 70.2 ms (±7.42) | 567 ms (±7.12) | 17.9 ms (±0.79) | 225 ms (±2.59) | 0.62 × (0.59–0.64) **Infinite** | 3.20 × (2.61–3.30) **AG Grid** | 0.40 × (0.39–0.41) **Infinite** | 12.5 × (12.0–13.4) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 532 ms (±7.04) | 84.9 ms (±7.32) | 681 ms (±15.0) | 26.0 ms (±1.28) | 317 ms (±8.48) | 0.59 × (0.57–0.62) **Infinite** | 3.73 × (3.17–3.92) **AG Grid** | 0.47 × (0.45–0.49) **Infinite** | 12.2 × (11.6–13.2) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 365 ms (±11.6) | 70.2 ms (±7.42) | 567 ms (±7.12) | 17.9 ms (±0.79) | 225 ms (±2.59) | 0.62 × (0.59–0.64) **Infinite** | 3.20 × (2.61–3.30) **AG Grid** | 0.40 × (0.39–0.41) **Infinite** | 12.5 × (12.0–13.4) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 3.79 ms (±0.31) | 2.86 ms (±0.07) | 9.21 ms (±0.31) | 5.90 ms (±0.37) | 2.07 ms (±0.06) | 0.55 × (0.47–0.58) **Infinite** | 0.73 × (0.70–0.77) **Infinite** | 0.23 × (0.22–0.24) **Infinite** | 0.35 × (0.32–0.38) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.35 ms (±0.05) | 0.00 ms (±0.00) | 0.83 ms (±0.07) | 17.3 ms (±0.85) | +17.3 (+17.0 to +19.1) **TanStack** | 12.8 × (12.0–14.1) **AG Grid** | +17.3 (+17.0 to +19.1) **PrimeVue** | 20.8 × (18.8–23.7) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2033 ms (±24.9) | 363 ms (±40.6) | 2919 ms (±18.4) | 163 ms (±5.70) | 1229 ms (±15.2) | 0.60 × (0.59–0.62) **Infinite** | 3.38 × (2.75–3.52) **AG Grid** | 0.42 × (0.41–0.42) **Infinite** | 7.55 × (7.21–7.86) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3240 ms (±236) | 3972 ms (±98.8) | 6379 ms (±217) | 520 ms (±9.09) | 394 ms (±15.6) | 0.12 × (0.11–0.13) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.76 × (0.73–0.81) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3517 ms (±405) | 4126 ms (±124) | 6544 ms (±166) | 535 ms (±9.21) | 500 ms (±30.7) | 0.14 × (0.11–0.15) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 0.93 × (0.85–1.00) **Infinite** |
| Update to settled (median of updates) (lower is better) | 3240 ms (±236) | 3972 ms (±98.8) | 6379 ms (±217) | 520 ms (±9.09) | 394 ms (±15.6) | 0.12 × (0.11–0.13) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.76 × (0.73–0.81) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 26.7 ms (±15.8) | 14.0 ms (±3.92) | 13.5 ms (±0.27) | 9.85 ms (±0.51) | 8.35 ms (±0.12) | 0.31 × (0.19–1.48) ≈ | 0.60 × (0.37–0.62) **Infinite** | 0.62 × (0.60–0.63) **Infinite** | 0.85 × (0.76–0.87) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 15.3 ms (±6.81) | 0.13 ms (±0.00) | 15.6 ms (±0.60) | 8.09 ms (±0.60) | 18.1 ms (±0.65) | 1.19 × (0.91–4.07) ≈ | 136 × (128–141) **AG Grid** | 1.16 × (1.07–1.21) **PrimeVue** | 2.24 × (2.00–2.49) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 18135 ms (±871) | 20276 ms (±442) | 31950 ms (±575) | 2814 ms (±64.2) | 2089 ms (±71.4) | 0.12 × (0.10–0.12) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.74 × (0.71–0.78) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1220 ms (±19.5) | 222 ms (±2.90) | 459 ms (±15.1) | 33.1 ms (±2.26) | 191 ms (±5.73) | 0.16 × (0.15–0.17) **Infinite** | 0.86 × (0.84–0.92) **Infinite** | 0.42 × (0.39–0.44) **Infinite** | 5.78 × (5.15–6.21) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1374 ms (±23.8) | 230 ms (±6.78) | 571 ms (±18.7) | 40.2 ms (±1.30) | 269 ms (±7.84) | 0.20 × (0.18–0.20) **Infinite** | 1.17 × (1.07–1.19) **AG Grid** | 0.47 × (0.45–0.49) **Infinite** | 6.70 × (6.25–6.75) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1220 ms (±19.5) | 222 ms (±2.90) | 459 ms (±15.1) | 33.1 ms (±2.26) | 191 ms (±5.73) | 0.16 × (0.15–0.17) **Infinite** | 0.86 × (0.84–0.92) **Infinite** | 0.42 × (0.39–0.44) **Infinite** | 5.78 × (5.15–6.21) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 3.85 ms (±2.72) | 3.88 ms (±0.47) | 9.98 ms (±0.33) | 5.67 ms (±0.21) | 3.82 ms (±0.02) | 0.99 × (0.38–1.01) ≈ | 0.98 × (0.78–1.00) ≈ | 0.38 × (0.37–0.41) **Infinite** | 0.67 × (0.64–0.71) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.17 ms (±0.10) | 2.70 ms (±0.14) | 6.26 ms (±0.24) | 1.30 ms (±0.07) | 16.7 ms (±0.14) | 14.2 × (12.1–14.6) **TanStack** | 6.17 × (5.64–6.36) **AG Grid** | 2.66 × (2.48–2.74) **PrimeVue** | 12.8 × (11.6–13.3) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 5779 ms (±64.9) | 1380 ms (±16.9) | 2375 ms (±40.7) | 317 ms (±6.85) | 1035 ms (±19.6) | 0.18 × (0.17–0.18) **Infinite** | 0.75 × (0.73–0.77) **Infinite** | 0.44 × (0.42–0.44) **Infinite** | 3.27 × (3.17–3.37) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1603 ms (±27.8) | 759 ms (±9.35) | 0.47 × (0.46–0.49) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1827 ms (±116) | 929 ms (±12.9) | 0.51 × (0.45–0.53) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1603 ms (±27.8) | 759 ms (±9.35) | 0.47 × (0.46–0.49) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.03 ms (±0.04) | 1.16 ms (±0.04) | 0.57 × (0.55–0.61) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 10.1 ms (±0.32) | +10.1 (+9.76 to +10.6) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 8224 ms (±260) | 3955 ms (±37.6) | 0.48 × (0.46–0.50) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 859 ms (±64.7) | 101 ms (±16.5) | 715 ms (±159) | 28.1 ms (±5.64) | 388 ms (±97.1) | 0.45 × (0.29–0.59) **Infinite** | 3.86 × (2.46–5.84) **AG Grid** | 0.54 × (0.32–0.70) **Infinite** | 13.8 × (8.79–17.8) **Element Plus** |
| Update delay, p95 (lower is better) | 469 ms (±15.3) | 71.3 ms (±5.22) | 553 ms (±24.6) | 15.6 ms (±0.93) | 271 ms (±16.7) | 0.58 × (0.55–0.64) **Infinite** | 3.80 × (3.54–4.38) **AG Grid** | 0.49 × (0.45–0.54) **Infinite** | 17.3 × (15.7–19.7) **Element Plus** |
| Frames committed per second (higher is better) | 2.27 fps (±0.07) | 14.7 fps (±0.93) | 1.49 fps (±0.05) | 58.3 fps (±0.10) | 4.12 fps (±0.27) | 1.82 × (1.57–1.94) **Infinite** | 0.28 × (0.24–0.31) **AG Grid** | 2.76 × (2.39–2.95) **Infinite** | 0.07 × (0.06–0.07) **Element Plus** |
| Gap between frames, p95 (lower is better) | 754 ms (±21.8) | 124 ms (±8.43) | 1042 ms (±47.5) | 27.2 ms (±0.65) | 354 ms (±18.4) | 0.47 × (0.44–0.52) **Infinite** | 2.86 × (2.79–3.33) **AG Grid** | 0.34 × (0.31–0.38) **Infinite** | 13.0 × (12.4–14.4) **Element Plus** |
| Longest gap between frames (lower is better) | 898 ms (±13.9) | 152 ms (±5.75) | 1233 ms (±57.5) | 74.2 ms (±3.85) | 389 ms (±37.4) | 0.43 × (0.41–0.50) **Infinite** | 2.55 × (2.37–2.98) **AG Grid** | 0.32 × (0.29–0.37) **Infinite** | 5.24 × (4.77–6.10) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4238 ms (±46.0) | 1021 ms (±188) | 4294 ms (±159) | 22.7 ms (±10.4) | 3358 ms (±136) | 0.79 × (0.76–0.84) **Infinite** | 3.29 × (2.52–3.82) **AG Grid** | 0.78 × (0.73–0.83) **Infinite** | 148 × (111–664) **Element Plus** |
| Main thread: layout (lower is better) | 7.72 ms (±0.31) | 33.4 ms (±2.21) | 11.5 ms (±0.41) | 136 ms (±15.0) | 6.92 ms (±0.17) | 0.90 × (0.86–0.98) **Infinite** | 0.21 × (0.20–0.24) **Infinite** | 0.60 × (0.54–0.61) **Infinite** | 0.05 × (0.04–0.05) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 16.0 ms (±1.16) | 0.00 ms (±0.00) | 21.7 ms (±4.06) | 54.2 ms (±1.25) | +54.2 (+51.7 to +54.9) **TanStack** | 3.38 × (3.14–3.78) **AG Grid** | +54.2 (+51.7 to +54.9) **PrimeVue** | 2.49 × (1.76–2.54) **Element Plus** |
| Main thread: all tasks (lower is better) | 4841 ms (±68.4) | 4079 ms (±13.6) | 4711 ms (±159) | 2272 ms (±129) | 4369 ms (±97.2) | 0.90 × (0.87–0.93) **Infinite** | 1.07 × (1.04–1.10) **AG Grid** | 0.93 × (0.87–0.95) **Infinite** | 1.92 × (1.71–1.97) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 7232 ms (±1616) | 5429 ms (±1487) | 10376 ms (±1647) | 722 ms (±95.4) | 735 ms (±156) | 0.10 × (0.06–0.16) **Infinite** | 0.14 × (0.08–0.16) **Infinite** | 0.07 × (0.04–0.08) **Infinite** | 1.02 × (0.62–1.18) ≈ |
| Update delay, p95 (lower is better) | 3762 ms (±314) | 3988 ms (±378) | 7004 ms (±783) | 592 ms (±46.6) | 441 ms (±76.1) | 0.12 × (0.11–0.16) **Infinite** | 0.11 × (0.09–0.15) **Infinite** | 0.06 × (0.05–0.08) **Infinite** | 0.74 × (0.65–1.00) **Infinite** |
| Frames committed per second (higher is better) | 0.18 fps (±0.03) | 0.11 fps (±0.03) | 0.07 fps (±0.01) | 1.43 fps (±0.12) | 2.26 fps (±0.25) | 12.7 × (10.4–19.2) **Infinite** | 19.9 × (11.1–21.9) **Infinite** | 32.4 × (26.1–39.4) **Infinite** | 1.58 × (1.26–1.84) **Infinite** |
| Gap between frames, p95 (lower is better) | 7516 ms (±819) | 8797 ms (±805) | 14356 ms (±1647) | 1131 ms (±112) | 559 ms (±81.9) | 0.07 × (0.06–0.10) **Infinite** | 0.06 × (0.06–0.09) **Infinite** | 0.04 × (0.03–0.05) **Infinite** | 0.49 × (0.41–0.64) **Infinite** |
| Longest gap between frames (lower is better) | 7727 ms (±781) | 8797 ms (±700) | 14356 ms (±1647) | 1357 ms (±118) | 575 ms (±106) | 0.07 × (0.07–0.10) **Infinite** | 0.07 × (0.06–0.09) **Infinite** | 0.04 × (0.03–0.06) **Infinite** | 0.42 × (0.37–0.58) **Infinite** |
| Long tasks: total blocking time (lower is better) | 11062 ms (±1598) | 9309 ms (±1459) | 14256 ms (±1647) | 4351 ms (±94.8) | 4059 ms (±188) | 0.37 × (0.32–0.48) **Infinite** | 0.44 × (0.34–0.47) **Infinite** | 0.28 × (0.23–0.31) **Infinite** | 0.93 × (0.88–0.99) **Infinite** |
| Main thread: layout (lower is better) | 3.36 ms (±0.67) | 5.90 ms (±1.89) | 7.38 ms (±0.18) | 16.8 ms (±1.19) | 16.3 ms (±1.41) | 4.85 × (4.20–7.79) **TanStack** | 2.76 × (1.67–3.02) **AG Grid** | 2.20 × (2.00–2.48) **PrimeVue** | 0.97 × (0.87–1.16) ≈ |
| Main thread: style recalc (lower is better) | 2.12 ms (±0.35) | 0.03 ms (±0.02) | 4.92 ms (±0.25) | 13.6 ms (±1.08) | 34.9 ms (±3.41) | 16.5 × (12.9–20.0) **TanStack** | 1205 × (573–1391) **AG Grid** | 7.10 × (6.50–8.56) **PrimeVue** | 2.58 × (2.27–3.19) **Element Plus** |
| Main thread: all tasks (lower is better) | 11214 ms (±1616) | 9410 ms (±1729) | 14384 ms (±1685) | 4849 ms (±88.8) | 4717 ms (±155) | 0.42 × (0.36–0.55) **Infinite** | 0.50 × (0.37–0.54) **Infinite** | 0.33 × (0.27–0.34) **Infinite** | 0.97 × (0.91–1.00) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2401 ms (±588) | 301 ms (±49.3) | 799 ms (±149) | 64.4 ms (±49.7) | 411 ms (±67.7) | 0.17 × (0.12–0.39) **Infinite** | 1.37 × (0.94–1.59) ≈ | 0.51 × (0.36–0.61) **Infinite** | 6.38 × (2.44–9.36) **Element Plus** |
| Update delay, p95 (lower is better) | 1324 ms (±42.2) | 254 ms (±8.91) | 510 ms (±14.4) | 31.1 ms (±0.63) | 258 ms (±33.4) | 0.19 × (0.18–0.25) **Infinite** | 1.02 × (0.96–1.29) ≈ | 0.51 × (0.48–0.64) **Infinite** | 8.28 × (7.80–10.5) **Element Plus** |
| Frames committed per second (higher is better) | 0.63 fps (±0.02) | 3.74 fps (±0.14) | 1.67 fps (±0.05) | 31.6 fps (±0.51) | 3.84 fps (±0.29) | 6.13 × (5.45–6.74) **Infinite** | 1.03 × (0.91–1.13) ≈ | 2.29 × (2.04–2.52) **Infinite** | 0.12 × (0.11–0.13) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2274 ms (±77.6) | 420 ms (±28.8) | 964 ms (±24.2) | 38.3 ms (±3.45) | 343 ms (±45.9) | 0.15 × (0.14–0.19) **Infinite** | 0.82 × (0.75–1.05) ≈ | 0.36 × (0.34–0.46) **Infinite** | 8.95 × (7.76–11.5) **Element Plus** |
| Longest gap between frames (lower is better) | 2404 ms (±65.8) | 454 ms (±23.0) | 1195 ms (±35.4) | 72.7 ms (±13.7) | 381 ms (±40.1) | 0.16 × (0.14–0.19) **Infinite** | 0.84 × (0.72–0.98) **Infinite** | 0.32 × (0.28–0.37) **Infinite** | 5.24 × (3.68–6.15) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 6130 ms (±566) | 3428 ms (±69.8) | 4328 ms (±149) | 21.3 ms (±23.1) | 3438 ms (±109) | 0.56 × (0.53–0.71) **Infinite** | 1.00 × (0.95–1.03) ≈ | 0.79 × (0.75–0.82) **Infinite** | 161 × (52.3–751) **Element Plus** |
| Main thread: layout (lower is better) | 3.30 ms (±0.32) | 13.6 ms (±0.57) | 19.6 ms (±0.52) | 131 ms (±8.02) | 11.4 ms (±0.67) | 3.45 × (3.33–4.35) **TanStack** | 0.83 × (0.81–0.93) **Infinite** | 0.58 × (0.55–0.64) **Infinite** | 0.09 × (0.08–0.10) **Infinite** |
| Main thread: style recalc (lower is better) | 1.12 ms (±0.05) | 6.40 ms (±0.32) | 10.5 ms (±0.43) | 27.9 ms (±0.46) | 55.3 ms (±3.40) | 49.4 × (43.9–53.9) **TanStack** | 8.64 × (7.67–9.65) **AG Grid** | 5.25 × (4.67–5.75) **PrimeVue** | 1.98 × (1.76–2.08) **Element Plus** |
| Main thread: all tasks (lower is better) | 6382 ms (±590) | 4282 ms (±49.4) | 4780 ms (±150) | 4166 ms (±30.2) | 4392 ms (±67.7) | 0.69 × (0.67–0.87) **Infinite** | 1.03 × (1.00–1.04) ≈ | 0.92 × (0.87–0.94) **Infinite** | 1.05 × (1.02–1.07) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2706 ms (±85.8) | 1821 ms (±71.9) | 0.67 × (0.63–0.73) **Infinite** |
| Update delay, p95 (lower is better) | 1597 ms (±23.3) | 897 ms (±6.93) | 0.56 × (0.55–0.57) **Infinite** |
| Frames committed per second (higher is better) | 0.45 fps (±0.01) | 1.03 fps (±0.01) | 2.31 × (2.25–2.36) **Infinite** |
| Gap between frames, p95 (lower is better) | 3188 ms (±38.2) | 1092 ms (±51.7) | 0.34 × (0.33–0.37) **Infinite** |
| Longest gap between frames (lower is better) | 3356 ms (±40.1) | 1108 ms (±61.8) | 0.33 × (0.31–0.36) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6485 ms (±85.7) | 5474 ms (±75.1) | 0.84 × (0.82–0.87) **Infinite** |
| Main thread: layout (lower is better) | 1.25 ms (±0.02) | 1.54 ms (±0.04) | 1.24 × (1.18–1.27) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.1 ms (±0.33) | +12.1 (+11.6 to +12.3) **TanStack** |
| Main thread: all tasks (lower is better) | 6687 ms (±85.8) | 5803 ms (±70.3) | 0.87 × (0.85–0.89) **Infinite** |

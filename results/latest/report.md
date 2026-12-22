# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-22T14:28:09.338Z
- TanStack Table 9.3.6 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.10 · Infinite Table 12.2.0
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1020-azure x64 · AMD EPYC 7763 64-Core Processor × 4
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
| Time to first rows painted (lower is better) | 644 ms (±5.84) | 3036 ms (±33.6) | 1255 ms (±48.0) | 69.5 ms (±1.89) | 561 ms (±33.0) | 0.87 × (0.81–0.95) **Infinite** | 0.18 × (0.17–0.20) **Infinite** | 0.45 × (0.42–0.49) **Infinite** | 8.08 × (7.57–8.79) **Element Plus** |
| Time until settled (lower is better) | 644 ms (±5.84) | 3140 ms (±30.1) | 1255 ms (±48.0) | 69.5 ms (±1.89) | 579 ms (±32.8) | 0.90 × (0.85–0.98) **Infinite** | 0.18 × (0.17–0.20) **Infinite** | 0.46 × (0.43–0.50) **Infinite** | 8.33 × (7.85–9.07) **Element Plus** |
| Main thread: layout (lower is better) | 12.7 ms (±3.65) | 7.81 ms (±0.16) | 13.5 ms (±5.14) | 5.92 ms (±0.13) | 4.65 ms (±0.10) | 0.37 × (0.32–0.88) **Infinite** | 0.60 × (0.57–0.62) **Infinite** | 0.34 × (0.20–0.38) **Infinite** | 0.79 × (0.74–0.80) **Infinite** |
| Main thread: style recalc (lower is better) | 3.17 ms (±0.33) | 16.4 ms (±0.27) | 9.42 ms (±3.45) | 3.57 ms (±0.03) | 10.2 ms (±1.33) | 3.23 × (2.70–4.08) **TanStack** | 0.62 × (0.57–0.79) **Infinite** | 1.08 × (0.66–1.37) ≈ | 2.86 × (2.64–3.62) **Element Plus** |
| Main thread: all tasks (lower is better) | 646 ms (±6.39) | 3084 ms (±24.2) | 1319 ms (±44.1) | 73.6 ms (±1.39) | 627 ms (±33.5) | 0.97 × (0.92–1.05) ≈ | 0.20 × (0.19–0.22) **Infinite** | 0.48 × (0.44–0.52) **Infinite** | 8.52 × (8.05–9.23) **Element Plus** |
| Memory retained by grid: total (lower is better) | 169 MB (±0.00) | 659 MB (±0.01) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.54 × (0.54–0.54) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 154 MB (±0.00) | 659 MB (±0.01) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.59 × (0.59–0.59) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.20) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.13 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.03 × (0.03–0.06) **Infinite** | 1.99 × (1.99–2.00) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3697 ms (±101) | 4389 ms (±213) | 14847 ms (±292) | 1281 ms (±32.4) | 2244 ms (±114) | 0.61 × (0.56–0.65) **Infinite** | 0.51 × (0.46–0.56) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.75 × (1.62–1.85) **Element Plus** |
| Ascending: click to settled (lower is better) | 3697 ms (±101) | 4389 ms (±213) | 14847 ms (±292) | 1281 ms (±32.4) | 2249 ms (±114) | 0.61 × (0.56–0.65) **Infinite** | 0.51 × (0.46–0.56) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.75 × (1.62–1.85) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3621 ms (±155) | 4427 ms (±143) | 15147 ms (±231) | 1356 ms (±41.1) | 874 ms (±62.2) | 0.24 × (0.22–0.27) **Infinite** | 0.20 × (0.18–0.22) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.64 × (0.59–0.72) **Infinite** |
| Descending: click to settled (lower is better) | 3621 ms (±155) | 4427 ms (±143) | 15147 ms (±231) | 1356 ms (±41.1) | 874 ms (±62.2) | 0.24 × (0.22–0.27) **Infinite** | 0.20 × (0.18–0.22) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.64 × (0.59–0.72) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 16.7 ms (±1.48) | 213 ms (±6.18) | 1339 ms (±39.0) | 44.6 ms (±1.98) | 490 ms (±79.2) | 29.4 × (24.7–38.1) **TanStack** | 2.30 × (2.09–2.98) **AG Grid** | 0.37 × (0.32–0.47) **Infinite** | 11.0 × (9.83–14.2) **Element Plus** |
| Unsort: click to settled (lower is better) | 16.7 ms (±1.48) | 213 ms (±6.18) | 1339 ms (±39.0) | 44.6 ms (±1.98) | 760 ms (±78.8) | 45.6 × (38.4–54.7) **TanStack** | 3.57 × (3.40–4.28) **AG Grid** | 0.57 × (0.53–0.68) **Infinite** | 17.1 × (16.0–20.5) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3699 ms (±101) | 4395 ms (±213) | 14958 ms (±384) | 1428 ms (±59.6) | 2295 ms (±113) | 0.62 × (0.58–0.66) **Infinite** | 0.52 × (0.48–0.57) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.61 × (1.48–1.73) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 3623 ms (±158) | 4430 ms (±143) | 15174 ms (±286) | 1477 ms (±49.8) | 883 ms (±66.2) | 0.24 × (0.22–0.27) **Infinite** | 0.20 × (0.18–0.22) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.60 × (0.54–0.66) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 18.4 ms (±1.06) | 215 ms (±6.20) | 1359 ms (±39.1) | 47.5 ms (±2.27) | 497 ms (±77.7) | 27.0 × (23.9–34.7) **TanStack** | 2.31 × (2.09–2.97) **AG Grid** | 0.37 × (0.32–0.47) **Infinite** | 10.5 × (9.34–13.5) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3246 ms (±114) | 4242 ms (±299) | 12605 ms (±518) | 845 ms (±39.2) | 794 ms (±106) | 0.24 × (0.23–0.31) **Infinite** | 0.19 × (0.16–0.24) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.94 × (0.87–1.19) ≈ |
| Ascending: click to settled (lower is better) | 3246 ms (±114) | 4242 ms (±299) | 12605 ms (±518) | 845 ms (±39.2) | 799 ms (±106) | 0.25 × (0.23–0.31) **Infinite** | 0.19 × (0.16–0.24) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.94 × (0.88–1.20) ≈ |
| Descending: click to sorted rows painted (lower is better) | 3015 ms (±86.6) | 4318 ms (±317) | 12734 ms (±331) | 842 ms (±9.38) | 749 ms (±83.1) | 0.25 × (0.24–0.31) **Infinite** | 0.17 × (0.15–0.21) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.89 × (0.86–1.09) ≈ |
| Descending: click to settled (lower is better) | 3015 ms (±86.6) | 4318 ms (±317) | 12734 ms (±331) | 842 ms (±9.38) | 749 ms (±83.1) | 0.25 × (0.24–0.31) **Infinite** | 0.17 × (0.15–0.21) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.89 × (0.86–1.09) ≈ |
| Unsort: click to unsorted rows painted (lower is better) | 16.2 ms (±0.63) | 206 ms (±5.11) | 1404 ms (±35.6) | 43.1 ms (±0.83) | 540 ms (±104) | 33.3 × (26.9–43.2) **TanStack** | 2.63 × (2.12–3.41) **AG Grid** | 0.38 × (0.31–0.50) **Infinite** | 12.5 × (10.1–16.3) **Element Plus** |
| Unsort: click to settled (lower is better) | 16.2 ms (±0.63) | 206 ms (±5.11) | 1404 ms (±35.6) | 43.1 ms (±0.83) | 828 ms (±101) | 51.0 × (43.7–60.2) **TanStack** | 4.02 × (3.49–4.75) **AG Grid** | 0.59 × (0.52–0.70) **Infinite** | 19.2 × (16.6–22.7) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3655 ms (±118) | 4248 ms (±299) | 12648 ms (±543) | 1030 ms (±78.3) | 850 ms (±104) | 0.23 × (0.22–0.29) **Infinite** | 0.20 × (0.17–0.25) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.82 × (0.74–1.03) ≈ |
| Descending: main thread, all tasks (lower is better) | 3014 ms (±86.4) | 4321 ms (±317) | 12761 ms (±331) | 972 ms (±51.4) | 750 ms (±85.8) | 0.25 × (0.24–0.31) **Infinite** | 0.17 × (0.15–0.22) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.77 × (0.70–0.96) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 18.6 ms (±0.67) | 209 ms (±5.13) | 1425 ms (±35.7) | 46.8 ms (±1.32) | 547 ms (±104) | 29.4 × (23.7–37.9) **TanStack** | 2.62 × (2.11–3.37) **AG Grid** | 0.38 × (0.31–0.49) **Infinite** | 11.7 × (9.43–15.1) **Element Plus** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 18.0 ms (±0.71) | 38.2 ms (±0.57) | 434 ms (±15.6) | 50.7 ms (±1.95) | 50.6 ms (±1.97) | 2.80 × (2.71–3.10) **TanStack** | 1.32 × (1.28–1.42) **AG Grid** | 0.12 × (0.11–0.12) **Infinite** | 1.00 × (0.93–1.07) ≈ |
| Jump to rows painted (worst jump) (lower is better) | 43.7 ms (±1.54) | 85.2 ms (±6.47) | 642 ms (±19.8) | 80.2 ms (±8.19) | 81.3 ms (±10.2) | 1.86 × (1.75–2.33) **TanStack** | 0.95 × (0.83–1.20) ≈ | 0.13 × (0.12–0.16) **Infinite** | 1.01 × (0.83–1.27) ≈ |
| Jump to settled (median of jumps) (lower is better) | 18.0 ms (±0.71) | 38.2 ms (±0.57) | 434 ms (±15.6) | 50.7 ms (±1.95) | 50.6 ms (±1.97) | 2.80 × (2.71–3.10) **TanStack** | 1.32 × (1.28–1.42) **AG Grid** | 0.12 × (0.11–0.12) **Infinite** | 1.00 × (0.93–1.07) ≈ |
| Main thread, all tasks (all jumps) (lower is better) | 424 ms (±7.24) | 460 ms (±5.38) | 4860 ms (±146) | 660 ms (±24.7) | 703 ms (±15.9) | 1.66 × (1.61–1.72) **TanStack** | 1.53 × (1.49–1.59) **AG Grid** | 0.14 × (0.14–0.15) **Infinite** | 1.07 × (1.00–1.11) ≈ |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.20) | 47.2 % (±0.44) | 8.89 % (±0.27) | 46.5 % (±0.42) | 50.4 % (±1.75) | 1.00 × (0.96–1.05) ≈ | 1.07 × (1.02–1.12) **Infinite** | 5.67 × (5.39–5.96) **Infinite** | 1.08 × (1.04–1.14) **Infinite** |
| Frames presented without main-thread update (lower is better) | 49.4 % (±0.20) | 46.3 % (±0.47) | 76.9 % (±2.37) | 45.9 % (±0.42) | 49.6 % (±1.75) | 1.00 × (0.95–1.05) ≈ | 1.07 × (1.01–1.12) **AG Grid** | 0.65 × (0.61–0.67) **Infinite** | 1.08 × (1.02–1.13) **Element Plus** |
| Frames dropped (lower is better) | 0.28 % (±0.39) | 6.45 % (±0.90) | 14.2 % (±2.64) | 7.65 % (±0.84) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.46) | 53.2 fps (±0.94) | 4.66 fps (±0.27) | 52.0 fps (±0.86) | 21.5 fps (±0.92) | 0.36 × (0.33–0.38) **TanStack** | 0.40 × (0.38–0.42) **AG Grid** | 4.62 × (4.29–5.08) **Infinite** | 0.41 × (0.38–0.43) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.04) | 16.8 ms (±7.38) | 507 ms (±24.9) | 33.4 ms (±0.05) | 94.9 ms (±9.91) | 5.66 × (4.52–5.96) **TanStack** | 5.65 × (2.85–5.95) **AG Grid** | 0.19 × (0.15–0.20) **Infinite** | 2.84 × (2.27–2.99) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±21.7) | 100 ms (±22.4) | 600 ms (±14.9) | 50.0 ms (±0.05) | 167 ms (±14.9) | 9.92 × (2.50–11.9) **TanStack** | 1.67 × (1.67–3.33) **AG Grid** | 0.28 × (0.26–0.33) **Infinite** | 3.33 × (3.33–4.00) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.49) | 4.24 % (±1.42) | 47.1 % (±3.31) | 13.6 % (±1.87) | 91.0 % (±0.40) | +91.0 (+89.8 to +91.4) **TanStack** | 21.5 × (12.9–25.0) **AG Grid** | 1.93 × (1.82–2.21) **PrimeVue** | 6.70 × (5.36–7.47) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 142 ms (±66.5) | 3017 ms (±73.5) | 0.00 ms (±0.00) | 69.9 ms (±24.9) | +69.9 (+25.5 to +88.9) **TanStack** | 0.49 × (0.18–49.2) ≈ | 0.02 × (0.01–0.03) **Infinite** | +69.9 (+25.5 to +88.9) **Element Plus** |
| Main thread: layout (lower is better) | 109 ms (±7.80) | 513 ms (±16.7) | 83.5 ms (±3.64) | 155 ms (±2.46) | 91.9 ms (±3.59) | 0.84 × (0.73–0.90) **Infinite** | 0.18 × (0.17–0.19) **Infinite** | 1.10 × (1.01–1.17) **PrimeVue** | 0.59 × (0.57–0.63) **Infinite** |
| Main thread: style recalc (lower is better) | 55.0 ms (±5.15) | 155 ms (±10.3) | 54.2 ms (±2.79) | 145 ms (±1.71) | 296 ms (±9.71) | 5.39 × (4.45–5.73) **TanStack** | 1.91 × (1.76–2.08) **AG Grid** | 5.47 × (5.15–5.95) **PrimeVue** | 2.05 × (2.02–2.18) **Element Plus** |
| Main thread: all tasks (lower is better) | 1247 ms (±36.6) | 2021 ms (±30.8) | 3528 ms (±126) | 3036 ms (±17.9) | 2283 ms (±24.8) | 1.83 × (1.72–1.86) **TanStack** | 1.13 × (1.11–1.17) **AG Grid** | 0.65 × (0.62–0.69) **Infinite** | 0.75 × (0.74–0.76) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 74.7 % (±0.64) | 76.4 % (±4.99) | 96.7 % (±0.02) | 63.5 % (±2.77) | 88.8 % (±5.42) | 1.19 × (1.11–1.30) **Infinite** | 1.16 × (1.07–1.27) **Infinite** | 0.92 × (0.86–1.00) ≈ | 1.40 × (1.30–1.52) **Infinite** |
| Frames presented without main-thread update (lower is better) | 24.0 % (±0.65) | 22.9 % (±4.73) | 3.25 % (±0.36) | 32.6 % (±2.74) | 11.2 % (±5.64) | 0.47 × (0.10–0.72) **Infinite** | 0.49 × (0.10–0.75) **Infinite** | 3.46 × (0.72–5.34) ≈ | 0.34 × (0.07–0.53) **Infinite** |
| Frames dropped (lower is better) | 1.30 % (±0.01) | 0.74 % (±0.30) | 0.00 % (±0.37) | 4.15 % (±0.19) | 0.00 % (±0.26) | 0.00 × (0.00–0.45) **Infinite** | 0.00 × (0.00–0.79) **Infinite** | 0.00 (-0.82 to +0.59) ≈ | 0.00 × (0.00–0.14) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 57.7 fps (±0.26) | 59.0 fps (±0.40) | 0.98 × (0.98–0.99) **TanStack** | 0.98 × (0.98–0.99) **AG Grid** | 0.98 × (0.98–0.99) **PrimeVue** | 1.02 × (1.01–1.03) **Infinite** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 16.7 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.05) | 1.00 × (0.99–1.01) ≈ | 1.01 × (0.99–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.00 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 33.4 ms (±0.00) | 33.4 ms (±0.05) | 1.99 × (1.98–1.99) **TanStack** | 1.99 × (1.98–1.99) **AG Grid** | 1.99 × (1.98–1.99) **PrimeVue** | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 4.00 % (±0.46) | 1.68 % (±0.70) | +1.68 (+0.82 to +2.50) **TanStack** | +1.68 (+0.82 to +2.50) **AG Grid** | +1.68 (+0.82 to +2.50) **PrimeVue** | 0.42 × (0.20–0.78) **Infinite** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 59.9 ms (±2.26) | 88.2 ms (±4.49) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 26.3 ms (±1.07) | 0.44 × (0.41–0.48) **Infinite** | 0.30 × (0.28–0.32) **Infinite** | +26.3 (+25.9 to +28.5) **PrimeVue** | +26.3 (+25.9 to +28.5) **Element Plus** |
| Main thread: style recalc (lower is better) | 16.6 ms (±0.42) | 45.9 ms (±0.82) | 0.00 ms (±0.00) | 9.95 ms (±0.18) | 36.5 ms (±0.59) | 2.20 × (2.10–2.24) **TanStack** | 0.80 × (0.78–0.83) **Infinite** | +36.5 (+35.8 to +37.2) **PrimeVue** | 3.67 × (3.53–3.76) **Element Plus** |
| Main thread: all tasks (lower is better) | 683 ms (±11.1) | 609 ms (±6.79) | 45.1 ms (±2.85) | 1544 ms (±21.0) | 642 ms (±8.22) | 0.94 × (0.91–0.95) **Infinite** | 1.05 × (1.03–1.08) **AG Grid** | 14.2 × (13.7–16.0) **PrimeVue** | 0.42 × (0.41–0.43) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.70 % (±0.86) | 4.91 % (±1.43) | 0.00 % (±0.00) | 2.17 % (±1.03) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 13.5 % (±4.28) | 10.9 % (±3.52) | 0.00 % (±0.00) | 10.9 % (±5.17) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: correct samples (higher is better) | 80.0 % (±0.00) | 0.00 % (±5.65) | 100 % (±0.00) | 80.0 % (±0.00) | 100 % (±0.00) | 1.25 × (1.25–1.25) **Infinite** | +100 (+87.4 to +100) **Infinite** | 1.00 × (1.00–1.00) ≈ | 1.25 × (1.25–1.25) **Infinite** |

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
| Captured frames with blank rows (lower is better) | 18.3 % (±1.08) | 66.7 % (±8.49) | 94.5 % (±0.09) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 9.95 % (±0.60) | 24.5 % (±2.97) | 90.1 % (±0.11) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 60.0 (±2.17) | 36.0 (±1.87) | 73.0 (±1.14) | 33.0 (±1.34) | 60.0 (±2.61) | 1.00 × (0.95–1.09) ≈ | 1.67 × (1.54–1.82) **Infinite** | 0.82 × (0.78–0.86) **PrimeVue** | 1.82 × (1.73–1.97) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 404 ms (±12.2) | 95.2 ms (±3.68) | 946 ms (±16.0) | 31.5 ms (±1.18) | 387 ms (±16.8) | 0.96 × (0.89–1.01) ≈ | 4.07 × (3.78–4.38) **AG Grid** | 0.41 × (0.38–0.43) **Infinite** | 12.3 × (11.4–13.1) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 583 ms (±39.2) | 116 ms (±4.06) | 1151 ms (±18.8) | 50.3 ms (±6.22) | 541 ms (±27.8) | 0.93 × (0.79–0.98) **Infinite** | 4.68 × (4.26–4.95) **AG Grid** | 0.47 × (0.43–0.50) **Infinite** | 10.8 × (8.79–12.0) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 404 ms (±12.2) | 95.2 ms (±3.68) | 946 ms (±16.0) | 31.5 ms (±1.18) | 387 ms (±16.8) | 0.96 × (0.89–1.01) ≈ | 4.07 × (3.78–4.38) **AG Grid** | 0.41 × (0.38–0.43) **Infinite** | 12.3 × (11.4–13.1) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 5.24 ms (±0.55) | 3.64 ms (±0.37) | 12.7 ms (±1.56) | 10.6 ms (±2.16) | 2.37 ms (±0.12) | 0.45 × (0.43–0.57) **Infinite** | 0.65 × (0.56–0.76) **Infinite** | 0.19 × (0.18–0.25) **Infinite** | 0.22 × (0.16–0.27) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.67 ms (±0.12) | 0.00 ms (±0.00) | 1.32 ms (±0.06) | 24.0 ms (±0.91) | +24.0 (+22.9 to +25.4) **TanStack** | 14.4 × (12.8–15.4) **AG Grid** | +24.0 (+22.9 to +25.4) **PrimeVue** | 18.2 × (17.3–20.1) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2205 ms (±41.1) | 491 ms (±15.4) | 4909 ms (±49.7) | 270 ms (±5.26) | 2107 ms (±59.5) | 0.96 × (0.93–1.01) ≈ | 4.29 × (4.12–4.59) **AG Grid** | 0.43 × (0.42–0.45) **Infinite** | 7.82 × (7.68–8.21) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3495 ms (±104) | 5129 ms (±223) | 11927 ms (±155) | 789 ms (±40.3) | 678 ms (±42.2) | 0.19 × (0.17–0.20) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.86 × (0.74–0.90) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3802 ms (±91.6) | 5231 ms (±186) | 12271 ms (±201) | 842 ms (±33.8) | 891 ms (±102) | 0.23 × (0.20–0.27) **Infinite** | 0.17 × (0.14–0.19) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 1.06 × (0.89–1.20) ≈ |
| Update to settled (median of updates) (lower is better) | 3495 ms (±104) | 5129 ms (±223) | 11927 ms (±155) | 789 ms (±40.3) | 678 ms (±42.2) | 0.19 × (0.17–0.20) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.86 × (0.74–0.90) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 8.37 ms (±0.71) | 21.2 ms (±7.24) | 17.5 ms (±1.38) | 14.2 ms (±0.28) | 10.9 ms (±0.26) | 1.31 × (1.10–1.34) **TanStack** | 0.52 × (0.30–0.59) **Infinite** | 0.62 × (0.53–0.64) **Infinite** | 0.77 × (0.74–0.81) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 7.22 ms (±1.22) | 0.14 ms (±0.01) | 22.3 ms (±1.97) | 13.0 ms (±1.26) | 27.4 ms (±0.80) | 3.79 × (2.85–4.32) **TanStack** | 193 × (168–203) **AG Grid** | 1.23 × (1.06–1.31) **PrimeVue** | 2.11 × (2.01–2.58) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 17874 ms (±436) | 26100 ms (±1074) | 59607 ms (±746) | 4408 ms (±202) | 3665 ms (±282) | 0.21 × (0.18–0.22) **Infinite** | 0.14 × (0.12–0.15) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.83 × (0.73–0.90) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 548 ms (±12.2) | 318 ms (±22.8) | 818 ms (±11.1) | 52.1 ms (±1.16) | 323 ms (±5.53) | 0.59 × (0.57–0.61) **Infinite** | 1.02 × (0.92–1.09) ≈ | 0.39 × (0.38–0.40) **Infinite** | 6.21 × (5.94–6.32) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 773 ms (±8.89) | 344 ms (±24.3) | 998 ms (±7.12) | 67.2 ms (±3.23) | 441 ms (±11.6) | 0.57 × (0.55–0.59) **Infinite** | 1.28 × (1.18–1.42) **AG Grid** | 0.44 × (0.43–0.45) **Infinite** | 6.56 × (6.17–7.02) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 548 ms (±12.2) | 318 ms (±22.8) | 818 ms (±11.1) | 52.1 ms (±1.16) | 323 ms (±5.53) | 0.59 × (0.57–0.61) **Infinite** | 1.02 × (0.92–1.09) ≈ | 0.39 × (0.38–0.40) **Infinite** | 6.21 × (5.94–6.32) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 5.01 ms (±0.21) | 5.02 ms (±0.34) | 12.8 ms (±0.88) | 7.80 ms (±0.88) | 5.07 ms (±0.07) | 1.01 × (0.97–1.08) ≈ | 1.01 × (0.89–1.02) ≈ | 0.40 × (0.36–0.42) **Infinite** | 0.65 × (0.58–0.81) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.42 ms (±0.05) | 3.81 ms (±0.47) | 8.44 ms (±0.20) | 1.75 ms (±0.16) | 26.3 ms (±0.88) | 18.6 × (17.2–19.5) **TanStack** | 6.90 × (5.51–7.22) **AG Grid** | 3.12 × (2.84–3.16) **PrimeVue** | 15.0 × (12.8–16.3) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2934 ms (±55.5) | 1967 ms (±102) | 4272 ms (±34.2) | 391 ms (±4.14) | 1692 ms (±32.3) | 0.58 × (0.56–0.60) **Infinite** | 0.86 × (0.81–0.91) **Infinite** | 0.40 × (0.39–0.41) **Infinite** | 4.33 × (4.31–4.53) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1149 ms (±5.80) | 1090 ms (±42.2) | 0.95 × (0.89–0.99) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1423 ms (±79.8) | 1387 ms (±32.4) | 0.97 × (0.87–1.01) ≈ |
| Update to settled (median of updates) (lower is better) | 1149 ms (±5.80) | 1090 ms (±42.2) | 0.95 × (0.89–0.99) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.46 ms (±0.18) | 1.25 ms (±0.04) | 0.51 × (0.45–0.55) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 15.1 ms (±0.54) | +15.1 (+14.0 to +15.4) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 5986 ms (±82.2) | 5834 ms (±168) | 0.97 × (0.93–1.00) ≈ |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 587 ms (±38.0) | 136 ms (±27.2) | 1118 ms (±387) | 31.5 ms (±4.77) | 513 ms (±47.9) | 0.87 × (0.79–1.01) ≈ | 3.77 × (2.94–5.07) **AG Grid** | 0.46 × (0.27–0.57) **Infinite** | 16.3 × (13.9–20.8) **Element Plus** |
| Update delay, p95 (lower is better) | 539 ms (±14.7) | 153 ms (±56.3) | 953 ms (±31.7) | 29.8 ms (±3.12) | 438 ms (±15.9) | 0.81 × (0.75–0.83) **Infinite** | 2.86 × (1.86–3.86) **AG Grid** | 0.46 × (0.41–0.47) **Infinite** | 14.7 × (13.0–17.5) **Element Plus** |
| Frames committed per second (higher is better) | 1.97 fps (±0.02) | 10.4 fps (±0.20) | 0.81 fps (±0.03) | 53.0 fps (±0.35) | 2.48 fps (±0.11) | 1.26 × (1.24–1.36) **Infinite** | 0.24 × (0.23–0.26) **AG Grid** | 3.04 × (2.90–3.34) **Infinite** | 0.05 × (0.05–0.05) **Element Plus** |
| Gap between frames, p95 (lower is better) | 885 ms (±13.3) | 162 ms (±46.4) | 1947 ms (±76.3) | 36.2 ms (±0.92) | 548 ms (±15.4) | 0.62 × (0.59–0.64) **Infinite** | 3.40 × (2.72–5.43) **AG Grid** | 0.28 × (0.26–0.29) **Infinite** | 15.2 × (14.2–15.7) **Element Plus** |
| Longest gap between frames (lower is better) | 1011 ms (±9.70) | 266 ms (±116) | 2125 ms (±66.1) | 189 ms (±34.7) | 568 ms (±17.0) | 0.56 × (0.53–0.57) **Infinite** | 2.14 × (1.24–2.76) **AG Grid** | 0.27 × (0.25–0.27) **Infinite** | 3.01 × (2.71–4.72) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4066 ms (±37.8) | 1932 ms (±40.3) | 4848 ms (±366) | 132 ms (±16.0) | 3829 ms (±36.5) | 0.94 × (0.93–0.96) **Infinite** | 1.98 × (1.92–2.03) **AG Grid** | 0.79 × (0.69–0.83) **Infinite** | 29.0 × (24.6–34.4) **Element Plus** |
| Main thread: layout (lower is better) | 7.50 ms (±0.18) | 26.1 ms (±2.13) | 7.79 ms (±1.35) | 209 ms (±12.6) | 5.38 ms (±0.19) | 0.72 × (0.69–0.78) **Infinite** | 0.21 × (0.18–0.22) **Infinite** | 0.69 × (0.50–0.73) **Infinite** | 0.03 × (0.02–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.7 ms (±4.21) | 0.00 ms (±0.00) | 32.5 ms (±1.98) | 53.1 ms (±1.69) | +53.1 (+51.4 to +55.0) **TanStack** | 4.18 × (2.44–4.59) **AG Grid** | +53.1 (+51.4 to +55.0) **PrimeVue** | 1.63 × (1.48–1.74) **Element Plus** |
| Main thread: all tasks (lower is better) | 4568 ms (±37.9) | 4116 ms (±25.6) | 5100 ms (±395) | 3574 ms (±56.6) | 4495 ms (±48.3) | 0.98 × (0.97–1.00) ≈ | 1.09 × (1.08–1.11) **AG Grid** | 0.88 × (0.77–0.92) **Infinite** | 1.26 × (1.23–1.28) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 6527 ms (±645) | 5910 ms (±481) | 20309 ms (±1380) | 1011 ms (±233) | 1080 ms (±234) | 0.17 × (0.13–0.22) **Infinite** | 0.18 × (0.14–0.24) **Infinite** | 0.05 × (0.04–0.07) **Infinite** | 1.07 × (0.70–1.45) ≈ |
| Update delay, p95 (lower is better) | 3504 ms (±200) | 4580 ms (±287) | 11911 ms (±652) | 794 ms (±47.9) | 647 ms (±74.3) | 0.18 × (0.17–0.23) **Infinite** | 0.14 × (0.12–0.18) **Infinite** | 0.05 × (0.05–0.07) **Infinite** | 0.81 × (0.73–1.02) ≈ |
| Frames committed per second (higher is better) | 0.19 fps (±0.01) | 0.10 fps (±0.00) | 0.04 fps (±0.00) | 1.00 fps (±0.04) | 1.42 fps (±0.11) | 7.47 × (6.45–8.47) **Infinite** | 14.1 × (12.1–15.9) **Infinite** | 34.5 × (29.8–38.3) **Infinite** | 1.42 × (1.23–1.59) **Infinite** |
| Gap between frames, p95 (lower is better) | 6948 ms (±393) | 9890 ms (±481) | 24289 ms (±1380) | 1595 ms (±78.3) | 840 ms (±41.2) | 0.12 × (0.11–0.13) **Infinite** | 0.08 × (0.08–0.09) **Infinite** | 0.03 × (0.03–0.04) **Infinite** | 0.53 × (0.48–0.58) **Infinite** |
| Longest gap between frames (lower is better) | 7136 ms (±401) | 9890 ms (±481) | 24289 ms (±1380) | 1792 ms (±89.1) | 866 ms (±37.5) | 0.12 × (0.11–0.13) **Infinite** | 0.09 × (0.08–0.09) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.48 × (0.44–0.52) **Infinite** |
| Long tasks: total blocking time (lower is better) | 10356 ms (±645) | 9790 ms (±481) | 24189 ms (±1380) | 4691 ms (±233) | 4611 ms (±189) | 0.45 × (0.40–0.48) **Infinite** | 0.47 × (0.43–0.50) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 0.98 × (0.89–1.05) ≈ |
| Main thread: layout (lower is better) | 4.85 ms (±0.46) | 10.4 ms (±0.59) | 9.80 ms (±0.37) | 17.6 ms (±0.44) | 15.7 ms (±1.17) | 3.23 × (2.72–3.56) **TanStack** | 1.50 × (1.34–1.70) **AG Grid** | 1.60 × (1.43–1.79) **PrimeVue** | 0.89 × (0.80–0.96) **Infinite** |
| Main thread: style recalc (lower is better) | 3.34 ms (±0.42) | 0.03 ms (±0.00) | 7.59 ms (±3.86) | 13.1 ms (±0.33) | 38.6 ms (±3.79) | 11.6 × (9.60–14.3) **TanStack** | 1331 × (1105–1550) **AG Grid** | 5.08 × (2.45–6.34) **PrimeVue** | 2.95 × (2.45–3.20) **Element Plus** |
| Main thread: all tasks (lower is better) | 10508 ms (±644) | 9892 ms (±481) | 24316 ms (±1382) | 5138 ms (±334) | 5064 ms (±235) | 0.48 × (0.43–0.52) **Infinite** | 0.51 × (0.46–0.55) **Infinite** | 0.21 × (0.19–0.22) **Infinite** | 0.99 × (0.88–1.08) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1032 ms (±27.1) | 443 ms (±96.4) | 1395 ms (±123) | 73.5 ms (±18.1) | 459 ms (±87.2) | 0.44 × (0.40–0.58) **Infinite** | 1.04 × (0.83–1.78) ≈ | 0.33 × (0.28–0.44) **Infinite** | 6.24 × (4.95–11.3) **Element Plus** |
| Update delay, p95 (lower is better) | 571 ms (±6.59) | 476 ms (±18.7) | 863 ms (±18.8) | 45.3 ms (±0.97) | 404 ms (±15.5) | 0.71 × (0.67–0.74) **Infinite** | 0.85 × (0.78–0.89) **Infinite** | 0.47 × (0.44–0.49) **Infinite** | 8.91 × (8.45–9.44) **Element Plus** |
| Frames committed per second (higher is better) | 1.40 fps (±0.01) | 2.55 fps (±0.16) | 0.93 fps (±0.02) | 22.3 fps (±0.17) | 2.62 fps (±0.09) | 1.87 × (1.78–1.94) **Infinite** | 1.03 × (0.92–1.08) ≈ | 2.81 × (2.65–2.94) **Infinite** | 0.12 × (0.11–0.12) **Element Plus** |
| Gap between frames, p95 (lower is better) | 1201 ms (±8.28) | 678 ms (±22.7) | 1717 ms (±30.7) | 50.4 ms (±3.11) | 510 ms (±16.1) | 0.42 × (0.41–0.44) **Infinite** | 0.75 × (0.72–0.79) **Infinite** | 0.30 × (0.28–0.31) **Infinite** | 10.1 × (8.96–10.6) **Element Plus** |
| Longest gap between frames (lower is better) | 1326 ms (±9.67) | 689 ms (±16.2) | 1929 ms (±33.3) | 117 ms (±7.13) | 537 ms (±22.7) | 0.40 × (0.38–0.42) **Infinite** | 0.78 × (0.71–0.80) **Infinite** | 0.28 × (0.26–0.29) **Infinite** | 4.57 × (4.06–4.93) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4612 ms (±27.1) | 3771 ms (±110) | 5074 ms (±124) | 122 ms (±8.32) | 3744 ms (±65.5) | 0.81 × (0.80–0.84) **Infinite** | 0.99 × (0.95–1.04) ≈ | 0.74 × (0.71–0.77) **Infinite** | 30.6 × (29.0–34.5) **Element Plus** |
| Main thread: layout (lower is better) | 6.24 ms (±0.10) | 10.7 ms (±6.38) | 15.3 ms (±1.12) | 118 ms (±1.63) | 10.3 ms (±0.47) | 1.66 × (1.56–1.75) **TanStack** | 0.96 × (0.41–1.02) ≈ | 0.67 × (0.59–0.71) **Infinite** | 0.09 × (0.08–0.09) **Infinite** |
| Main thread: style recalc (lower is better) | 1.62 ms (±0.06) | 5.06 ms (±0.30) | 9.78 ms (±0.35) | 20.9 ms (±0.66) | 58.9 ms (±1.59) | 36.4 × (34.5–38.8) **TanStack** | 11.6 × (10.8–12.8) **AG Grid** | 6.02 × (5.56–6.21) **PrimeVue** | 2.82 × (2.64–2.91) **Element Plus** |
| Main thread: all tasks (lower is better) | 5014 ms (±27.2) | 4424 ms (±96.8) | 5466 ms (±125) | 4052 ms (±18.1) | 4440 ms (±87.6) | 0.89 × (0.88–0.91) **Infinite** | 1.00 × (0.98–1.06) ≈ | 0.81 × (0.80–0.86) **Infinite** | 1.10 × (1.08–1.13) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2101 ms (±413) | 2576 ms (±616) | 1.23 × (0.58–2.14) ≈ |
| Update delay, p95 (lower is better) | 1224 ms (±83.5) | 1232 ms (±33.6) | 1.01 × (0.88–1.06) ≈ |
| Frames committed per second (higher is better) | 0.65 fps (±0.04) | 0.76 fps (±0.02) | 1.17 × (1.14–1.32) **Infinite** |
| Gap between frames, p95 (lower is better) | 2410 ms (±114) | 1469 ms (±82.6) | 0.61 × (0.56–0.66) **Infinite** |
| Longest gap between frames (lower is better) | 2622 ms (±90.5) | 1495 ms (±85.0) | 0.57 × (0.53–0.62) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5830 ms (±391) | 6267 ms (±592) | 1.07 × (0.85–1.26) ≈ |
| Main thread: layout (lower is better) | 1.90 ms (±0.27) | 1.32 ms (±0.16) | 0.69 × (0.56–0.99) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 14.5 ms (±5.76) | +14.5 (+12.0 to +26.5) **TanStack** |
| Main thread: all tasks (lower is better) | 6082 ms (±413) | 6558 ms (±628) | 1.08 × (0.86–1.26) ≈ |

# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-03T07:59:05.195Z
- TanStack Table 9.3.1 · AG Grid 36.3.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.9 · Infinite Table 11.1.0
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
| Time to first rows painted (lower is better) | 612 ms (±8.57) | 2343 ms (±27.4) | 847 ms (±6.57) | 47.6 ms (±2.69) | 490 ms (±12.4) | 0.80 × (0.79–0.84) **Infinite** | 0.21 × (0.21–0.22) **Infinite** | 0.58 × (0.57–0.60) **Infinite** | 10.3 × (9.17–10.7) **Element Plus** |
| Time until settled (lower is better) | 612 ms (±8.57) | 2446 ms (±27.6) | 847 ms (±6.57) | 47.6 ms (±2.69) | 504 ms (±12.5) | 0.82 × (0.81–0.86) **Infinite** | 0.21 × (0.20–0.22) **Infinite** | 0.60 × (0.59–0.62) **Infinite** | 10.6 × (9.44–11.1) **Element Plus** |
| Main thread: layout (lower is better) | 3.63 ms (±0.12) | 7.69 ms (±0.48) | 13.4 ms (±0.29) | 4.76 ms (±0.35) | 4.56 ms (±0.43) | 1.25 × (1.22–1.49) **TanStack** | 0.59 × (0.58–0.75) **Infinite** | 0.34 × (0.33–0.40) **Infinite** | 0.96 × (0.87–1.20) ≈ |
| Main thread: style recalc (lower is better) | 1.31 ms (±0.27) | 10.3 ms (±0.64) | 11.0 ms (±0.62) | 2.45 ms (±0.03) | 8.44 ms (±0.62) | 6.42 × (4.66–7.29) **TanStack** | 0.82 × (0.72–0.93) **Infinite** | 0.77 × (0.69–0.87) **Infinite** | 3.44 × (3.27–3.91) **Element Plus** |
| Main thread: all tasks (lower is better) | 614 ms (±8.53) | 2354 ms (±26.5) | 938 ms (±6.39) | 51.2 ms (±2.36) | 531 ms (±11.7) | 0.87 × (0.85–0.91) **Infinite** | 0.23 × (0.22–0.24) **Infinite** | 0.57 × (0.56–0.59) **Infinite** | 10.4 × (9.57–10.8) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 670 MB (±0.05) | 21.6 MB (±0.00) | 2.77 MB (±0.05) | 90.8 MB (±0.00) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.20) **PrimeVue** | 32.8 × (32.8–34.3) **Element Plus** |
| DOM elements in grid (lower is better) | 352 (±0.00) | 637 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.95 × (0.95–0.95) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3733 ms (±213) | 3860 ms (±264) | 9539 ms (±578) | 904 ms (±52.3) | 1429 ms (±68.1) | 0.38 × (0.35–0.41) **Infinite** | 0.37 × (0.33–0.40) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 1.58 × (1.43–1.72) **Element Plus** |
| Ascending: click to settled (lower is better) | 3733 ms (±213) | 3860 ms (±264) | 9539 ms (±578) | 904 ms (±52.3) | 1432 ms (±68.5) | 0.38 × (0.35–0.41) **Infinite** | 0.37 × (0.33–0.40) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 1.58 × (1.43–1.73) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3601 ms (±258) | 3973 ms (±232) | 9546 ms (±506) | 998 ms (±45.2) | 1474 ms (±86.3) | 0.41 × (0.35–0.44) **Infinite** | 0.37 × (0.33–0.39) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.48 × (1.33–1.57) **Element Plus** |
| Descending: click to settled (lower is better) | 3601 ms (±258) | 3973 ms (±232) | 9546 ms (±506) | 998 ms (±45.2) | 1474 ms (±86.3) | 0.41 × (0.35–0.44) **Infinite** | 0.37 × (0.33–0.39) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.48 × (1.33–1.57) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3735 ms (±213) | 3864 ms (±265) | 9552 ms (±578) | 1007 ms (±64.7) | 1451 ms (±70.9) | 0.39 × (0.36–0.42) **Infinite** | 0.38 × (0.33–0.41) **Infinite** | 0.15 × (0.13–0.17) **Infinite** | 1.44 × (1.28–1.59) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 3602 ms (±259) | 3976 ms (±232) | 9559 ms (±506) | 1097 ms (±43.6) | 1473 ms (±86.0) | 0.41 × (0.35–0.44) **Infinite** | 0.37 × (0.33–0.39) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.34 × (1.21–1.42) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3393 ms (±239) | 4452 ms (±415) | 8699 ms (±963) | 612 ms (±30.3) | 598 ms (±33.8) | 0.18 × (0.15–0.20) **Infinite** | 0.13 × (0.12–0.16) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.98 × (0.82–1.03) ≈ |
| Ascending: click to settled (lower is better) | 3393 ms (±239) | 4452 ms (±415) | 8699 ms (±963) | 612 ms (±30.3) | 600 ms (±33.8) | 0.18 × (0.16–0.20) **Infinite** | 0.13 × (0.12–0.16) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.98 × (0.82–1.04) ≈ |
| Descending: click to sorted rows painted (lower is better) | 3424 ms (±269) | 4163 ms (±370) | 8658 ms (±758) | 698 ms (±32.9) | 533 ms (±34.4) | 0.16 × (0.15–0.19) **Infinite** | 0.13 × (0.11–0.15) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.76 × (0.73–0.86) **Infinite** |
| Descending: click to settled (lower is better) | 3424 ms (±269) | 4163 ms (±370) | 8658 ms (±758) | 698 ms (±32.9) | 533 ms (±34.4) | 0.16 × (0.15–0.19) **Infinite** | 0.13 × (0.11–0.15) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.76 × (0.73–0.86) **Infinite** |
| Ascending: main thread, all tasks (lower is better) | 3504 ms (±393) | 4456 ms (±415) | 8719 ms (±962) | 801 ms (±62.2) | 622 ms (±30.2) | 0.18 × (0.15–0.21) **Infinite** | 0.14 × (0.13–0.16) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.78 × (0.68–0.91) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3425 ms (±269) | 4167 ms (±371) | 8670 ms (±757) | 795 ms (±62.7) | 528 ms (±34.8) | 0.15 × (0.15–0.19) **Infinite** | 0.13 × (0.11–0.14) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.66 × (0.59–0.76) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 13.4 ms (±0.33) | 26.6 ms (±0.53) | 254 ms (±1.89) | 33.4 ms (±0.96) | 31.9 ms (±0.70) | 2.37 × (2.28–2.45) **TanStack** | 1.20 × (1.15–1.22) **AG Grid** | 0.13 × (0.12–0.13) **Infinite** | 0.95 × (0.91–0.99) **Infinite** |
| Jump to rows painted (worst jump) (lower is better) | 30.4 ms (±2.20) | 62.1 ms (±4.63) | 393 ms (±12.0) | 54.5 ms (±1.34) | 54.4 ms (±16.7) | 1.79 × (1.61–2.98) **TanStack** | 0.88 × (0.77–1.46) ≈ | 0.14 × (0.13–0.23) **Infinite** | 1.00 × (0.91–1.66) ≈ |
| Jump to settled (median of jumps) (lower is better) | 13.4 ms (±0.33) | 26.6 ms (±0.53) | 254 ms (±1.89) | 33.4 ms (±0.96) | 31.9 ms (±0.70) | 2.37 × (2.28–2.45) **TanStack** | 1.20 × (1.15–1.22) **AG Grid** | 0.13 × (0.12–0.13) **Infinite** | 0.95 × (0.91–0.99) **Infinite** |
| Main thread, all tasks (all jumps) (lower is better) | 175 ms (±3.12) | 313 ms (±1.44) | 2869 ms (±17.2) | 455 ms (±8.86) | 468 ms (±6.46) | 2.67 × (2.62–2.76) **TanStack** | 1.50 × (1.47–1.52) **AG Grid** | 0.16 × (0.16–0.17) **Infinite** | 1.03 × (1.01–1.07) **Element Plus** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 61.5 % (±17.3) | 49.7 % (±6.55) | 13.5 % (±0.46) | 50.0 % (±0.11) | 80.6 % (±7.84) | 1.31 × (0.81–1.34) ≈ | 1.62 × (1.23–1.65) **Infinite** | 5.96 × (4.70–6.28) **Infinite** | 1.61 × (1.27–1.64) **Infinite** |
| Frames presented without main-thread update (lower is better) | 38.2 % (±17.1) | 48.7 % (±7.10) | 80.4 % (±1.02) | 49.5 % (±0.12) | 19.4 % (±7.84) | -18.7 (-20.4 to +19.4) ≈ | 0.40 × (0.36–0.75) **Infinite** | 0.24 × (0.22–0.45) **Infinite** | 0.39 × (0.36–0.74) **Infinite** |
| Frames dropped (lower is better) | 0.34 % (±0.24) | 1.40 % (±0.66) | 6.19 % (±1.13) | 0.55 % (±0.23) | 0.00 % (±0.00) | -0.34 (-0.67 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.14) | 58.4 fps (±0.53) | 6.03 fps (±0.06) | 59.7 fps (±0.27) | 55.2 fps (±1.24) | 0.92 × (0.90–0.95) **TanStack** | 0.94 × (0.92–0.97) **AG Grid** | 9.15 × (8.87–9.41) **Infinite** | 0.92 × (0.90–0.95) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.04) | 317 ms (±34.5) | 16.7 ms (±0.05) | 16.8 ms (±9.05) | 1.01 × (1.00–1.99) **TanStack** | 1.00 × (1.00–1.98) ≈ | 0.05 × (0.05–0.11) **Infinite** | 1.01 × (1.00–1.99) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.42) | 66.7 ms (±14.0) | 317 ms (±54.8) | 33.3 ms (±9.06) | 117 ms (±0.05) | 6.94 × (3.49–6.95) **TanStack** | 1.75 × (1.40–2.34) **AG Grid** | 0.37 × (0.28–0.37) **Infinite** | 3.50 × (3.49–6.95) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.24) | 1.10 % (±0.25) | 60.0 % (±2.28) | 0.54 % (±0.45) | 4.68 % (±2.16) | +4.68 (+1.70 to +5.99) **TanStack** | 4.23 × (1.54–8.61) **AG Grid** | 0.08 × (0.03–0.10) **Infinite** | +4.14 (+1.17 to +5.92) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 19.5 ms (±12.3) | 2376 ms (±40.5) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | -19.5 (-25.5 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 65.5 ms (±2.10) | 348 ms (±2.33) | 90.3 ms (±5.93) | 99.6 ms (±2.63) | 62.8 ms (±3.77) | 0.96 × (0.91–1.06) ≈ | 0.18 × (0.17–0.20) **Infinite** | 0.70 × (0.64–0.80) **Infinite** | 0.63 × (0.60–0.70) **Infinite** |
| Main thread: style recalc (lower is better) | 32.4 ms (±0.96) | 113 ms (±7.74) | 60.9 ms (±3.34) | 93.0 ms (±1.18) | 190 ms (±3.24) | 5.86 × (5.55–6.07) **TanStack** | 1.68 × (1.53–1.77) **AG Grid** | 3.12 × (3.03–3.46) **PrimeVue** | 2.04 × (2.02–2.12) **Element Plus** |
| Main thread: all tasks (lower is better) | 805 ms (±26.9) | 1481 ms (±36.9) | 3113 ms (±59.4) | 1961 ms (±47.5) | 1559 ms (±29.2) | 1.94 × (1.86–2.03) **TanStack** | 1.05 × (1.03–1.11) **AG Grid** | 0.50 × (0.48–0.51) **Infinite** | 0.80 × (0.76–0.82) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.3 % (±10.8) | 100 % (±6.24) | 96.8 % (±0.35) | 80.3 % (±0.06) | 93.4 % (±3.29) | 1.16 × (0.90–1.19) ≈ | 0.93 × (0.88–1.09) ≈ | 0.96 × (0.90–0.99) **PrimeVue** | 1.16 × (1.09–1.19) **Infinite** |
| Frames presented without main-thread update (lower is better) | 19.0 % (±10.4) | 0.00 % (±5.89) | 3.20 % (±0.35) | 19.0 % (±0.30) | 6.62 % (±3.29) | -12.4 (-14.8 to +9.72) ≈ | +6.62 (-6.56 to +12.5) ≈ | 2.07 × (1.31–3.91) **PrimeVue** | 0.35 × (0.22–0.66) **Infinite** |
| Frames dropped (lower is better) | 0.70 % (±0.39) | 0.00 % (±0.35) | 0.00 % (±0.00) | 0.68 % (±0.30) | 0.00 % (±0.00) | -0.70 (-0.70 to 0.00) ≈ | 0.00 (-0.78 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.21) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.01) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 16.8 ms (±0.04) | 16.8 ms (±0.05) | 1.01 × (0.99–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±7.42) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (0.50–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.35) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (-0.79 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 40.2 ms (±4.64) | 59.2 ms (±4.90) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 20.2 ms (±1.18) | 0.50 × (0.43–0.59) **Infinite** | 0.34 × (0.30–0.38) **Infinite** | +20.2 (+18.8 to +21.5) **PrimeVue** | +20.2 (+18.8 to +21.5) **Element Plus** |
| Main thread: style recalc (lower is better) | 12.3 ms (±1.44) | 31.2 ms (±2.40) | 0.00 ms (±0.00) | 8.04 ms (±1.11) | 26.6 ms (±1.91) | 2.17 × (1.88–2.56) **TanStack** | 0.85 × (0.76–0.97) **Infinite** | +26.6 (+25.7 to +30.3) **PrimeVue** | 3.31 × (2.96–4.25) **Element Plus** |
| Main thread: all tasks (lower is better) | 332 ms (±27.3) | 396 ms (±34.7) | 36.8 ms (±6.22) | 944 ms (±23.6) | 443 ms (±14.3) | 1.33 × (1.18–1.46) **TanStack** | 1.12 × (0.99–1.25) ≈ | 12.0 × (9.97–15.1) **PrimeVue** | 0.47 × (0.45–0.49) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.28 % (±0.40) | 2.03 % (±0.54) | 0.00 % (±0.00) | 2.40 % (±1.32) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 11.4 % (±1.98) | 10.1 % (±2.69) | 0.00 % (±0.00) | 12.0 % (±6.61) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 9.23 % (±4.93) | 17.0 % (±4.58) | 94.6 % (±0.60) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 2.53 % (±0.50) | 7.05 % (±0.93) | 89.7 % (±0.61) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 7.00 rows (±2.39) | 18.0 rows (±0.89) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 66.0 (±1.92) | 55.0 (±1.41) | 74.0 (±0.00) | 64.0 (±1.82) | 73.0 (±0.84) | 1.11 × (1.06–1.14) **Infinite** | 1.33 × (1.31–1.40) **Infinite** | 0.99 × (0.97–1.00) ≈ | 1.14 × (1.09–1.18) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 454 ms (±3.40) | 120 ms (±2.74) | 645 ms (±1.91) | 22.0 ms (±1.45) | 322 ms (±7.21) | 0.71 × (0.69–0.73) **Infinite** | 2.67 × (2.56–2.74) **AG Grid** | 0.50 × (0.48–0.51) **Infinite** | 14.6 × (13.6–15.9) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 640 ms (±9.65) | 133 ms (±2.13) | 806 ms (±14.9) | 29.5 ms (±8.47) | 396 ms (±5.65) | 0.62 × (0.59–0.63) **Infinite** | 2.97 × (2.87–2.99) **AG Grid** | 0.49 × (0.47–0.50) **Infinite** | 13.4 × (8.54–14.1) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 454 ms (±3.40) | 120 ms (±2.74) | 645 ms (±1.91) | 22.0 ms (±1.45) | 322 ms (±7.21) | 0.71 × (0.69–0.73) **Infinite** | 2.67 × (2.56–2.74) **AG Grid** | 0.50 × (0.48–0.51) **Infinite** | 14.6 × (13.6–15.9) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 3.63 ms (±0.25) | 2.58 ms (±0.12) | 9.25 ms (±1.14) | 6.33 ms (±0.87) | 2.12 ms (±0.07) | 0.58 × (0.52–0.61) **Infinite** | 0.82 × (0.77–0.86) **Infinite** | 0.23 × (0.21–0.28) **Infinite** | 0.33 × (0.27–0.35) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.36 ms (±0.04) | 0.00 ms (±0.00) | 1.07 ms (±0.07) | 16.0 ms (±0.39) | +16.0 (+15.7 to +16.7) **TanStack** | 11.7 × (11.1–12.3) **AG Grid** | +16.0 (+15.7 to +16.7) **PrimeVue** | 14.9 × (14.1–16.7) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2473 ms (±11.0) | 614 ms (±14.2) | 3390 ms (±22.5) | 197 ms (±3.32) | 1677 ms (±25.6) | 0.68 × (0.67–0.69) **Infinite** | 2.73 × (2.61–2.78) **AG Grid** | 0.49 × (0.49–0.50) **Infinite** | 8.50 × (8.30–8.74) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3612 ms (±172) | 4943 ms (±230) | 8219 ms (±197) | 636 ms (±19.0) | 496 ms (±8.89) | 0.14 × (0.13–0.14) **Infinite** | 0.10 × (0.09–0.10) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.78 × (0.76–0.82) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 3752 ms (±144) | 5207 ms (±248) | 8651 ms (±115) | 649 ms (±26.1) | 609 ms (±32.5) | 0.16 × (0.15–0.18) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.94 × (0.88–1.04) ≈ |
| Update to settled (median of updates) (lower is better) | 3612 ms (±172) | 4943 ms (±230) | 8219 ms (±197) | 636 ms (±19.0) | 496 ms (±8.89) | 0.14 × (0.13–0.14) **Infinite** | 0.10 × (0.09–0.10) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.78 × (0.76–0.82) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.68 ms (±11.8) | 16.1 ms (±4.78) | 14.3 ms (±0.23) | 10.8 ms (±0.30) | 8.25 ms (±0.32) | 1.24 × (0.29–1.35) ≈ | 0.51 × (0.32–0.58) **Infinite** | 0.58 × (0.56–0.62) **Infinite** | 0.76 × (0.73–0.82) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 5.08 ms (±11.6) | 0.15 ms (±0.02) | 17.1 ms (±1.10) | 7.77 ms (±0.43) | 18.4 ms (±0.92) | 3.63 × (0.63–4.54) ≈ | 125 × (107–141) **AG Grid** | 1.08 × (1.01–1.21) **PrimeVue** | 2.37 × (2.25–2.67) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 19232 ms (±918) | 25223 ms (±1142) | 41303 ms (±642) | 3421 ms (±89.7) | 2600 ms (±32.8) | 0.14 × (0.13–0.15) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.76 × (0.75–0.80) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1389 ms (±13.9) | 277 ms (±14.1) | 575 ms (±17.2) | 48.4 ms (±1.20) | 282 ms (±5.95) | 0.20 × (0.19–0.21) **Infinite** | 1.02 × (0.96–1.12) ≈ | 0.49 × (0.47–0.50) **Infinite** | 5.83 × (5.54–5.99) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1577 ms (±56.6) | 295 ms (±10.1) | 709 ms (±20.0) | 57.4 ms (±1.94) | 352 ms (±5.48) | 0.22 × (0.21–0.23) **Infinite** | 1.19 × (1.16–1.27) **AG Grid** | 0.50 × (0.47–0.51) **Infinite** | 6.14 × (6.04–6.68) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1389 ms (±13.9) | 277 ms (±14.1) | 575 ms (±17.2) | 48.4 ms (±1.20) | 282 ms (±5.95) | 0.20 × (0.19–0.21) **Infinite** | 1.02 × (0.96–1.12) ≈ | 0.49 × (0.47–0.50) **Infinite** | 5.83 × (5.54–5.99) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.25 ms (±0.32) | 5.01 ms (±0.05) | 9.66 ms (±0.20) | 6.43 ms (±0.60) | 4.09 ms (±0.21) | 0.96 × (0.85–1.06) ≈ | 0.81 × (0.78–0.89) **Infinite** | 0.42 × (0.40–0.46) **Infinite** | 0.64 × (0.57–0.73) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.16 ms (±0.16) | 0.62 ms (±0.05) | 7.26 ms (±0.21) | 1.43 ms (±0.13) | 16.9 ms (±4.18) | 14.5 × (11.3–22.7) **TanStack** | 27.2 × (23.9–42.7) **AG Grid** | 2.32 × (2.23–3.64) **PrimeVue** | 11.8 × (10.1–18.4) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6529 ms (±109) | 1666 ms (±63.6) | 2980 ms (±90.5) | 343 ms (±5.14) | 1466 ms (±27.2) | 0.22 × (0.22–0.23) **Infinite** | 0.88 × (0.85–0.94) **Infinite** | 0.49 × (0.46–0.51) **Infinite** | 4.28 × (4.18–4.42) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1781 ms (±31.1) | 778 ms (±11.4) | 0.44 × (0.42–0.45) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2152 ms (±43.7) | 945 ms (±16.9) | 0.44 × (0.42–0.45) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1781 ms (±31.1) | 778 ms (±11.4) | 0.44 × (0.42–0.45) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.07 ms (±0.12) | 1.21 ms (±0.06) | 0.59 × (0.55–0.64) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 10.3 ms (±5.19) | +10.3 (+10.1 to +21.9) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9502 ms (±125) | 4105 ms (±46.9) | 0.43 × (0.42–0.44) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 520 ms (±35.1) | 180 ms (±14.2) | 848 ms (±65.3) | 24.7 ms (±5.82) | 398 ms (±107) | 0.77 × (0.65–1.14) ≈ | 2.21 × (1.99–3.47) **AG Grid** | 0.47 × (0.42–0.72) **Infinite** | 16.1 × (14.5–33.2) **Element Plus** |
| Update delay, p95 (lower is better) | 548 ms (±8.81) | 119 ms (±2.58) | 662 ms (±12.0) | 14.6 ms (±1.75) | 337 ms (±13.6) | 0.62 × (0.59–0.66) **Infinite** | 2.83 × (2.72–3.06) **AG Grid** | 0.51 × (0.49–0.55) **Infinite** | 23.1 × (18.3–24.3) **Element Plus** |
| Frames committed per second (higher is better) | 1.78 fps (±0.01) | 7.91 fps (±0.25) | 1.24 fps (±0.02) | 58.2 fps (±0.55) | 2.97 fps (±0.07) | 1.67 × (1.60–1.70) **Infinite** | 0.38 × (0.35–0.39) **AG Grid** | 2.39 × (2.27–2.42) **Infinite** | 0.05 × (0.05–0.05) **Element Plus** |
| Gap between frames, p95 (lower is better) | 958 ms (±8.24) | 174 ms (±14.5) | 1302 ms (±27.7) | 29.1 ms (±1.17) | 430 ms (±16.1) | 0.45 × (0.43–0.47) **Infinite** | 2.47 × (2.30–2.83) **AG Grid** | 0.33 × (0.32–0.36) **Infinite** | 14.8 × (13.7–15.5) **Element Plus** |
| Longest gap between frames (lower is better) | 1119 ms (±14.8) | 253 ms (±5.49) | 1509 ms (±34.6) | 139 ms (±35.2) | 472 ms (±26.1) | 0.42 × (0.38–0.45) **Infinite** | 1.87 × (1.70–1.97) **AG Grid** | 0.31 × (0.29–0.33) **Infinite** | 3.40 × (3.10–6.76) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4049 ms (±35.1) | 2467 ms (±56.2) | 4477 ms (±65.3) | 82.6 ms (±37.3) | 3639 ms (±108) | 0.90 × (0.88–0.95) **Infinite** | 1.47 × (1.45–1.59) **AG Grid** | 0.81 × (0.80–0.87) **Infinite** | 44.0 × (41.6–424) **Element Plus** |
| Main thread: layout (lower is better) | 5.75 ms (±0.10) | 16.5 ms (±0.56) | 9.87 ms (±0.66) | 140 ms (±4.50) | 5.41 ms (±0.08) | 0.94 × (0.91–0.96) **Infinite** | 0.33 × (0.31–0.34) **Infinite** | 0.55 × (0.52–0.60) **Infinite** | 0.04 × (0.04–0.04) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 8.88 ms (±0.31) | 0.00 ms (±0.00) | 20.5 ms (±0.98) | 39.3 ms (±0.30) | +39.3 (+39.2 to +39.9) **TanStack** | 4.43 × (4.27–4.64) **AG Grid** | +39.3 (+39.2 to +39.9) **PrimeVue** | 1.92 × (1.76–1.97) **Element Plus** |
| Main thread: all tasks (lower is better) | 4501 ms (±36.9) | 4160 ms (±14.2) | 4829 ms (±65.3) | 2400 ms (±52.1) | 4387 ms (±108) | 0.97 × (0.96–1.02) ≈ | 1.05 × (1.04–1.10) **AG Grid** | 0.91 × (0.90–0.96) **Infinite** | 1.83 × (1.76–1.91) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 7568 ms (±332) | 6462 ms (±282) | 13158 ms (±566) | 835 ms (±266) | 898 ms (±231) | 0.12 × (0.07–0.16) **Infinite** | 0.14 × (0.09–0.18) **Infinite** | 0.07 × (0.04–0.09) **Infinite** | 1.08 × (0.60–1.42) ≈ |
| Update delay, p95 (lower is better) | 3721 ms (±62.3) | 4875 ms (±182) | 8377 ms (±306) | 639 ms (±12.3) | 563 ms (±18.8) | 0.15 × (0.15–0.16) **Infinite** | 0.12 × (0.11–0.12) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.88 × (0.85–0.92) **Infinite** |
| Frames committed per second (higher is better) | 0.17 fps (±0.00) | 0.10 fps (±0.00) | 0.06 fps (±0.00) | 1.28 fps (±0.05) | 1.84 fps (±0.06) | 10.6 × (9.98–11.3) **Infinite** | 19.2 × (17.7–19.7) **Infinite** | 31.5 × (29.3–32.7) **Infinite** | 1.43 × (1.32–1.48) **Infinite** |
| Gap between frames, p95 (lower is better) | 7345 ms (±189) | 10442 ms (±282) | 17138 ms (±566) | 1263 ms (±45.9) | 701 ms (±20.6) | 0.10 × (0.09–0.10) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.04 × (0.04–0.04) **Infinite** | 0.56 × (0.53–0.61) **Infinite** |
| Longest gap between frames (lower is better) | 7525 ms (±198) | 10442 ms (±282) | 17138 ms (±566) | 1461 ms (±33.9) | 759 ms (±27.1) | 0.10 × (0.09–0.10) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.04 × (0.04–0.05) **Infinite** | 0.52 × (0.48–0.54) **Infinite** |
| Long tasks: total blocking time (lower is better) | 11398 ms (±332) | 10342 ms (±282) | 17038 ms (±566) | 4465 ms (±240) | 4343 ms (±212) | 0.38 × (0.35–0.41) **Infinite** | 0.42 × (0.40–0.45) **Infinite** | 0.25 × (0.24–0.27) **Infinite** | 0.97 × (0.86–1.04) ≈ |
| Main thread: layout (lower is better) | 4.02 ms (±0.32) | 6.13 ms (±4.02) | 6.65 ms (±0.09) | 16.5 ms (±0.72) | 14.6 ms (±0.72) | 3.63 × (3.37–4.26) **TanStack** | 2.38 × (0.96–2.54) ≈ | 2.19 × (2.07–2.34) **PrimeVue** | 0.88 × (0.82–0.96) **Infinite** |
| Main thread: style recalc (lower is better) | 2.11 ms (±0.12) | 0.03 ms (±0.00) | 4.18 ms (±0.51) | 11.6 ms (±0.57) | 31.1 ms (±1.84) | 14.7 × (12.9–16.8) **TanStack** | 1074 × (919–1246) **AG Grid** | 7.46 × (5.89–7.68) **PrimeVue** | 2.69 × (2.36–2.93) **Element Plus** |
| Main thread: all tasks (lower is better) | 11549 ms (±333) | 10446 ms (±282) | 17152 ms (±513) | 4931 ms (±343) | 4880 ms (±233) | 0.42 × (0.39–0.45) **Infinite** | 0.47 × (0.45–0.50) **Infinite** | 0.28 × (0.26–0.30) **Infinite** | 0.99 × (0.87–1.05) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2195 ms (±685) | 374 ms (±52.1) | 645 ms (±261) | 48.6 ms (±8.07) | 401 ms (±63.3) | 0.18 × (0.15–0.46) **Infinite** | 1.07 × (0.87–1.40) ≈ | 0.62 × (0.35–0.78) **Infinite** | 8.24 × (6.07–9.97) **Element Plus** |
| Update delay, p95 (lower is better) | 1348 ms (±29.6) | 272 ms (±14.2) | 548 ms (±29.0) | 38.2 ms (±1.40) | 266 ms (±5.16) | 0.20 × (0.19–0.20) **Infinite** | 0.98 × (0.92–1.05) ≈ | 0.49 × (0.44–0.50) **Infinite** | 6.96 × (6.70–7.40) **Element Plus** |
| Frames committed per second (higher is better) | 0.63 fps (±0.02) | 3.47 fps (±0.20) | 1.52 fps (±0.08) | 25.6 fps (±0.71) | 3.65 fps (±0.05) | 5.77 × (5.57–6.12) **Infinite** | 1.05 × (0.98–1.14) ≈ | 2.40 × (2.31–2.65) **Infinite** | 0.14 × (0.14–0.15) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2261 ms (±68.3) | 490 ms (±48.1) | 1050 ms (±58.7) | 46.6 ms (±2.95) | 355 ms (±5.20) | 0.16 × (0.15–0.16) **Infinite** | 0.73 × (0.69–0.89) **Infinite** | 0.34 × (0.31–0.36) **Infinite** | 7.62 × (7.30–8.67) **Element Plus** |
| Longest gap between frames (lower is better) | 2389 ms (±46.4) | 523 ms (±23.5) | 1253 ms (±60.2) | 98.7 ms (±1.51) | 392 ms (±13.5) | 0.16 × (0.16–0.17) **Infinite** | 0.75 × (0.70–0.81) **Infinite** | 0.31 × (0.28–0.33) **Infinite** | 3.97 × (3.85–4.19) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 5925 ms (±658) | 3557 ms (±69.5) | 4224 ms (±249) | 34.4 ms (±8.86) | 3476 ms (±61.9) | 0.59 × (0.57–0.74) **Infinite** | 0.98 × (0.96–1.01) ≈ | 0.82 × (0.74–0.85) **Infinite** | 101 × (72.3–145) **Element Plus** |
| Main thread: layout (lower is better) | 3.02 ms (±0.34) | 13.8 ms (±0.77) | 14.7 ms (±0.94) | 83.5 ms (±1.93) | 10.7 ms (±0.20) | 3.54 × (3.41–4.59) **TanStack** | 0.78 × (0.75–0.88) **Infinite** | 0.73 × (0.66–0.75) **Infinite** | 0.13 × (0.12–0.13) **Infinite** |
| Main thread: style recalc (lower is better) | 1.04 ms (±0.09) | 1.82 ms (±0.28) | 9.59 ms (±0.61) | 13.5 ms (±0.44) | 48.5 ms (±0.76) | 46.5 × (44.8–56.0) **TanStack** | 26.6 × (21.1–30.9) **AG Grid** | 5.05 × (4.92–5.79) **PrimeVue** | 3.60 × (3.42–3.74) **Element Plus** |
| Main thread: all tasks (lower is better) | 6177 ms (±688) | 4358 ms (±51.2) | 4626 ms (±261) | 4019 ms (±8.90) | 4384 ms (±63.3) | 0.71 × (0.69–0.89) **Infinite** | 1.01 × (0.99–1.03) ≈ | 0.95 × (0.86–0.97) **Infinite** | 1.09 × (1.07–1.11) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3001 ms (±262) | 1319 ms (±299) | 0.44 × (0.32–0.55) **Infinite** |
| Update delay, p95 (lower is better) | 1720 ms (±118) | 772 ms (±19.4) | 0.45 × (0.40–0.47) **Infinite** |
| Frames committed per second (higher is better) | 0.43 fps (±0.02) | 1.21 fps (±0.05) | 2.81 × (2.63–3.00) **Infinite** |
| Gap between frames, p95 (lower is better) | 3420 ms (±166) | 963 ms (±25.8) | 0.28 × (0.26–0.30) **Infinite** |
| Longest gap between frames (lower is better) | 3610 ms (±182) | 965 ms (±35.2) | 0.27 × (0.25–0.29) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6780 ms (±262) | 4973 ms (±273) | 0.73 × (0.67–0.78) **Infinite** |
| Main thread: layout (lower is better) | 1.19 ms (±0.13) | 1.48 ms (±0.16) | 1.25 × (1.07–1.55) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.3 ms (±0.97) | +12.3 (+11.4 to +13.9) **TanStack** |
| Main thread: all tasks (lower is better) | 6982 ms (±262) | 5302 ms (±298) | 0.76 × (0.70–0.81) **Infinite** |

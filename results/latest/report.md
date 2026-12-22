# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-22T00:54:30.693Z
- TanStack Table 9.3.4 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.10 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 679 ms (±30.8) | 3381 ms (±70.9) | 1357 ms (±41.3) | 80.3 ms (±4.96) | 695 ms (±44.7) | 1.02 × (0.90–1.08) ≈ | 0.21 × (0.18–0.22) **Infinite** | 0.51 × (0.46–0.54) **Infinite** | 8.65 × (7.55–9.57) **Element Plus** |
| Time until settled (lower is better) | 679 ms (±30.8) | 3485 ms (±67.1) | 1357 ms (±41.3) | 80.3 ms (±4.96) | 718 ms (±45.3) | 1.06 × (0.93–1.11) ≈ | 0.21 × (0.18–0.22) **Infinite** | 0.53 × (0.47–0.56) **Infinite** | 8.94 × (7.81–9.88) **Element Plus** |
| Main thread: layout (lower is better) | 11.2 ms (±2.30) | 9.10 ms (±0.74) | 14.0 ms (±5.84) | 6.62 ms (±0.16) | 5.33 ms (±0.31) | 0.48 × (0.41–0.73) **Infinite** | 0.59 × (0.53–0.64) **Infinite** | 0.38 × (0.21–0.42) **Infinite** | 0.80 × (0.76–0.89) **Infinite** |
| Main thread: style recalc (lower is better) | 3.78 ms (±1.46) | 19.4 ms (±1.81) | 10.6 ms (±4.56) | 3.87 ms (±0.13) | 10.7 ms (±0.84) | 2.83 × (1.65–3.43) **TanStack** | 0.55 × (0.47–0.64) **Infinite** | 1.01 × (0.56–1.18) ≈ | 2.77 × (2.54–3.09) **Element Plus** |
| Main thread: all tasks (lower is better) | 681 ms (±30.4) | 3408 ms (±60.3) | 1453 ms (±50.3) | 82.9 ms (±4.24) | 767 ms (±46.3) | 1.13 × (1.00–1.19) **TanStack** | 0.23 × (0.20–0.24) **Infinite** | 0.53 × (0.48–0.57) **Infinite** | 9.26 × (8.18–10.0) **Element Plus** |
| Memory retained by grid: total (lower is better) | 169 MB (±0.06) | 659 MB (±0.01) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.54 × (0.54–0.54) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 154 MB (±0.06) | 659 MB (±0.01) | 21.6 MB (±0.03) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.59 × (0.59–0.59) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.19–4.21) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.13 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.03 × (0.03–0.06) **Infinite** | 1.99 × (1.99–1.99) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4072 ms (±184) | 4888 ms (±385) | 15662 ms (±547) | 1351 ms (±144) | 2523 ms (±174) | 0.62 × (0.53–0.65) **Infinite** | 0.52 × (0.45–0.58) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 1.87 × (1.57–2.07) **Element Plus** |
| Ascending: click to settled (lower is better) | 4072 ms (±184) | 4888 ms (±385) | 15662 ms (±547) | 1351 ms (±144) | 2528 ms (±175) | 0.62 × (0.53–0.66) **Infinite** | 0.52 × (0.45–0.59) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 1.87 × (1.58–2.08) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3897 ms (±389) | 4658 ms (±387) | 15847 ms (±720) | 1433 ms (±133) | 1010 ms (±62.6) | 0.26 × (0.22–0.28) **Infinite** | 0.22 × (0.18–0.23) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.70 × (0.59–0.74) **Infinite** |
| Descending: click to settled (lower is better) | 3897 ms (±389) | 4658 ms (±387) | 15847 ms (±720) | 1433 ms (±133) | 1010 ms (±62.6) | 0.26 × (0.22–0.28) **Infinite** | 0.22 × (0.18–0.23) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.70 × (0.59–0.74) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 18.6 ms (±7.92) | 248 ms (±24.0) | 1505 ms (±78.4) | 46.5 ms (±2.71) | 609 ms (±87.0) | 32.7 × (17.0–37.4) **TanStack** | 2.46 × (1.80–2.81) **AG Grid** | 0.40 × (0.32–0.46) **Infinite** | 13.1 × (10.1–15.0) **Element Plus** |
| Unsort: click to settled (lower is better) | 18.6 ms (±7.92) | 248 ms (±24.0) | 1505 ms (±78.4) | 46.5 ms (±2.71) | 895 ms (±89.1) | 48.0 × (25.0–52.5) **TanStack** | 3.61 × (2.78–3.95) **AG Grid** | 0.59 × (0.51–0.66) **Infinite** | 19.3 × (15.8–21.0) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 4070 ms (±185) | 4894 ms (±386) | 15691 ms (±549) | 1606 ms (±192) | 2589 ms (±178) | 0.64 × (0.55–0.67) **Infinite** | 0.53 × (0.46–0.60) **Infinite** | 0.17 × (0.14–0.18) **Infinite** | 1.61 × (1.41–2.12) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 3898 ms (±389) | 4662 ms (±387) | 16031 ms (±750) | 1528 ms (±159) | 1011 ms (±63.5) | 0.26 × (0.22–0.29) **Infinite** | 0.22 × (0.18–0.23) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.66 × (0.54–0.72) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 20.9 ms (±3.88) | 251 ms (±24.1) | 1527 ms (±78.7) | 49.4 ms (±2.60) | 616 ms (±86.5) | 29.4 × (21.2–33.7) **TanStack** | 2.45 × (1.82–2.81) **AG Grid** | 0.40 × (0.32–0.46) **Infinite** | 12.5 × (9.81–14.3) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3291 ms (±121) | 4830 ms (±273) | 13057 ms (±542) | 894 ms (±46.3) | 806 ms (±87.3) | 0.24 × (0.24–0.30) **Infinite** | 0.17 × (0.15–0.20) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.90 × (0.82–1.09) ≈ |
| Ascending: click to settled (lower is better) | 3291 ms (±121) | 4830 ms (±273) | 13057 ms (±542) | 894 ms (±46.3) | 810 ms (±87.6) | 0.25 × (0.24–0.30) **Infinite** | 0.17 × (0.15–0.20) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.91 × (0.82–1.09) ≈ |
| Descending: click to sorted rows painted (lower is better) | 3292 ms (±73.6) | 4888 ms (±156) | 13443 ms (±633) | 887 ms (±55.6) | 867 ms (±93.0) | 0.26 × (0.23–0.31) **Infinite** | 0.18 × (0.16–0.21) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.98 × (0.84–1.15) ≈ |
| Descending: click to settled (lower is better) | 3292 ms (±73.6) | 4888 ms (±156) | 13443 ms (±633) | 887 ms (±55.6) | 867 ms (±93.0) | 0.26 × (0.23–0.31) **Infinite** | 0.18 × (0.16–0.21) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.98 × (0.84–1.15) ≈ |
| Unsort: click to unsorted rows painted (lower is better) | 18.8 ms (±0.87) | 254 ms (±16.5) | 1455 ms (±65.9) | 46.3 ms (±2.36) | 504 ms (±133) | 26.8 × (24.0–39.9) **TanStack** | 1.98 × (1.75–2.94) **AG Grid** | 0.35 × (0.31–0.51) **Infinite** | 10.9 × (9.67–16.2) **Element Plus** |
| Unsort: click to settled (lower is better) | 18.8 ms (±0.87) | 254 ms (±16.5) | 1455 ms (±65.9) | 46.3 ms (±2.36) | 796 ms (±133) | 42.3 × (37.9–56.0) **TanStack** | 3.13 × (2.80–4.06) **AG Grid** | 0.55 × (0.49–0.71) **Infinite** | 17.2 × (15.4–22.2) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3734 ms (±172) | 4835 ms (±281) | 13086 ms (±544) | 988 ms (±131) | 869 ms (±84.4) | 0.23 × (0.22–0.28) **Infinite** | 0.18 × (0.16–0.21) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.88 × (0.73–1.13) ≈ |
| Descending: main thread, all tasks (lower is better) | 3294 ms (±75.5) | 4892 ms (±156) | 13477 ms (±630) | 1015 ms (±163) | 868 ms (±91.4) | 0.26 × (0.23–0.31) **Infinite** | 0.18 × (0.16–0.21) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.86 × (0.67–1.02) ≈ |
| Unsort: main thread, all tasks (lower is better) | 20.7 ms (±0.86) | 258 ms (±17.0) | 1476 ms (±65.6) | 49.0 ms (±1.79) | 507 ms (±135) | 24.5 × (21.9–36.5) **TanStack** | 1.96 × (1.76–2.92) **AG Grid** | 0.34 × (0.31–0.51) **Infinite** | 10.3 × (9.25–15.4) **Element Plus** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 19.1 ms (±1.01) | 39.7 ms (±1.31) | 457 ms (±8.63) | 51.7 ms (±0.28) | 53.5 ms (±2.23) | 2.80 × (2.56–3.02) **TanStack** | 1.35 × (1.28–1.47) **AG Grid** | 0.12 × (0.11–0.13) **Infinite** | 1.03 × (1.01–1.10) **Element Plus** |
| Jump to rows painted (worst jump) (lower is better) | 48.0 ms (±8.23) | 88.2 ms (±1.19) | 656 ms (±13.4) | 84.8 ms (±4.07) | 85.1 ms (±3.53) | 1.77 × (1.33–2.00) **TanStack** | 0.97 × (0.92–1.02) ≈ | 0.13 × (0.13–0.14) **Infinite** | 1.00 × (0.94–1.10) ≈ |
| Jump to settled (median of jumps) (lower is better) | 19.1 ms (±1.01) | 39.7 ms (±1.31) | 457 ms (±8.63) | 51.7 ms (±0.28) | 53.5 ms (±2.23) | 2.80 × (2.56–3.02) **TanStack** | 1.35 × (1.28–1.47) **AG Grid** | 0.12 × (0.11–0.13) **Infinite** | 1.03 × (1.01–1.10) **Element Plus** |
| Main thread, all tasks (all jumps) (lower is better) | 472 ms (±14.1) | 489 ms (±12.0) | 5053 ms (±81.6) | 679 ms (±5.78) | 733 ms (±7.22) | 1.55 × (1.52–1.62) **TanStack** | 1.50 × (1.45–1.53) **AG Grid** | 0.15 × (0.14–0.15) **Infinite** | 1.08 × (1.06–1.10) **Element Plus** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 50.3 % (±0.12) | 47.0 % (±0.34) | 8.77 % (±0.24) | 46.0 % (±0.52) | 48.6 % (±2.49) | 0.97 × (0.89–1.03) ≈ | 1.03 × (0.96–1.10) ≈ | 5.54 × (5.13–5.88) **Infinite** | 1.06 × (0.98–1.12) ≈ |
| Frames presented without main-thread update (lower is better) | 49.5 % (±0.13) | 46.4 % (±0.39) | 75.9 % (±2.18) | 45.4 % (±0.52) | 51.4 % (±2.63) | 1.04 × (0.98–1.11) ≈ | 1.11 × (1.04–1.18) **AG Grid** | 0.68 × (0.63–0.73) **Infinite** | 1.13 × (1.06–1.21) **Element Plus** |
| Frames dropped (lower is better) | 0.27 % (±0.25) | 6.51 % (±0.71) | 15.4 % (±2.42) | 8.66 % (±1.04) | 0.00 % (±0.36) | 0.00 × (0.00–2.95) ≈ | 0.00 × (0.00–0.12) **Infinite** | 0.00 × (0.00–0.05) **Infinite** | 0.00 × (0.00–0.09) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.29) | 53.2 fps (±0.73) | 4.57 fps (±0.02) | 51.0 fps (±1.05) | 20.4 fps (±1.36) | 0.34 × (0.31–0.37) **TanStack** | 0.38 × (0.35–0.42) **AG Grid** | 4.47 × (4.07–4.80) **Infinite** | 0.40 × (0.37–0.43) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.8 ms (±0.00) | 527 ms (±13.9) | 33.4 ms (±0.01) | 83.4 ms (±9.10) | 4.97 × (4.96–5.99) **TanStack** | 4.96 × (4.96–5.95) **AG Grid** | 0.16 × (0.15–0.19) **Infinite** | 2.50 × (2.50–2.99) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±14.8) | 100 ms (±11.7) | 617 ms (±9.11) | 50.0 ms (±0.05) | 200 ms (±14.0) | 11.9 × (4.00–12.9) **TanStack** | 2.00 × (1.72–2.40) **AG Grid** | 0.32 × (0.29–0.35) **Infinite** | 4.00 × (3.66–4.33) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.30) | 4.19 % (±0.51) | 47.1 % (±1.48) | 15.3 % (±1.92) | 90.5 % (±1.13) | +90.5 (+88.2 to +91.2) **TanStack** | 21.6 × (18.5–24.7) **AG Grid** | 1.92 × (1.88–2.07) **PrimeVue** | 5.92 × (5.33–7.46) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 147 ms (±46.2) | 3030 ms (±74.7) | 0.00 ms (±0.00) | 95.9 ms (±37.7) | +95.9 (+50.2 to +143) **TanStack** | 0.65 × (0.34–1.38) ≈ | 0.03 × (0.02–0.05) **Infinite** | +95.9 (+50.2 to +143) **Element Plus** |
| Main thread: layout (lower is better) | 104 ms (±8.41) | 504 ms (±24.3) | 88.3 ms (±1.64) | 155 ms (±12.0) | 95.0 ms (±3.46) | 0.92 × (0.78–0.94) **Infinite** | 0.19 × (0.17–0.20) **Infinite** | 1.08 × (1.00–1.12) ≈ | 0.61 × (0.53–0.63) **Infinite** |
| Main thread: style recalc (lower is better) | 55.2 ms (±4.83) | 146 ms (±9.89) | 59.8 ms (±2.35) | 136 ms (±3.13) | 295 ms (±6.00) | 5.34 × (4.48–5.46) **TanStack** | 2.02 × (1.78–2.10) **AG Grid** | 4.93 × (4.74–5.28) **PrimeVue** | 2.17 × (2.05–2.22) **Element Plus** |
| Main thread: all tasks (lower is better) | 1229 ms (±59.3) | 2003 ms (±62.8) | 3539 ms (±98.2) | 3024 ms (±13.0) | 2333 ms (±38.0) | 1.90 × (1.73–1.95) **TanStack** | 1.16 × (1.13–1.24) **AG Grid** | 0.66 × (0.64–0.70) **Infinite** | 0.77 × (0.75–0.78) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 74.0 % (±3.85) | 70.7 % (±7.71) | 96.7 % (±0.02) | 57.1 % (±6.13) | 89.0 % (±3.07) | 1.20 × (1.14–1.36) **Infinite** | 1.26 × (1.06–1.42) **Infinite** | 0.92 × (0.87–0.94) **PrimeVue** | 1.56 × (1.34–1.73) **Infinite** |
| Frames presented without main-thread update (lower is better) | 25.0 % (±3.79) | 28.0 % (±7.24) | 3.28 % (±0.02) | 38.9 % (±6.24) | 11.0 % (±3.01) | 0.44 × (0.34–0.61) **Infinite** | 0.39 × (0.29–0.78) **Infinite** | 3.35 × (2.62–4.51) **PrimeVue** | 0.28 × (0.20–0.47) **Infinite** |
| Frames dropped (lower is better) | 1.69 % (±0.55) | 1.27 % (±0.52) | 0.00 % (±0.00) | 4.02 % (±0.76) | 0.00 % (±0.59) | 0.00 × (0.00–0.83) **Infinite** | 0.00 × (0.00–1.47) ≈ | 0.00 (0.00 to +1.08) ≈ | 0.00 × (0.00–0.27) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.27) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 57.7 fps (±0.53) | 59.0 fps (±0.27) | 0.98 × (0.98–1.00) **TanStack** | 0.98 × (0.98–0.99) **AG Grid** | 0.98 × (0.98–0.99) **PrimeVue** | 1.02 × (1.02–1.04) **Infinite** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 16.8 ms (±0.00) | 16.8 ms (±0.04) | 1.01 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.00 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±9.06) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 33.4 ms (±7.42) | 33.3 ms (±0.04) | 1.98 × (1.00–1.99) ≈ | 1.98 × (1.98–1.99) **AG Grid** | 1.98 × (1.98–1.99) **PrimeVue** | 1.00 × (0.67–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.45) | 0.00 % (±0.00) | 0.00 % (±0.00) | 3.97 % (±0.71) | 1.63 % (±0.46) | +1.63 (+0.01 to +1.67) **TanStack** | +1.63 (+0.81 to +1.67) **AG Grid** | +1.63 (+0.81 to +1.67) **PrimeVue** | 0.41 × (0.17–0.51) **Infinite** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 63.3 ms (±3.31) | 89.2 ms (±6.24) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 28.5 ms (±1.69) | 0.45 × (0.40–0.49) **Infinite** | 0.32 × (0.27–0.34) **Infinite** | +28.5 (+25.4 to +29.7) **PrimeVue** | +28.5 (+25.4 to +29.7) **Element Plus** |
| Main thread: style recalc (lower is better) | 17.5 ms (±0.90) | 50.2 ms (±2.06) | 0.00 ms (±0.00) | 10.4 ms (±1.13) | 37.5 ms (±1.66) | 2.14 × (1.93–2.22) **TanStack** | 0.75 × (0.69–0.79) **Infinite** | +37.5 (+34.7 to +38.9) **PrimeVue** | 3.61 × (3.33–4.47) **Element Plus** |
| Main thread: all tasks (lower is better) | 741 ms (±27.6) | 626 ms (±52.8) | 35.7 ms (±5.68) | 1589 ms (±33.9) | 666 ms (±17.4) | 0.90 × (0.87–0.98) **Infinite** | 1.06 × (0.94–1.15) ≈ | 18.7 × (15.6–23.8) **PrimeVue** | 0.42 × (0.41–0.45) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.63 % (±0.76) | 8.33 % (±0.81) | 0.00 % (±0.00) | 1.90 % (±1.11) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 13.2 % (±3.78) | 14.6 % (±2.80) | 0.00 % (±0.00) | 9.52 % (±5.55) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Worst frame: correct samples (higher is better) | 80.0 % (±0.00) | 0.00 % (±0.00) | 100 % (±0.00) | 80.0 % (±0.00) | 100 % (±0.00) | 1.25 × (1.25–1.25) **Infinite** | +100 (+100 to +100) **Infinite** | 1.00 × (1.00–1.00) ≈ | 1.25 × (1.25–1.25) **Infinite** |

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
| Captured frames with blank rows (lower is better) | 17.6 % (±4.69) | 84.8 % (±5.35) | 94.3 % (±0.07) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 10.7 % (±1.94) | 32.8 % (±6.08) | 89.6 % (±0.43) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 51.0 (±2.70) | 33.0 (±2.30) | 70.0 (±0.84) | 29.0 (±0.71) | 51.0 (±1.30) | 1.00 × (0.94–1.09) ≈ | 1.55 × (1.42–1.70) **Infinite** | 0.73 × (0.70–0.75) **PrimeVue** | 1.76 × (1.69–1.82) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 445 ms (±18.9) | 148 ms (±11.8) | 1090 ms (±29.3) | 33.5 ms (±2.95) | 483 ms (±52.5) | 1.08 × (0.95–1.33) ≈ | 3.27 × (2.86–3.85) **AG Grid** | 0.44 × (0.39–0.52) **Infinite** | 14.4 × (12.6–17.0) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 702 ms (±32.7) | 168 ms (±21.4) | 1333 ms (±45.2) | 51.1 ms (±12.8) | 683 ms (±81.5) | 0.97 × (0.78–1.08) ≈ | 4.06 × (3.06–4.60) **AG Grid** | 0.51 × (0.41–0.57) **Infinite** | 13.4 × (8.51–15.5) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 445 ms (±18.9) | 148 ms (±11.8) | 1090 ms (±29.3) | 33.5 ms (±2.95) | 483 ms (±52.5) | 1.08 × (0.95–1.33) ≈ | 3.27 × (2.86–3.85) **AG Grid** | 0.44 × (0.39–0.52) **Infinite** | 14.4 × (12.6–17.0) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 5.74 ms (±0.54) | 4.02 ms (±0.37) | 13.4 ms (±1.77) | 9.26 ms (±1.25) | 2.73 ms (±0.07) | 0.48 × (0.42–0.53) **Infinite** | 0.68 × (0.60–0.76) **Infinite** | 0.20 × (0.17–0.23) **Infinite** | 0.29 × (0.24–0.32) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.96 ms (±0.17) | 0.00 ms (±0.00) | 1.43 ms (±0.14) | 27.7 ms (±2.80) | +27.7 (+27.3 to +33.9) **TanStack** | 14.2 × (12.7–17.3) **AG Grid** | +27.7 (+27.3 to +33.9) **PrimeVue** | 19.3 × (16.9–23.7) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2464 ms (±44.5) | 778 ms (±53.8) | 5668 ms (±161) | 288 ms (±10.8) | 2629 ms (±220) | 1.07 × (0.93–1.18) ≈ | 3.38 × (2.96–3.96) **AG Grid** | 0.46 × (0.41–0.51) **Infinite** | 9.14 × (8.00–10.1) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3852 ms (±494) | 5770 ms (±255) | 12175 ms (±831) | 856 ms (±57.2) | 699 ms (±124) | 0.18 × (0.15–0.25) **Infinite** | 0.12 × (0.11–0.16) **Infinite** | 0.06 × (0.05–0.08) **Infinite** | 0.82 × (0.71–1.10) ≈ |
| Update to rows painted (worst update) (lower is better) | 4158 ms (±514) | 6103 ms (±318) | 12820 ms (±1061) | 915 ms (±55.2) | 982 ms (±266) | 0.24 × (0.18–0.35) **Infinite** | 0.16 × (0.13–0.24) **Infinite** | 0.08 × (0.06–0.11) **Infinite** | 1.07 × (0.83–1.60) ≈ |
| Update to settled (median of updates) (lower is better) | 3852 ms (±494) | 5770 ms (±255) | 12175 ms (±831) | 856 ms (±57.2) | 699 ms (±124) | 0.18 × (0.15–0.25) **Infinite** | 0.12 × (0.11–0.16) **Infinite** | 0.06 × (0.05–0.08) **Infinite** | 0.82 × (0.71–1.10) ≈ |
| Main thread: layout (all updates) (lower is better) | 9.42 ms (±0.48) | 21.4 ms (±9.00) | 20.6 ms (±2.26) | 15.4 ms (±0.35) | 12.3 ms (±0.64) | 1.30 × (1.18–1.41) **TanStack** | 0.57 × (0.29–0.62) **Infinite** | 0.59 × (0.50–0.66) **Infinite** | 0.80 × (0.76–0.89) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 7.91 ms (±1.60) | 0.17 ms (±0.02) | 24.5 ms (±0.86) | 12.7 ms (±0.49) | 29.0 ms (±1.40) | 3.66 × (2.83–4.53) **TanStack** | 172 × (140–203) **AG Grid** | 1.18 × (1.09–1.23) **PrimeVue** | 2.28 × (2.07–2.42) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 19130 ms (±2443) | 29421 ms (±1414) | 61329 ms (±4562) | 4776 ms (±233) | 3836 ms (±697) | 0.20 × (0.16–0.27) **Infinite** | 0.13 × (0.11–0.18) **Infinite** | 0.06 × (0.05–0.08) **Infinite** | 0.80 × (0.70–1.08) ≈ |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1341 ms (±13.7) | 376 ms (±35.0) | 870 ms (±43.7) | 57.2 ms (±2.71) | 350 ms (±18.5) | 0.26 × (0.25–0.28) **Infinite** | 0.93 × (0.78–1.01) ≈ | 0.40 × (0.37–0.44) **Infinite** | 6.12 × (5.65–6.64) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1846 ms (±61.1) | 403 ms (±32.7) | 1075 ms (±57.1) | 72.0 ms (±2.89) | 506 ms (±27.0) | 0.27 × (0.25–0.29) **Infinite** | 1.26 × (1.09–1.36) **AG Grid** | 0.47 × (0.43–0.51) **Infinite** | 7.03 × (6.53–7.46) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1341 ms (±13.7) | 376 ms (±35.0) | 870 ms (±43.7) | 57.2 ms (±2.71) | 350 ms (±18.5) | 0.26 × (0.25–0.28) **Infinite** | 0.93 × (0.78–1.01) ≈ | 0.40 × (0.37–0.44) **Infinite** | 6.12 × (5.65–6.64) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 5.96 ms (±0.51) | 5.46 ms (±8.24) | 15.4 ms (±2.30) | 8.42 ms (±0.96) | 5.56 ms (±0.23) | 0.93 × (0.87–1.11) ≈ | 1.02 × (0.23–1.11) ≈ | 0.36 × (0.29–0.42) **Infinite** | 0.66 × (0.57–0.77) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.64 ms (±0.26) | 3.94 ms (±0.56) | 9.54 ms (±0.80) | 1.79 ms (±0.13) | 28.1 ms (±3.49) | 17.1 × (13.2–21.4) **TanStack** | 7.14 × (5.46–8.91) **AG Grid** | 2.95 × (2.53–3.68) **PrimeVue** | 15.8 × (14.4–19.7) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 7605 ms (±144) | 2286 ms (±146) | 4595 ms (±159) | 426 ms (±6.09) | 1902 ms (±83.5) | 0.25 × (0.23–0.26) **Infinite** | 0.83 × (0.73–0.87) **Infinite** | 0.41 × (0.38–0.44) **Infinite** | 4.46 × (4.15–4.65) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1353 ms (±17.1) | 1211 ms (±15.0) | 0.90 × (0.87–0.91) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1610 ms (±109) | 1466 ms (±55.0) | 0.91 × (0.82–0.98) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1353 ms (±17.1) | 1211 ms (±15.0) | 0.90 × (0.87–0.91) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 3.34 ms (±0.29) | 1.46 ms (±0.07) | 0.44 × (0.40–0.51) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 16.6 ms (±2.78) | +16.6 (+14.8 to +22.0) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 6955 ms (±122) | 6580 ms (±95.4) | 0.95 × (0.91–0.96) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 851 ms (±106) | 183 ms (±43.4) | 1384 ms (±108) | 29.3 ms (±7.76) | 488 ms (±102) | 0.57 × (0.39–0.74) **Infinite** | 2.67 × (1.69–3.95) **AG Grid** | 0.35 × (0.24–0.42) **Infinite** | 16.7 × (10.8–23.1) **Element Plus** |
| Update delay, p95 (lower is better) | 556 ms (±16.8) | 275 ms (±85.3) | 1034 ms (±22.3) | 34.8 ms (±3.71) | 459 ms (±10.9) | 0.83 × (0.76–0.84) **Infinite** | 1.67 × (1.41–3.90) **AG Grid** | 0.44 × (0.42–0.46) **Infinite** | 13.2 × (12.3–15.8) **Element Plus** |
| Frames committed per second (higher is better) | 1.86 fps (±0.04) | 7.66 fps (±0.78) | 0.75 fps (±0.02) | 50.6 fps (±0.94) | 2.44 fps (±0.09) | 1.31 × (1.23–1.37) **Infinite** | 0.32 × (0.27–0.34) **AG Grid** | 3.27 × (3.07–3.42) **Infinite** | 0.05 × (0.05–0.05) **Element Plus** |
| Gap between frames, p95 (lower is better) | 911 ms (±28.6) | 203 ms (±26.2) | 2091 ms (±30.7) | 37.8 ms (±0.97) | 565 ms (±9.57) | 0.62 × (0.60–0.65) **Infinite** | 2.79 × (2.42–3.45) **AG Grid** | 0.27 × (0.26–0.28) **Infinite** | 15.0 × (14.6–15.8) **Element Plus** |
| Longest gap between frames (lower is better) | 1053 ms (±15.3) | 485 ms (±124) | 2270 ms (±31.2) | 200 ms (±4.58) | 583 ms (±11.1) | 0.55 × (0.54–0.57) **Infinite** | 1.20 × (1.10–2.55) **AG Grid** | 0.26 × (0.25–0.26) **Infinite** | 2.91 × (2.77–2.98) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4330 ms (±106) | 2512 ms (±175) | 5113 ms (±108) | 148 ms (±4.10) | 3815 ms (±93.1) | 0.88 × (0.85–0.92) **Infinite** | 1.52 × (1.43–1.73) **AG Grid** | 0.75 × (0.72–0.77) **Infinite** | 25.7 × (24.7–27.2) **Element Plus** |
| Main thread: layout (lower is better) | 8.44 ms (±0.18) | 22.1 ms (±2.41) | 9.47 ms (±0.91) | 210 ms (±5.06) | 5.68 ms (±0.12) | 0.67 × (0.65–0.69) **Infinite** | 0.26 × (0.21–0.27) **Infinite** | 0.60 × (0.52–0.64) **Infinite** | 0.03 × (0.03–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 10.6 ms (±1.00) | 0.00 ms (±0.00) | 30.9 ms (±0.82) | 52.7 ms (±2.14) | +52.7 (+48.5 to +54.0) **TanStack** | 4.98 × (4.17–5.20) **AG Grid** | +52.7 (+48.5 to +54.0) **PrimeVue** | 1.70 × (1.53–1.77) **Element Plus** |
| Main thread: all tasks (lower is better) | 4832 ms (±106) | 4162 ms (±42.6) | 5366 ms (±108) | 3701 ms (±67.6) | 4470 ms (±102) | 0.92 × (0.89–0.96) **Infinite** | 1.07 × (1.04–1.10) **AG Grid** | 0.83 × (0.80–0.86) **Infinite** | 1.21 × (1.16–1.24) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 4724 ms (±1137) | 7648 ms (±397) | 22099 ms (±1161) | 1565 ms (±237) | 1202 ms (±386) | 0.25 × (0.14–0.37) **Infinite** | 0.16 × (0.10–0.23) **Infinite** | 0.05 × (0.03–0.08) **Infinite** | 0.77 × (0.49–1.34) ≈ |
| Update delay, p95 (lower is better) | 4014 ms (±392) | 5525 ms (±302) | 13003 ms (±669) | 951 ms (±50.2) | 825 ms (±86.4) | 0.21 × (0.17–0.24) **Infinite** | 0.15 × (0.13–0.17) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.87 × (0.75–1.00) **Infinite** |
| Frames committed per second (higher is better) | 0.12 fps (±0.03) | 0.09 fps (±0.00) | 0.04 fps (±0.00) | 0.90 fps (±0.07) | 1.27 fps (±0.11) | 10.7 × (6.99–12.1) **Infinite** | 14.7 × (12.2–15.7) **Infinite** | 33.0 × (27.3–35.2) **Infinite** | 1.41 × (1.17–1.66) **Infinite** |
| Gap between frames, p95 (lower is better) | 8489 ms (±841) | 11628 ms (±397) | 26079 ms (±1161) | 1852 ms (±109) | 945 ms (±59.4) | 0.11 × (0.10–0.13) **Infinite** | 0.08 × (0.08–0.09) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.51 × (0.46–0.57) **Infinite** |
| Longest gap between frames (lower is better) | 8489 ms (±774) | 11628 ms (±397) | 26079 ms (±1161) | 2090 ms (±85.7) | 970 ms (±61.7) | 0.11 × (0.10–0.13) **Infinite** | 0.08 × (0.08–0.09) **Infinite** | 0.04 × (0.04–0.04) **Infinite** | 0.46 × (0.43–0.51) **Infinite** |
| Long tasks: total blocking time (lower is better) | 8604 ms (±1117) | 11528 ms (±397) | 25979 ms (±1161) | 5245 ms (±210) | 4733 ms (±382) | 0.55 × (0.43–0.62) **Infinite** | 0.41 × (0.38–0.46) **Infinite** | 0.18 × (0.17–0.21) **Infinite** | 0.90 × (0.83–1.04) ≈ |
| Main thread: layout (lower is better) | 3.15 ms (±0.99) | 9.34 ms (±0.73) | 11.1 ms (±0.22) | 17.9 ms (±1.15) | 15.5 ms (±3.35) | 4.94 × (3.01–7.15) **TanStack** | 1.66 × (1.44–2.41) **AG Grid** | 1.40 × (1.29–2.03) **PrimeVue** | 0.87 × (0.80–1.26) ≈ |
| Main thread: style recalc (lower is better) | 1.84 ms (±0.65) | 0.04 ms (±0.00) | 6.94 ms (±0.87) | 13.5 ms (±4.49) | 37.7 ms (±3.30) | 20.5 × (12.0–23.3) **TanStack** | 1078 × (987–1298) **AG Grid** | 5.43 × (4.30–6.17) **PrimeVue** | 2.80 × (1.62–3.18) **Element Plus** |
| Main thread: all tasks (lower is better) | 8706 ms (±1135) | 11629 ms (±397) | 26121 ms (±1162) | 5687 ms (±366) | 5185 ms (±386) | 0.60 × (0.47–0.66) **Infinite** | 0.45 × (0.41–0.49) **Infinite** | 0.20 × (0.18–0.23) **Infinite** | 0.91 × (0.83–1.07) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2441 ms (±146) | 499 ms (±101) | 1537 ms (±122) | 67.8 ms (±7.08) | 418 ms (±96.0) | 0.17 × (0.14–0.24) **Infinite** | 0.84 × (0.62–1.17) ≈ | 0.27 × (0.22–0.38) **Infinite** | 6.16 × (4.88–9.09) **Element Plus** |
| Update delay, p95 (lower is better) | 1660 ms (±43.3) | 585 ms (±11.3) | 906 ms (±20.3) | 51.1 ms (±2.02) | 393 ms (±23.5) | 0.24 × (0.23–0.27) **Infinite** | 0.67 × (0.65–0.75) **Infinite** | 0.43 × (0.42–0.49) **Infinite** | 7.68 × (7.13–8.64) **Element Plus** |
| Frames committed per second (higher is better) | 0.47 fps (±0.01) | 2.24 fps (±0.08) | 0.91 fps (±0.02) | 19.5 fps (±0.30) | 2.64 fps (±0.09) | 5.66 × (5.29–5.85) **Infinite** | 1.18 × (1.11–1.23) **Infinite** | 2.92 × (2.74–3.02) **Infinite** | 0.14 × (0.13–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 3106 ms (±67.3) | 756 ms (±14.8) | 1804 ms (±38.5) | 62.7 ms (±5.15) | 510 ms (±25.4) | 0.16 × (0.16–0.18) **Infinite** | 0.67 × (0.65–0.74) **Infinite** | 0.28 × (0.28–0.31) **Infinite** | 8.14 × (6.97–8.96) **Element Plus** |
| Longest gap between frames (lower is better) | 3252 ms (±71.3) | 797 ms (±11.3) | 2005 ms (±41.7) | 132 ms (±5.77) | 527 ms (±24.8) | 0.16 × (0.16–0.18) **Infinite** | 0.66 × (0.64–0.72) **Infinite** | 0.26 × (0.25–0.29) **Infinite** | 4.00 × (3.79–4.35) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 6220 ms (±146) | 3927 ms (±90.8) | 5216 ms (±123) | 246 ms (±26.0) | 3728 ms (±77.5) | 0.60 × (0.58–0.63) **Infinite** | 0.95 × (0.91–0.98) **Infinite** | 0.71 × (0.68–0.74) **Infinite** | 15.2 × (13.0–17.4) **Element Plus** |
| Main thread: layout (lower is better) | 3.52 ms (±0.28) | 11.6 ms (±0.32) | 17.2 ms (±3.72) | 116 ms (±2.70) | 11.3 ms (±0.62) | 3.20 × (2.89–3.74) **TanStack** | 0.97 × (0.88–1.02) ≈ | 0.65 × (0.46–0.72) **Infinite** | 0.10 × (0.09–0.10) **Infinite** |
| Main thread: style recalc (lower is better) | 1.25 ms (±0.02) | 4.91 ms (±0.17) | 10.4 ms (±0.73) | 19.8 ms (±0.65) | 59.4 ms (±2.39) | 47.4 × (45.0–49.7) **TanStack** | 12.1 × (11.2–12.8) **AG Grid** | 5.71 × (5.09–6.16) **PrimeVue** | 3.00 × (2.74–3.14) **Element Plus** |
| Main thread: all tasks (lower is better) | 6422 ms (±146) | 4484 ms (±101) | 5519 ms (±123) | 4046 ms (±6.97) | 4400 ms (±97.2) | 0.69 × (0.67–0.73) **Infinite** | 0.98 × (0.94–1.02) ≈ | 0.80 × (0.78–0.83) **Infinite** | 1.09 × (1.07–1.12) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1966 ms (±55.7) | 1472 ms (±556) | 0.75 × (0.70–1.37) ≈ |
| Update delay, p95 (lower is better) | 1530 ms (±47.2) | 1336 ms (±91.8) | 0.87 × (0.83–0.98) **Infinite** |
| Frames committed per second (higher is better) | 0.50 fps (±0.00) | 0.74 fps (±0.01) | 1.47 × (1.41–1.49) **Infinite** |
| Gap between frames, p95 (lower is better) | 2950 ms (±27.4) | 1530 ms (±79.6) | 0.52 × (0.49–0.56) **Infinite** |
| Longest gap between frames (lower is better) | 3117 ms (±30.0) | 1563 ms (±88.7) | 0.50 × (0.46–0.54) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5745 ms (±55.7) | 5223 ms (±524) | 0.91 × (0.89–1.11) ≈ |
| Main thread: layout (lower is better) | 1.76 ms (±0.14) | 1.23 ms (±0.25) | 0.70 × (0.63–1.00) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.2 ms (±7.90) | +12.2 (+11.7 to +29.8) **TanStack** |
| Main thread: all tasks (lower is better) | 5947 ms (±55.8) | 5459 ms (±659) | 0.92 × (0.90–1.17) ≈ |

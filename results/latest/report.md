# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-22T23:25:47.419Z
- TanStack Table 9.3.7 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.10 · Infinite Table 12.2.0
- 1,000,000 rows (data checksum `1000000:19e5eebe`) × 20 columns, identical data for every grid
- Chrome 136.0.7103.25 · headless · CPU throttling 1× · viewport 1400×1000
- 5 measured runs per grid per scenario (+1 warmup, discarded), interleaved, fresh browser context per run
- Linux 7.0.0-1020-azure x64 · AMD EPYC 9V74 80-Core Processor × 4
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
| Time to first rows painted (lower is better) | 291 ms (±3.61) | 2546 ms (±20.7) | 985 ms (±25.9) | 55.8 ms (±2.45) | 508 ms (±21.1) | 1.75 × (1.63–1.83) **TanStack** | 0.20 × (0.19–0.21) **Infinite** | 0.52 × (0.48–0.54) **Infinite** | 9.11 × (8.51–9.96) **Element Plus** |
| Time until settled (lower is better) | 291 ms (±3.61) | 2649 ms (±20.6) | 985 ms (±25.9) | 55.8 ms (±2.45) | 522 ms (±21.2) | 1.79 × (1.68–1.88) **TanStack** | 0.20 × (0.18–0.21) **Infinite** | 0.53 × (0.50–0.55) **Infinite** | 9.36 × (8.75–10.2) **Element Plus** |
| Main thread: layout (lower is better) | 3.88 ms (±0.08) | 6.28 ms (±0.46) | 16.2 ms (±2.41) | 4.96 ms (±0.08) | 3.86 ms (±0.52) | 1.00 × (0.96–1.28) ≈ | 0.61 × (0.54–0.79) **Infinite** | 0.24 × (0.23–0.35) **Infinite** | 0.78 × (0.75–1.00) ≈ |
| Main thread: style recalc (lower is better) | 1.65 ms (±0.29) | 12.6 ms (±0.33) | 12.7 ms (±2.74) | 3.12 ms (±0.05) | 7.87 ms (±1.13) | 4.76 × (3.47–5.94) **TanStack** | 0.62 × (0.54–0.78) **Infinite** | 0.62 × (0.53–1.06) ≈ | 2.53 × (2.15–3.15) **Element Plus** |
| Main thread: all tasks (lower is better) | 457 ms (±5.27) | 2583 ms (±22.0) | 1061 ms (±43.9) | 59.4 ms (±2.35) | 559 ms (±22.0) | 1.22 × (1.15–1.28) **TanStack** | 0.22 × (0.20–0.23) **Infinite** | 0.53 × (0.49–0.55) **Infinite** | 9.41 × (8.83–10.2) **Element Plus** |
| Memory retained by grid: total (lower is better) | 137 MB (±0.00) | 659 MB (±0.01) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.66 × (0.66–0.66) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 122 MB (±0.00) | 659 MB (±0.01) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.74 × (0.74–0.74) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.20) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.08 MB (±0.02) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.06 × (0.03–0.06) **Infinite** | 2.00 × (1.98–2.01) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1595 ms (±82.5) | 4499 ms (±171) | 12346 ms (±305) | 1071 ms (±73.2) | 2047 ms (±103) | 1.28 × (1.17–1.37) **TanStack** | 0.45 × (0.42–0.49) **Infinite** | 0.17 × (0.15–0.17) **Infinite** | 1.91 × (1.68–2.05) **Element Plus** |
| Ascending: click to settled (lower is better) | 1595 ms (±82.5) | 4499 ms (±171) | 12346 ms (±305) | 1071 ms (±73.2) | 2051 ms (±103) | 1.29 × (1.17–1.38) **TanStack** | 0.46 × (0.42–0.49) **Infinite** | 0.17 × (0.15–0.17) **Infinite** | 1.92 × (1.68–2.06) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 1659 ms (±117) | 4369 ms (±264) | 12151 ms (±567) | 1096 ms (±71.3) | 720 ms (±34.7) | 0.43 × (0.41–0.50) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.66 × (0.59–0.71) **Infinite** |
| Descending: click to settled (lower is better) | 1659 ms (±117) | 4369 ms (±264) | 12151 ms (±567) | 1096 ms (±71.3) | 720 ms (±34.7) | 0.43 × (0.41–0.50) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.66 × (0.59–0.71) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 14.3 ms (±1.11) | 176 ms (±8.05) | 1149 ms (±68.5) | 33.7 ms (±1.36) | 420 ms (±61.2) | 29.4 × (25.8–36.0) **TanStack** | 2.38 × (2.11–2.91) **AG Grid** | 0.37 × (0.31–0.45) **Infinite** | 12.5 × (10.9–15.2) **Element Plus** |
| Unsort: click to settled (lower is better) | 14.3 ms (±1.11) | 176 ms (±8.05) | 1149 ms (±68.5) | 33.7 ms (±1.36) | 680 ms (±57.3) | 47.7 × (41.9–55.9) **TanStack** | 3.86 × (3.61–4.43) **AG Grid** | 0.59 × (0.54–0.70) **Infinite** | 20.2 × (18.9–23.5) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 1883 ms (±101) | 4504 ms (±171) | 12491 ms (±331) | 1186 ms (±141) | 2086 ms (±105) | 1.11 × (0.99–1.16) ≈ | 0.46 × (0.42–0.50) **Infinite** | 0.17 × (0.15–0.18) **Infinite** | 1.76 × (1.51–2.09) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 1906 ms (±156) | 4372 ms (±264) | 12172 ms (±569) | 1170 ms (±124) | 719 ms (±36.8) | 0.38 × (0.35–0.44) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.61 × (0.54–0.71) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 16.3 ms (±0.63) | 179 ms (±8.03) | 1167 ms (±67.6) | 36.4 ms (±1.33) | 421 ms (±61.4) | 25.9 × (22.7–31.5) **TanStack** | 2.35 × (2.06–2.86) **AG Grid** | 0.36 × (0.30–0.44) **Infinite** | 11.6 × (10.1–14.1) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1066 ms (±16.3) | 4244 ms (±254) | 10312 ms (±281) | 656 ms (±19.2) | 599 ms (±27.0) | 0.56 × (0.53–0.59) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.91 × (0.85–0.96) **Infinite** |
| Ascending: click to settled (lower is better) | 1066 ms (±16.3) | 4244 ms (±254) | 10312 ms (±281) | 656 ms (±19.2) | 603 ms (±27.1) | 0.57 × (0.53–0.60) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.92 × (0.86–0.97) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 1031 ms (±67.4) | 4016 ms (±233) | 10389 ms (±368) | 758 ms (±7.38) | 555 ms (±46.6) | 0.54 × (0.50–0.64) **Infinite** | 0.14 × (0.12–0.16) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.72–0.86) **Infinite** |
| Descending: click to settled (lower is better) | 1031 ms (±67.4) | 4016 ms (±233) | 10389 ms (±368) | 758 ms (±7.38) | 555 ms (±46.6) | 0.54 × (0.50–0.64) **Infinite** | 0.14 × (0.12–0.16) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.72–0.86) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 13.9 ms (±5.80) | 172 ms (±7.27) | 1099 ms (±31.6) | 33.2 ms (±1.12) | 448 ms (±61.6) | 32.1 × (16.8–37.8) **TanStack** | 2.61 × (2.10–3.01) **AG Grid** | 0.41 × (0.33–0.47) **Infinite** | 13.5 × (10.9–15.6) **Element Plus** |
| Unsort: click to settled (lower is better) | 13.9 ms (±5.80) | 172 ms (±7.27) | 1099 ms (±31.6) | 33.2 ms (±1.12) | 730 ms (±61.3) | 52.3 × (27.4–58.2) **TanStack** | 4.25 × (3.77–4.75) **AG Grid** | 0.66 × (0.59–0.73) **Infinite** | 22.0 × (19.5–24.0) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 1068 ms (±16.3) | 4249 ms (±254) | 10335 ms (±276) | 777 ms (±93.3) | 641 ms (±27.8) | 0.60 × (0.56–0.63) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.82 × (0.71–0.99) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 1193 ms (±52.8) | 4019 ms (±233) | 10416 ms (±368) | 854 ms (±84.3) | 551 ms (±46.5) | 0.46 × (0.42–0.54) **Infinite** | 0.14 × (0.12–0.16) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.65 × (0.56–0.76) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 15.6 ms (±5.22) | 175 ms (±7.33) | 1118 ms (±32.5) | 35.5 ms (±1.44) | 448 ms (±60.7) | 28.7 × (16.5–33.2) **TanStack** | 2.56 × (2.07–2.95) **AG Grid** | 0.40 × (0.32–0.46) **Infinite** | 12.6 × (10.2–14.5) **Element Plus** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 14.0 ms (±0.53) | 29.7 ms (±0.52) | 317 ms (±3.60) | 39.5 ms (±0.75) | 37.9 ms (±1.03) | 2.70 × (2.57–2.88) **TanStack** | 1.28 × (1.23–1.32) **AG Grid** | 0.12 × (0.11–0.12) **Infinite** | 0.96 × (0.92–1.00) ≈ |
| Jump to rows painted (worst jump) (lower is better) | 33.9 ms (±1.67) | 67.8 ms (±4.63) | 476 ms (±6.15) | 65.1 ms (±5.10) | 62.6 ms (±2.06) | 1.85 × (1.75–2.06) **TanStack** | 0.92 × (0.86–1.05) ≈ | 0.13 × (0.12–0.14) **Infinite** | 0.96 × (0.89–1.08) ≈ |
| Jump to settled (median of jumps) (lower is better) | 14.0 ms (±0.53) | 29.7 ms (±0.52) | 317 ms (±3.60) | 39.5 ms (±0.75) | 37.9 ms (±1.03) | 2.70 × (2.57–2.88) **TanStack** | 1.28 × (1.23–1.32) **AG Grid** | 0.12 × (0.11–0.12) **Infinite** | 0.96 × (0.92–1.00) ≈ |
| Main thread, all tasks (all jumps) (lower is better) | 335 ms (±6.77) | 366 ms (±6.15) | 3594 ms (±21.0) | 512 ms (±10.2) | 544 ms (±10.4) | 1.63 × (1.56–1.65) **TanStack** | 1.49 × (1.43–1.51) **AG Grid** | 0.15 × (0.15–0.15) **Infinite** | 1.06 × (1.02–1.08) **Element Plus** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 56.5 % (±20.3) | 50.6 % (±6.59) | 11.2 % (±0.02) | 49.4 % (±0.06) | 80.3 % (±4.03) | 1.42 × (0.80–1.60) ≈ | 1.59 × (1.25–1.68) **Infinite** | 7.19 × (6.70–7.62) **Infinite** | 1.62 × (1.51–1.72) **Infinite** |
| Frames presented without main-thread update (lower is better) | 43.2 % (±20.1) | 48.2 % (±7.08) | 79.5 % (±0.17) | 48.9 % (±0.06) | 19.7 % (±4.23) | -23.4 (-29.6 to +19.7) ≈ | 0.41 × (0.30–0.63) **Infinite** | 0.25 × (0.18–0.32) **Infinite** | 0.40 × (0.29–0.52) **Infinite** |
| Frames dropped (lower is better) | 0.31 % (±0.20) | 2.30 % (±0.88) | 9.30 % (±0.19) | 1.67 % (±0.13) | 0.00 % (±0.27) | -0.31 (-0.55 to +0.30) ≈ | 0.00 × (0.00–0.26) **Infinite** | 0.00 × (0.00–0.07) **Infinite** | 0.00 × (0.00–0.36) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.15) | 58.1 fps (±0.84) | 5.22 fps (±0.12) | 58.4 fps (±0.15) | 41.9 fps (±4.44) | 0.70 × (0.61–0.81) **TanStack** | 0.72 × (0.63–0.83) **AG Grid** | 8.04 × (7.05–9.27) **Infinite** | 0.72 × (0.63–0.83) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.8 ms (±0.00) | 377 ms (±27.9) | 16.8 ms (±0.00) | 50.0 ms (±3.37) | 2.98 × (2.53–2.99) **TanStack** | 2.98 × (2.53–2.98) **AG Grid** | 0.13 × (0.11–0.14) **Infinite** | 2.98 × (2.53–2.98) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.38) | 66.7 ms (±18.3) | 433 ms (±0.08) | 33.4 ms (±0.00) | 133 ms (±7.47) | 7.94 × (4.01–7.94) **TanStack** | 2.00 × (1.60–4.01) **AG Grid** | 0.31 × (0.27–0.31) **Infinite** | 3.99 × (3.49–3.99) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.24) | 1.67 % (±0.41) | 55.6 % (±1.31) | 2.75 % (±0.25) | 26.9 % (±12.6) | +26.9 (+12.0 to +45.6) **TanStack** | 16.2 × (7.20–27.4) **AG Grid** | 0.48 × (0.22–0.82) **Infinite** | 9.80 × (4.37–16.6) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 23.9 ms (±15.3) | 2637 ms (±134) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | -23.9 (-37.1 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 91.0 ms (±3.02) | 407 ms (±13.9) | 99.8 ms (±8.12) | 133 ms (±3.33) | 76.0 ms (±1.06) | 0.84 × (0.80–0.87) **Infinite** | 0.19 × (0.18–0.20) **Infinite** | 0.76 × (0.67–0.84) **Infinite** | 0.57 × (0.55–0.58) **Infinite** |
| Main thread: style recalc (lower is better) | 46.8 ms (±1.64) | 136 ms (±11.4) | 61.0 ms (±1.68) | 132 ms (±3.70) | 232 ms (±4.93) | 4.95 × (4.68–5.16) **TanStack** | 1.70 × (1.57–1.97) **AG Grid** | 3.80 × (3.69–4.01) **PrimeVue** | 1.75 × (1.67–1.80) **Element Plus** |
| Main thread: all tasks (lower is better) | 1031 ms (±41.6) | 1646 ms (±70.3) | 3284 ms (±15.6) | 2650 ms (±12.4) | 1878 ms (±30.0) | 1.82 × (1.74–1.93) **TanStack** | 1.14 × (1.09–1.23) **AG Grid** | 0.57 × (0.56–0.58) **Infinite** | 0.71 × (0.70–0.72) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.3 % (±2.29) | 88.8 % (±9.65) | 96.7 % (±0.02) | 80.1 % (±5.23) | 85.5 % (±6.63) | 1.07 × (1.00–1.20) **Infinite** | 0.96 × (0.84–1.11) ≈ | 0.88 × (0.83–1.00) **PrimeVue** | 1.07 × (1.01–1.29) **Infinite** |
| Frames presented without main-thread update (lower is better) | 19.0 % (±2.31) | 9.60 % (±9.03) | 3.31 % (±0.02) | 19.0 % (±5.22) | 14.5 % (±6.62) | 0.76 × (0.18–0.96) **Infinite** | +4.85 (-8.34 to +15.8) ≈ | 4.37 × (1.05–5.55) **PrimeVue** | 0.76 × (0.18–0.96) **Infinite** |
| Frames dropped (lower is better) | 0.70 % (±0.02) | 0.79 % (±0.75) | 0.00 % (±0.00) | 1.23 % (±0.28) | 0.00 % (±0.68) | 0.00 × (0.00–1.92) ≈ | -0.79 (-1.60 to +1.11) ≈ | 0.00 (0.00 to +1.35) ≈ | 0.00 × (0.00–1.18) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.26) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.01) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.7 ms (±0.00) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 1.01 × (0.99–1.01) ≈ | 1.01 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.00 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.04) | 16.8 ms (±0.00) | 16.8 ms (±9.06) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (0.50–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.43) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (-0.79 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 54.8 ms (±1.71) | 85.6 ms (±8.38) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 23.8 ms (±1.32) | 0.43 × (0.40–0.46) **Infinite** | 0.28 × (0.25–0.32) **Infinite** | +23.8 (+21.8 to +25.2) **PrimeVue** | +23.8 (+21.8 to +25.2) **Element Plus** |
| Main thread: style recalc (lower is better) | 16.1 ms (±0.81) | 37.7 ms (±2.82) | 0.00 ms (±0.00) | 10.6 ms (±0.46) | 31.3 ms (±3.14) | 1.94 × (1.72–2.26) **TanStack** | 0.83 × (0.72–0.97) **Infinite** | +31.3 (+27.7 to +36.4) **PrimeVue** | 2.94 × (2.61–3.43) **Element Plus** |
| Main thread: all tasks (lower is better) | 575 ms (±18.2) | 530 ms (±20.7) | 41.6 ms (±3.18) | 1251 ms (±49.3) | 526 ms (±36.2) | 0.91 × (0.79–0.97) **Infinite** | 0.99 × (0.86–1.06) ≈ | 12.6 × (10.9–14.2) **PrimeVue** | 0.42 × (0.36–0.44) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.03 % (±0.71) | 1.69 % (±0.78) | 0.00 % (±0.00) | 1.54 % (±0.71) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 10.1 % (±3.57) | 8.47 % (±3.91) | 0.00 % (±0.00) | 7.69 % (±3.57) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 9.23 % (±3.82) | 17.0 % (±3.85) | 94.6 % (±0.04) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 2.73 % (±1.00) | 11.2 % (±1.73) | 90.2 % (±0.07) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 11.0 rows (±3.91) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 64.0 (±1.30) | 49.0 (±2.28) | 74.0 (±0.55) | 46.0 (±2.86) | 69.0 (±1.58) | 1.08 × (1.03–1.11) **Infinite** | 1.41 × (1.35–1.53) **Infinite** | 0.93 × (0.91–0.96) **PrimeVue** | 1.50 × (1.38–1.61) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 256 ms (±6.15) | 83.8 ms (±8.07) | 834 ms (±13.1) | 22.8 ms (±1.88) | 348 ms (±25.7) | 1.36 × (1.20–1.46) **TanStack** | 4.16 × (3.38–4.62) **AG Grid** | 0.42 × (0.37–0.44) **Infinite** | 15.3 × (12.5–16.5) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 429 ms (±7.97) | 102 ms (±7.48) | 994 ms (±47.2) | 35.6 ms (±4.70) | 453 ms (±53.2) | 1.06 × (1.00–1.30) **TanStack** | 4.42 × (3.93–5.45) **AG Grid** | 0.46 × (0.42–0.56) **Infinite** | 12.7 × (10.4–16.0) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 256 ms (±6.15) | 83.8 ms (±8.07) | 834 ms (±13.1) | 22.8 ms (±1.88) | 348 ms (±25.7) | 1.36 × (1.20–1.46) **TanStack** | 4.16 × (3.38–4.62) **AG Grid** | 0.42 × (0.37–0.44) **Infinite** | 15.3 × (12.5–16.5) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.27 ms (±0.24) | 3.14 ms (±0.21) | 10.5 ms (±0.51) | 6.94 ms (±2.19) | 2.43 ms (±2.21) | 0.57 × (0.53–1.71) ≈ | 0.77 × (0.69–2.33) ≈ | 0.23 × (0.21–0.69) **Infinite** | 0.35 × (0.22–1.05) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.42 ms (±0.11) | 0.00 ms (±0.00) | 1.18 ms (±2.04) | 21.4 ms (±9.09) | +21.4 (+19.4 to +41.1) **TanStack** | 15.1 × (13.3–29.0) **AG Grid** | +21.4 (+19.4 to +41.1) **PrimeVue** | 18.2 × (3.90–34.9) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 1444 ms (±9.16) | 430 ms (±39.0) | 4268 ms (±84.8) | 209 ms (±5.72) | 1861 ms (±133) | 1.29 × (1.22–1.42) **TanStack** | 4.32 × (3.73–4.86) **AG Grid** | 0.44 × (0.40–0.48) **Infinite** | 8.91 × (8.20–9.82) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1259 ms (±35.0) | 5017 ms (±258) | 10459 ms (±582) | 724 ms (±38.1) | 530 ms (±21.0) | 0.42 × (0.40–0.45) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.67–0.78) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1529 ms (±124) | 5224 ms (±288) | 10548 ms (±666) | 783 ms (±29.8) | 658 ms (±18.0) | 0.43 × (0.36–0.45) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.84 × (0.81–0.90) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1259 ms (±35.0) | 5017 ms (±258) | 10459 ms (±582) | 724 ms (±38.1) | 530 ms (±21.0) | 0.42 × (0.40–0.45) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.67–0.78) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 7.70 ms (±0.32) | 16.5 ms (±6.44) | 17.2 ms (±0.67) | 11.5 ms (±0.14) | 9.62 ms (±0.06) | 1.25 × (1.22–1.34) **TanStack** | 0.58 × (0.32–0.63) **Infinite** | 0.56 × (0.53–0.58) **Infinite** | 0.83 × (0.82–0.85) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 6.16 ms (±0.53) | 0.12 ms (±0.01) | 20.4 ms (±2.87) | 9.91 ms (±0.64) | 21.7 ms (±0.31) | 3.52 × (3.19–3.96) **TanStack** | 176 × (167–192) **AG Grid** | 1.06 × (0.86–1.21) ≈ | 2.19 × (2.06–2.45) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6529 ms (±231) | 25748 ms (±1402) | 52378 ms (±3008) | 3927 ms (±193) | 2792 ms (±201) | 0.43 × (0.40–0.48) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.71 × (0.67–0.80) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 372 ms (±7.03) | 289 ms (±48.7) | 634 ms (±20.3) | 40.7 ms (±1.29) | 274 ms (±6.79) | 0.74 × (0.71–0.76) **Infinite** | 0.95 × (0.70–0.98) **Infinite** | 0.43 × (0.41–0.45) **Infinite** | 6.73 × (6.55–7.08) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 540 ms (±3.41) | 327 ms (±48.6) | 785 ms (±14.2) | 49.6 ms (±2.62) | 412 ms (±31.5) | 0.76 × (0.69–0.83) **Infinite** | 1.26 × (1.02–1.52) **AG Grid** | 0.53 × (0.48–0.58) **Infinite** | 8.31 × (7.48–9.05) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 372 ms (±7.03) | 289 ms (±48.7) | 634 ms (±20.3) | 40.7 ms (±1.29) | 274 ms (±6.79) | 0.74 × (0.71–0.76) **Infinite** | 0.95 × (0.70–0.98) **Infinite** | 0.43 × (0.41–0.45) **Infinite** | 6.73 × (6.55–7.08) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.00 ms (±0.33) | 4.34 ms (±0.39) | 12.5 ms (±0.98) | 6.33 ms (±0.26) | 4.27 ms (±0.16) | 1.07 × (0.91–1.15) ≈ | 0.98 × (0.87–1.11) ≈ | 0.34 × (0.33–0.41) **Infinite** | 0.67 × (0.64–0.74) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.23 ms (±0.10) | 3.31 ms (±0.23) | 7.59 ms (±0.28) | 1.44 ms (±0.09) | 20.9 ms (±1.16) | 17.0 × (14.7–18.3) **TanStack** | 6.30 × (5.71–7.15) **AG Grid** | 2.75 × (2.52–2.93) **PrimeVue** | 14.5 × (12.8–16.0) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2050 ms (±27.4) | 1810 ms (±232) | 3301 ms (±89.4) | 307 ms (±3.89) | 1590 ms (±82.4) | 0.78 × (0.69–0.80) **Infinite** | 0.88 × (0.70–0.93) **Infinite** | 0.48 × (0.43–0.49) **Infinite** | 5.18 × (4.65–5.32) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 816 ms (±6.82) | 961 ms (±17.0) | 1.18 × (1.15–1.20) **TanStack** |
| Update to rows painted (worst update) (lower is better) | 1026 ms (±16.6) | 1217 ms (±73.2) | 1.19 × (1.11–1.29) **TanStack** |
| Update to settled (median of updates) (lower is better) | 816 ms (±6.82) | 961 ms (±17.0) | 1.18 × (1.15–1.20) **TanStack** |
| Main thread: layout (all updates) (lower is better) | 2.23 ms (±0.12) | 1.20 ms (±0.03) | 0.54 × (0.51–0.60) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 11.8 ms (±0.46) | +11.8 (+11.6 to +12.7) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 4293 ms (±31.1) | 5176 ms (±109) | 1.21 × (1.19–1.26) **TanStack** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 338 ms (±47.3) | 131 ms (±28.1) | 1463 ms (±324) | 27.7 ms (±8.60) | 369 ms (±66.7) | 1.09 × (0.95–1.49) ≈ | 2.82 × (2.17–4.36) **AG Grid** | 0.25 × (0.23–0.49) **Infinite** | 13.3 × (9.98–27.8) **Element Plus** |
| Update delay, p95 (lower is better) | 327 ms (±15.4) | 99.6 ms (±9.20) | 769 ms (±64.1) | 18.9 ms (±0.91) | 339 ms (±15.6) | 1.04 × (0.97–1.14) ≈ | 3.40 × (3.26–4.20) **AG Grid** | 0.44 × (0.38–0.48) **Infinite** | 17.9 × (17.5–20.4) **Element Plus** |
| Frames committed per second (higher is better) | 3.47 fps (±0.04) | 10.9 fps (±0.70) | 1.04 fps (±0.08) | 56.1 fps (±0.15) | 3.17 fps (±0.09) | 0.91 × (0.87–0.94) **TanStack** | 0.29 × (0.26–0.30) **AG Grid** | 3.05 × (2.84–3.52) **Infinite** | 0.06 × (0.05–0.06) **Element Plus** |
| Gap between frames, p95 (lower is better) | 508 ms (±15.9) | 154 ms (±12.5) | 1547 ms (±134) | 30.7 ms (±0.57) | 444 ms (±20.3) | 0.87 × (0.83–0.94) **Infinite** | 2.87 × (2.63–3.30) **AG Grid** | 0.29 × (0.25–0.32) **Infinite** | 14.5 × (13.7–15.6) **Element Plus** |
| Longest gap between frames (lower is better) | 652 ms (±17.7) | 211 ms (±24.9) | 1737 ms (±130) | 157 ms (±2.06) | 452 ms (±31.1) | 0.69 × (0.65–0.78) **Infinite** | 2.14 × (1.88–2.62) **AG Grid** | 0.26 × (0.23–0.29) **Infinite** | 2.88 × (2.74–3.23) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 3516 ms (±47.3) | 1805 ms (±153) | 5093 ms (±310) | 103 ms (±1.15) | 3577 ms (±56.7) | 1.02 × (1.00–1.05) ≈ | 1.98 × (1.86–2.33) **AG Grid** | 0.70 × (0.68–0.79) **Infinite** | 34.6 × (34.0–35.6) **Element Plus** |
| Main thread: layout (lower is better) | 10.9 ms (±0.22) | 26.1 ms (±1.64) | 10.4 ms (±1.13) | 176 ms (±7.45) | 5.84 ms (±0.24) | 0.54 × (0.49–0.54) **Infinite** | 0.22 × (0.20–0.24) **Infinite** | 0.56 × (0.46–0.62) **Infinite** | 0.03 × (0.03–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.0 ms (±0.55) | 0.00 ms (±0.00) | 28.7 ms (±2.04) | 49.8 ms (±2.01) | +49.8 (+46.4 to +52.0) **TanStack** | 4.14 × (3.81–4.36) **AG Grid** | +49.8 (+46.4 to +52.0) **PrimeVue** | 1.74 × (1.50–1.81) **Element Plus** |
| Main thread: all tasks (lower is better) | 4319 ms (±61.3) | 4110 ms (±28.2) | 5444 ms (±321) | 2941 ms (±55.8) | 4498 ms (±115) | 1.04 × (1.00–1.07) **TanStack** | 1.09 × (1.05–1.13) **AG Grid** | 0.83 × (0.79–0.93) **Infinite** | 1.53 × (1.46–1.58) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1386 ms (±483) | 5628 ms (±421) | 16214 ms (±1557) | 1149 ms (±159) | 768 ms (±416) | 0.55 × (0.32–1.21) ≈ | 0.14 × (0.12–0.30) **Infinite** | 0.05 × (0.04–0.10) **Infinite** | 0.67 × (0.59–1.46) ≈ |
| Update delay, p95 (lower is better) | 1302 ms (±93.5) | 4400 ms (±288) | 9589 ms (±1038) | 731 ms (±39.3) | 599 ms (±40.0) | 0.46 × (0.40–0.50) **Infinite** | 0.14 × (0.12–0.15) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.82 × (0.71–0.89) **Infinite** |
| Frames committed per second (higher is better) | 0.57 fps (±0.03) | 0.10 fps (±0.00) | 0.05 fps (±0.00) | 1.14 fps (±0.08) | 1.72 fps (±0.19) | 3.02 × (2.48–3.39) **Infinite** | 16.5 × (13.6–19.1) **Infinite** | 34.7 × (28.6–39.9) **Infinite** | 1.50 × (1.24–1.84) **Infinite** |
| Gap between frames, p95 (lower is better) | 2588 ms (±124) | 9608 ms (±421) | 20194 ms (±1557) | 1451 ms (±91.6) | 723 ms (±94.0) | 0.28 × (0.25–0.35) **Infinite** | 0.08 × (0.07–0.09) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.50 × (0.43–0.62) **Infinite** |
| Longest gap between frames (lower is better) | 2734 ms (±117) | 9608 ms (±421) | 20194 ms (±1557) | 1690 ms (±80.3) | 750 ms (±124) | 0.27 × (0.24–0.36) **Infinite** | 0.08 × (0.07–0.10) **Infinite** | 0.04 × (0.03–0.05) **Infinite** | 0.44 × (0.39–0.59) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5166 ms (±460) | 9508 ms (±421) | 20094 ms (±1557) | 4778 ms (±134) | 4224 ms (±415) | 0.82 × (0.69–0.99) **Infinite** | 0.44 × (0.42–0.54) **Infinite** | 0.21 × (0.18–0.26) **Infinite** | 0.88 × (0.86–1.07) ≈ |
| Main thread: layout (lower is better) | 6.20 ms (±0.51) | 7.20 ms (±0.56) | 8.53 ms (±0.30) | 17.3 ms (±1.55) | 15.6 ms (±2.31) | 2.51 × (2.07–3.26) **TanStack** | 2.16 × (1.87–2.81) **AG Grid** | 1.82 × (1.69–2.37) **PrimeVue** | 0.90 × (0.83–1.17) ≈ |
| Main thread: style recalc (lower is better) | 3.93 ms (±0.38) | 0.02 ms (±0.00) | 5.44 ms (±0.56) | 13.1 ms (±1.24) | 35.9 ms (±7.80) | 9.11 × (7.65–13.3) **TanStack** | 1630 × (1236–2376) **AG Grid** | 6.59 × (5.45–9.61) **PrimeVue** | 2.74 × (2.36–4.00) **Element Plus** |
| Main thread: all tasks (lower is better) | 5367 ms (±483) | 9609 ms (±422) | 20217 ms (±1555) | 5172 ms (±157) | 4749 ms (±416) | 0.88 × (0.74–1.05) ≈ | 0.49 × (0.47–0.59) **Infinite** | 0.23 × (0.20–0.28) **Infinite** | 0.92 × (0.88–1.09) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 575 ms (±40.9) | 442 ms (±55.4) | 933 ms (±166) | 67.0 ms (±13.5) | 413 ms (±57.8) | 0.72 × (0.57–0.84) **Infinite** | 0.93 × (0.74–1.15) ≈ | 0.44 × (0.33–0.51) **Infinite** | 6.17 × (4.62–7.90) **Element Plus** |
| Update delay, p95 (lower is better) | 464 ms (±15.7) | 377 ms (±62.8) | 669 ms (±25.4) | 35.6 ms (±0.76) | 300 ms (±13.5) | 0.65 × (0.60–0.69) **Infinite** | 0.80 × (0.64–0.98) **Infinite** | 0.45 × (0.43–0.49) **Infinite** | 8.42 × (8.00–9.04) **Element Plus** |
| Frames committed per second (higher is better) | 2.20 fps (±0.02) | 3.15 fps (±0.07) | 1.22 fps (±0.05) | 27.7 fps (±0.24) | 3.60 fps (±0.12) | 1.64 × (1.54–1.67) **Infinite** | 1.14 × (1.07–1.20) **Infinite** | 2.94 × (2.69–2.99) **Infinite** | 0.13 × (0.12–0.13) **Element Plus** |
| Gap between frames, p95 (lower is better) | 784 ms (±11.9) | 553 ms (±32.3) | 1322 ms (±59.2) | 45.3 ms (±1.98) | 402 ms (±14.7) | 0.51 × (0.50–0.54) **Infinite** | 0.73 × (0.67–0.80) **Infinite** | 0.30 × (0.29–0.34) **Infinite** | 8.87 × (8.51–9.70) **Element Plus** |
| Longest gap between frames (lower is better) | 926 ms (±7.36) | 590 ms (±56.7) | 1528 ms (±47.9) | 93.3 ms (±3.46) | 410 ms (±12.4) | 0.44 × (0.42–0.46) **Infinite** | 0.70 × (0.61–0.77) **Infinite** | 0.27 × (0.26–0.29) **Infinite** | 4.40 × (4.20–4.76) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4004 ms (±40.8) | 3670 ms (±38.6) | 4562 ms (±145) | 41.9 ms (±4.84) | 3471 ms (±57.3) | 0.87 × (0.85–0.89) **Infinite** | 0.95 × (0.93–0.98) **Infinite** | 0.76 × (0.72–0.79) **Infinite** | 82.8 × (75.8–99.7) **Element Plus** |
| Main thread: layout (lower is better) | 7.80 ms (±0.24) | 11.7 ms (±1.42) | 18.2 ms (±3.15) | 121 ms (±2.82) | 11.0 ms (±0.33) | 1.41 × (1.34–1.48) **TanStack** | 0.94 × (0.75–1.00) ≈ | 0.60 × (0.45–0.66) **Infinite** | 0.09 × (0.09–0.09) **Infinite** |
| Main thread: style recalc (lower is better) | 1.72 ms (±0.13) | 5.12 ms (±0.27) | 9.66 ms (±0.87) | 20.9 ms (±1.52) | 58.3 ms (±1.69) | 33.9 × (29.5–35.4) **TanStack** | 11.4 × (10.6–12.7) **AG Grid** | 6.03 × (5.55–7.00) **PrimeVue** | 2.78 × (2.43–2.95) **Element Plus** |
| Main thread: all tasks (lower is better) | 4579 ms (±50.3) | 4423 ms (±54.7) | 4914 ms (±166) | 4045 ms (±13.4) | 4394 ms (±57.9) | 0.96 × (0.94–0.98) **Infinite** | 0.99 × (0.97–1.01) ≈ | 0.89 × (0.84–0.92) **Infinite** | 1.09 × (1.06–1.10) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1208 ms (±45.4) | 1290 ms (±247) | 1.07 × (0.96–1.47) ≈ |
| Update delay, p95 (lower is better) | 834 ms (±8.42) | 1003 ms (±64.8) | 1.20 × (1.17–1.35) **TanStack** |
| Frames committed per second (higher is better) | 0.96 fps (±0.01) | 0.95 fps (±0.04) | 0.98 × (0.90–1.01) ≈ |
| Gap between frames, p95 (lower is better) | 1653 ms (±21.3) | 1177 ms (±50.6) | 0.71 × (0.69–0.76) **Infinite** |
| Longest gap between frames (lower is better) | 1858 ms (±25.7) | 1209 ms (±40.3) | 0.65 × (0.63–0.69) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4888 ms (±45.4) | 4995 ms (±246) | 1.02 × (0.99–1.12) ≈ |
| Main thread: layout (lower is better) | 2.02 ms (±0.04) | 1.16 ms (±0.07) | 0.57 × (0.56–0.65) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.1 ms (±0.38) | +11.1 (+10.7 to +11.7) **TanStack** |
| Main thread: all tasks (lower is better) | 5189 ms (±45.4) | 5484 ms (±300) | 1.06 × (1.02–1.17) **TanStack** |

# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-25T06:38:08.583Z
- TanStack Table 9.3.8 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.10 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 256 ms (±2.90) | 2566 ms (±8.63) | 1004 ms (±30.5) | 51.8 ms (±1.62) | 532 ms (±55.3) | 2.08 × (1.96–2.47) **TanStack** | 0.21 × (0.20–0.25) **Infinite** | 0.53 × (0.49–0.63) **Infinite** | 10.3 × (9.61–12.2) **Element Plus** |
| Time until settled (lower is better) | 256 ms (±2.90) | 2670 ms (±8.79) | 1004 ms (±30.5) | 51.8 ms (±1.62) | 545 ms (±55.8) | 2.13 × (2.01–2.53) **TanStack** | 0.20 × (0.19–0.24) **Infinite** | 0.54 × (0.50–0.65) **Infinite** | 10.5 × (9.87–12.5) **Element Plus** |
| Main thread: layout (lower is better) | 3.88 ms (±0.07) | 6.43 ms (±0.19) | 11.2 ms (±3.34) | 5.08 ms (±0.14) | 3.94 ms (±0.20) | 1.02 × (0.96–1.10) ≈ | 0.61 × (0.58–0.66) **Infinite** | 0.35 × (0.23–0.38) **Infinite** | 0.78 × (0.73–0.84) **Infinite** |
| Main thread: style recalc (lower is better) | 1.70 ms (±0.07) | 13.4 ms (±0.63) | 7.58 ms (±2.97) | 3.24 ms (±0.08) | 9.21 ms (±0.94) | 5.42 × (4.62–6.02) **TanStack** | 0.69 × (0.56–0.75) **Infinite** | 1.21 × (0.62–1.31) ≈ | 2.84 × (2.44–3.15) **Element Plus** |
| Main thread: all tasks (lower is better) | 423 ms (±2.89) | 2608 ms (±11.8) | 1092 ms (±46.8) | 55.5 ms (±1.11) | 581 ms (±55.1) | 1.38 × (1.30–1.61) **TanStack** | 0.22 × (0.21–0.26) **Infinite** | 0.53 × (0.50–0.62) **Infinite** | 10.5 × (9.95–12.3) **Element Plus** |
| Memory retained by grid: total (lower is better) | 137 MB (±0.00) | 659 MB (±0.00) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.66 × (0.66–0.66) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 122 MB (±0.00) | 659 MB (±0.00) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.74 × (0.74–0.74) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.21) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.13 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.03 × (0.03–0.06) **Infinite** | 2.00 × (1.98–2.00) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1540 ms (±139) | 4778 ms (±173) | 12682 ms (±280) | 1201 ms (±66.5) | 2085 ms (±55.0) | 1.35 × (1.17–1.42) **TanStack** | 0.44 × (0.42–0.47) **Infinite** | 0.16 × (0.16–0.17) **Infinite** | 1.74 × (1.70–1.97) **Element Plus** |
| Ascending: click to settled (lower is better) | 1540 ms (±139) | 4778 ms (±173) | 12682 ms (±280) | 1201 ms (±66.5) | 2088 ms (±55.8) | 1.36 × (1.17–1.43) **TanStack** | 0.44 × (0.42–0.47) **Infinite** | 0.16 × (0.16–0.17) **Infinite** | 1.74 × (1.70–1.98) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 1760 ms (±128) | 4573 ms (±183) | 12910 ms (±382) | 1213 ms (±72.4) | 765 ms (±61.9) | 0.43 × (0.40–0.53) **Infinite** | 0.17 × (0.15–0.19) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.63 × (0.58–0.71) **Infinite** |
| Descending: click to settled (lower is better) | 1760 ms (±128) | 4573 ms (±183) | 12910 ms (±382) | 1213 ms (±72.4) | 765 ms (±61.9) | 0.43 × (0.40–0.53) **Infinite** | 0.17 × (0.15–0.19) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.63 × (0.58–0.71) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 13.9 ms (±1.09) | 183 ms (±11.7) | 1155 ms (±18.4) | 33.6 ms (±1.15) | 509 ms (±79.2) | 36.6 × (27.1–41.7) **TanStack** | 2.78 × (2.06–3.17) **AG Grid** | 0.44 × (0.33–0.50) **Infinite** | 15.1 × (11.2–17.3) **Element Plus** |
| Unsort: click to settled (lower is better) | 13.9 ms (±1.09) | 183 ms (±11.7) | 1155 ms (±18.4) | 33.6 ms (±1.15) | 779 ms (±79.4) | 55.9 × (46.4–61.7) **TanStack** | 4.25 × (3.53–4.66) **AG Grid** | 0.67 × (0.57–0.74) **Infinite** | 23.2 × (19.2–25.2) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 1830 ms (±132) | 4784 ms (±171) | 12705 ms (±280) | 1299 ms (±78.6) | 2124 ms (±57.8) | 1.16 × (1.03–1.23) **TanStack** | 0.44 × (0.43–0.47) **Infinite** | 0.17 × (0.16–0.18) **Infinite** | 1.63 × (1.61–1.87) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 2001 ms (±89.2) | 4577 ms (±183) | 12931 ms (±382) | 1313 ms (±73.1) | 760 ms (±63.7) | 0.38 × (0.34–0.43) **Infinite** | 0.17 × (0.15–0.19) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.58 × (0.53–0.66) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 16.1 ms (±0.85) | 185 ms (±11.5) | 1173 ms (±18.0) | 36.6 ms (±0.79) | 515 ms (±80.8) | 31.9 × (23.4–36.1) **TanStack** | 2.78 × (2.04–3.15) **AG Grid** | 0.44 × (0.33–0.50) **Infinite** | 14.1 × (10.3–15.9) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1065 ms (±16.2) | 4162 ms (±153) | 10379 ms (±353) | 684 ms (±19.6) | 611 ms (±23.8) | 0.57 × (0.56–0.62) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.89 × (0.86–0.97) **Infinite** |
| Ascending: click to settled (lower is better) | 1065 ms (±16.2) | 4162 ms (±153) | 10379 ms (±353) | 684 ms (±19.6) | 614 ms (±24.0) | 0.58 × (0.57–0.62) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.90 × (0.87–0.97) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 1128 ms (±76.7) | 4428 ms (±58.8) | 10426 ms (±250) | 804 ms (±10.9) | 623 ms (±45.6) | 0.55 × (0.50–0.65) **Infinite** | 0.14 × (0.13–0.16) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.77 × (0.71–0.86) **Infinite** |
| Descending: click to settled (lower is better) | 1128 ms (±76.7) | 4428 ms (±58.8) | 10426 ms (±250) | 804 ms (±10.9) | 623 ms (±45.6) | 0.55 × (0.50–0.65) **Infinite** | 0.14 × (0.13–0.16) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.77 × (0.71–0.86) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 13.7 ms (±2.89) | 180 ms (±4.83) | 1107 ms (±18.0) | 34.5 ms (±3.24) | 477 ms (±48.2) | 34.8 × (23.7–36.8) **TanStack** | 2.65 × (2.13–2.86) **AG Grid** | 0.43 × (0.35–0.46) **Infinite** | 13.8 × (11.1–15.4) **Element Plus** |
| Unsort: click to settled (lower is better) | 13.7 ms (±2.89) | 180 ms (±4.83) | 1107 ms (±18.0) | 34.5 ms (±3.24) | 747 ms (±52.5) | 54.6 × (37.2–57.0) **TanStack** | 4.15 × (3.59–4.39) **AG Grid** | 0.67 × (0.58–0.70) **Infinite** | 21.7 × (18.7–23.9) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 1070 ms (±16.8) | 4167 ms (±153) | 10409 ms (±352) | 780 ms (±30.0) | 651 ms (±27.1) | 0.61 × (0.60–0.66) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.83 × (0.79–0.90) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 1222 ms (±7.81) | 4431 ms (±58.9) | 10454 ms (±251) | 902 ms (±16.3) | 620 ms (±47.7) | 0.51 × (0.46–0.57) **Infinite** | 0.14 × (0.13–0.16) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.69 × (0.62–0.77) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 15.9 ms (±2.84) | 183 ms (±4.92) | 1126 ms (±17.9) | 37.1 ms (±3.37) | 478 ms (±49.1) | 30.1 × (21.7–32.0) **TanStack** | 2.61 × (2.09–2.81) **AG Grid** | 0.42 × (0.34–0.45) **Infinite** | 12.9 × (10.3–14.3) **Element Plus** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 13.4 ms (±0.09) | 30.0 ms (±0.56) | 315 ms (±1.56) | 37.9 ms (±1.02) | 36.9 ms (±0.71) | 2.75 × (2.73–2.86) **TanStack** | 1.23 × (1.20–1.28) **AG Grid** | 0.12 × (0.12–0.12) **Infinite** | 0.97 × (0.94–1.02) ≈ |
| Jump to rows painted (worst jump) (lower is better) | 31.6 ms (±1.85) | 65.6 ms (±3.96) | 477 ms (±18.7) | 63.8 ms (±2.54) | 63.0 ms (±6.17) | 1.99 × (1.79–2.34) **TanStack** | 0.96 × (0.87–1.13) ≈ | 0.13 × (0.12–0.16) **Infinite** | 0.99 × (0.92–1.16) ≈ |
| Jump to settled (median of jumps) (lower is better) | 13.4 ms (±0.09) | 30.0 ms (±0.56) | 315 ms (±1.56) | 37.9 ms (±1.02) | 36.9 ms (±0.71) | 2.75 × (2.73–2.86) **TanStack** | 1.23 × (1.20–1.28) **AG Grid** | 0.12 × (0.12–0.12) **Infinite** | 0.97 × (0.94–1.02) ≈ |
| Main thread, all tasks (all jumps) (lower is better) | 331 ms (±3.20) | 368 ms (±6.70) | 3573 ms (±20.3) | 502 ms (±7.21) | 541 ms (±7.88) | 1.63 × (1.58–1.65) **TanStack** | 1.47 × (1.43–1.52) **AG Grid** | 0.15 × (0.15–0.15) **Infinite** | 1.08 × (1.03–1.09) **Element Plus** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±25.5) | 50.6 % (±7.84) | 11.2 % (±0.43) | 49.6 % (±0.29) | 84.2 % (±5.91) | 0.84 × (0.72–1.67) ≈ | 1.66 × (1.19–1.70) **Infinite** | 7.51 × (6.42–7.83) **Infinite** | 1.70 × (1.45–1.72) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±25.0) | 47.4 % (±8.42) | 79.4 % (±0.46) | 49.0 % (±0.29) | 15.8 % (±5.54) | +15.8 (-33.6 to +26.3) ≈ | 0.33 × (0.30–0.72) **Infinite** | 0.20 × (0.18–0.33) **Infinite** | 0.32 × (0.29–0.54) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.70) | 2.19 % (±1.14) | 8.88 % (±0.48) | 1.39 % (±0.58) | 0.60 % (±0.71) | +0.60 (-1.00 to +1.73) ≈ | 0.27 × (0.00–0.79) **Infinite** | 0.07 × (0.00–0.19) **Infinite** | 0.43 × (0.00–1.25) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.58) | 58.4 fps (±1.06) | 5.24 fps (±0.04) | 58.7 fps (±0.66) | 44.2 fps (±6.05) | 0.74 × (0.59–0.83) **TanStack** | 0.76 × (0.61–0.85) **AG Grid** | 8.43 × (6.77–9.48) **Infinite** | 0.75 × (0.60–0.85) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.04) | 363 ms (±16.3) | 16.8 ms (±0.03) | 39.2 ms (±8.37) | 2.35 × (1.99–3.00) **TanStack** | 2.33 × (1.99–2.98) **AG Grid** | 0.11 × (0.09–0.14) **Infinite** | 2.33 × (1.99–2.98) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±29.8) | 83.2 ms (±21.7) | 433 ms (±23.5) | 33.4 ms (±0.00) | 133 ms (±7.50) | 7.94 × (1.60–7.94) **TanStack** | 1.60 × (1.40–3.99) **AG Grid** | 0.31 × (0.27–0.33) **Infinite** | 3.99 × (3.49–3.99) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.25) | 1.10 % (±0.76) | 55.6 % (±0.00) | 2.19 % (±1.17) | 19.7 % (±15.8) | +19.7 (+11.7 to +47.3) **TanStack** | 17.8 × (6.90–42.8) **AG Grid** | 0.35 × (0.21–0.85) **Infinite** | 9.02 × (4.25–24.0) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 32.2 ms (±19.4) | 2640 ms (±34.7) | 0.00 ms (±0.00) | 0.00 ms (±0.56) | 0.00 (0.00 to +1.26) ≈ | -32.2 (-44.0 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to +1.26) ≈ |
| Main thread: layout (lower is better) | 85.9 ms (±4.80) | 401 ms (±9.34) | 97.1 ms (±10.9) | 126 ms (±3.72) | 76.3 ms (±4.93) | 0.89 × (0.82–0.99) **Infinite** | 0.19 × (0.17–0.21) **Infinite** | 0.79 × (0.63–0.85) **Infinite** | 0.60 × (0.56–0.66) **Infinite** |
| Main thread: style recalc (lower is better) | 44.4 ms (±1.92) | 119 ms (±9.03) | 59.7 ms (±0.82) | 119 ms (±5.04) | 222 ms (±11.3) | 5.01 × (4.63–5.53) **TanStack** | 1.87 × (1.67–2.06) **AG Grid** | 3.73 × (3.55–4.02) **PrimeVue** | 1.86 × (1.75–1.99) **Element Plus** |
| Main thread: all tasks (lower is better) | 919 ms (±51.4) | 1571 ms (±26.7) | 3261 ms (±20.5) | 2553 ms (±74.8) | 1870 ms (±44.4) | 2.03 × (1.88–2.18) **TanStack** | 1.19 × (1.14–1.23) **AG Grid** | 0.57 × (0.55–0.58) **Infinite** | 0.73 × (0.70–0.77) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 74.8 % (±2.34) | 100 % (±12.7) | 96.7 % (±0.02) | 80.1 % (±4.38) | 95.7 % (±1.58) | 1.28 × (1.20–1.30) **Infinite** | 0.96 × (0.93–1.34) ≈ | 0.99 × (0.96–1.00) **PrimeVue** | 1.19 × (1.16–1.36) **Infinite** |
| Frames presented without main-thread update (lower is better) | 23.2 % (±2.33) | 0.00 % (±12.1) | 3.28 % (±0.02) | 19.0 % (±4.01) | 4.26 % (±1.58) | 0.18 × (0.15–0.32) **Infinite** | +4.26 (-22.8 to +7.33) ≈ | 1.30 × (1.08–2.24) **PrimeVue** | 0.22 × (0.15–0.39) **Infinite** |
| Frames dropped (lower is better) | 1.33 % (±0.30) | 0.00 % (±0.58) | 0.00 % (±0.00) | 1.30 % (±0.47) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (-1.29 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.22) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.21) | 60.0 fps (±0.00) | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.01) ≈ |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.03) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 0.99 × (0.99–1.00) ≈ | 0.99 × (0.99–1.00) ≈ | 0.99 × (0.99–1.00) ≈ | 1.00 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.42) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±7.38) | 16.8 ms (±0.00) | 1.00 × (0.50–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (0.50–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.37) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.35) | 0.00 % (±0.00) | 0.00 (-0.82 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (-0.79 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 50.8 ms (±1.65) | 72.4 ms (±5.23) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 22.1 ms (±0.63) | 0.43 × (0.41–0.46) **Infinite** | 0.31 × (0.27–0.32) **Infinite** | +22.1 (+21.5 to +23.1) **PrimeVue** | +22.1 (+21.5 to +23.1) **Element Plus** |
| Main thread: style recalc (lower is better) | 14.6 ms (±0.60) | 36.3 ms (±5.90) | 0.00 ms (±0.00) | 9.72 ms (±0.75) | 28.2 ms (±0.65) | 1.93 × (1.85–2.05) **TanStack** | 0.78 × (0.57–0.81) **Infinite** | +28.2 (+27.4 to +29.2) **PrimeVue** | 2.90 × (2.71–3.25) **Element Plus** |
| Main thread: all tasks (lower is better) | 528 ms (±13.1) | 484 ms (±27.2) | 34.1 ms (±4.13) | 1211 ms (±31.3) | 477 ms (±12.1) | 0.90 × (0.86–0.93) **Infinite** | 0.99 × (0.92–1.07) ≈ | 14.0 × (11.6–15.4) **PrimeVue** | 0.39 × (0.38–0.42) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.28 % (±0.58) | 1.90 % (±0.67) | 0.00 % (±0.00) | 1.85 % (±0.77) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 11.4 % (±2.90) | 9.52 % (±3.37) | 0.00 % (±0.00) | 9.23 % (±3.87) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 7.69 % (±2.54) | 17.3 % (±5.47) | 94.6 % (±0.06) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 3.21 % (±1.18) | 11.0 % (±1.19) | 90.1 % (±0.11) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 11.0 rows (±3.44) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 66.0 (±1.00) | 50.0 (±1.95) | 74.0 (±0.84) | 49.0 (±1.10) | 71.0 (±2.00) | 1.08 × (1.02–1.09) **Infinite** | 1.42 × (1.34–1.51) **Infinite** | 0.96 × (0.91–0.97) **PrimeVue** | 1.45 × (1.37–1.51) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 224 ms (±3.89) | 84.7 ms (±9.05) | 810 ms (±12.5) | 22.9 ms (±0.81) | 336 ms (±12.6) | 1.50 × (1.42–1.57) **TanStack** | 3.97 × (3.40–4.31) **AG Grid** | 0.41 × (0.39–0.43) **Infinite** | 14.6 × (13.7–15.3) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 384 ms (±12.7) | 100 ms (±8.23) | 972 ms (±9.98) | 34.3 ms (±2.91) | 468 ms (±16.9) | 1.22 × (1.18–1.31) **TanStack** | 4.68 × (4.06–4.97) **AG Grid** | 0.48 × (0.46–0.51) **Infinite** | 13.7 × (12.3–15.0) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 224 ms (±3.89) | 84.7 ms (±9.05) | 810 ms (±12.5) | 22.9 ms (±0.81) | 336 ms (±12.6) | 1.50 × (1.42–1.57) **TanStack** | 3.97 × (3.40–4.31) **AG Grid** | 0.41 × (0.39–0.43) **Infinite** | 14.6 × (13.7–15.3) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.44 ms (±0.10) | 2.97 ms (±0.24) | 9.55 ms (±1.03) | 7.41 ms (±1.60) | 2.21 ms (±0.02) | 0.50 × (0.48–0.51) **Infinite** | 0.74 × (0.67–0.82) **Infinite** | 0.23 × (0.19–0.24) **Infinite** | 0.30 × (0.21–0.34) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.41 ms (±0.10) | 0.00 ms (±0.00) | 1.09 ms (±0.05) | 19.6 ms (±0.89) | +19.6 (+18.5 to +20.9) **TanStack** | 13.9 × (12.4–15.1) **AG Grid** | +19.6 (+18.5 to +20.9) **PrimeVue** | 17.9 × (16.9–19.8) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 1228 ms (±16.0) | 433 ms (±41.0) | 4180 ms (±58.0) | 210 ms (±4.57) | 1892 ms (±51.8) | 1.54 × (1.48–1.59) **TanStack** | 4.37 × (3.72–4.67) **AG Grid** | 0.45 × (0.43–0.47) **Infinite** | 9.00 × (8.64–9.36) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1235 ms (±48.3) | 5146 ms (±325) | 10166 ms (±380) | 724 ms (±10.2) | 522 ms (±39.9) | 0.42 × (0.40–0.48) **Infinite** | 0.10 × (0.09–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.72 × (0.68–0.82) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1522 ms (±71.0) | 5471 ms (±287) | 10638 ms (±355) | 801 ms (±24.4) | 661 ms (±50.5) | 0.43 × (0.40–0.51) **Infinite** | 0.12 × (0.11–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.82 × (0.80–0.96) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1235 ms (±48.3) | 5146 ms (±325) | 10166 ms (±380) | 724 ms (±10.2) | 522 ms (±39.9) | 0.42 × (0.40–0.48) **Infinite** | 0.10 × (0.09–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.72 × (0.68–0.82) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 7.25 ms (±0.43) | 17.6 ms (±0.82) | 16.8 ms (±0.99) | 12.1 ms (±0.42) | 9.72 ms (±0.31) | 1.34 × (1.21–1.41) **TanStack** | 0.55 × (0.53–0.61) **Infinite** | 0.58 × (0.51–0.60) **Infinite** | 0.80 × (0.76–0.85) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 5.86 ms (±0.40) | 0.12 ms (±0.01) | 19.8 ms (±2.17) | 9.37 ms (±2.49) | 21.4 ms (±0.93) | 3.65 × (3.31–4.10) **TanStack** | 183 × (171–200) **AG Grid** | 1.08 × (0.90–1.21) ≈ | 2.28 × (1.47–2.56) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6449 ms (±183) | 26117 ms (±936) | 51040 ms (±1788) | 3945 ms (±59.2) | 2735 ms (±163) | 0.42 × (0.40–0.47) **Infinite** | 0.10 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.69 × (0.66–0.77) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 333 ms (±2.87) | 293 ms (±13.4) | 659 ms (±24.5) | 40.7 ms (±1.12) | 284 ms (±19.4) | 0.85 × (0.83–0.97) **Infinite** | 0.97 × (0.89–1.11) ≈ | 0.43 × (0.40–0.49) **Infinite** | 6.97 × (6.60–7.98) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 511 ms (±3.13) | 301 ms (±12.3) | 804 ms (±24.9) | 53.1 ms (±2.11) | 392 ms (±24.7) | 0.77 × (0.73–0.85) **Infinite** | 1.30 × (1.21–1.44) **AG Grid** | 0.49 × (0.46–0.54) **Infinite** | 7.38 × (6.97–8.20) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 333 ms (±2.87) | 293 ms (±13.4) | 659 ms (±24.5) | 40.7 ms (±1.12) | 284 ms (±19.4) | 0.85 × (0.83–0.97) **Infinite** | 0.97 × (0.89–1.11) ≈ | 0.43 × (0.40–0.49) **Infinite** | 6.97 × (6.60–7.98) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.35 ms (±0.26) | 4.52 ms (±0.21) | 11.9 ms (±1.02) | 6.70 ms (±0.33) | 4.58 ms (±0.36) | 1.05 × (0.95–1.22) ≈ | 1.01 × (0.91–1.14) ≈ | 0.39 × (0.34–0.45) **Infinite** | 0.68 × (0.62–0.78) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.22 ms (±0.13) | 3.38 ms (±0.21) | 7.41 ms (±0.37) | 1.59 ms (±0.10) | 22.0 ms (±1.17) | 18.1 × (14.7–19.4) **TanStack** | 6.51 × (6.02–7.26) **AG Grid** | 2.97 × (2.73–3.19) **PrimeVue** | 13.9 × (12.8–15.4) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 1843 ms (±9.83) | 1805 ms (±62.5) | 3458 ms (±100) | 318 ms (±5.74) | 1604 ms (±97.4) | 0.87 × (0.83–0.97) **Infinite** | 0.89 × (0.84–0.99) **Infinite** | 0.46 × (0.44–0.52) **Infinite** | 5.05 × (4.80–5.63) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 787 ms (±14.0) | 1008 ms (±22.0) | 1.28 × (1.23–1.30) **TanStack** |
| Update to rows painted (worst update) (lower is better) | 974 ms (±33.1) | 1200 ms (±38.6) | 1.23 × (1.16–1.30) **TanStack** |
| Update to settled (median of updates) (lower is better) | 787 ms (±14.0) | 1008 ms (±22.0) | 1.28 × (1.23–1.30) **TanStack** |
| Main thread: layout (all updates) (lower is better) | 2.20 ms (±0.09) | 1.28 ms (±0.14) | 0.58 × (0.55–0.71) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 12.0 ms (±0.94) | +12.0 (+11.6 to +14.0) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 4130 ms (±75.8) | 5457 ms (±124) | 1.32 × (1.27–1.37) **TanStack** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 361 ms (±108) | 99.6 ms (±26.7) | 1042 ms (±124) | 31.1 ms (±4.15) | 374 ms (±26.9) | 1.04 × (0.80–1.57) ≈ | 3.76 × (2.54–4.65) **AG Grid** | 0.36 × (0.28–0.40) **Infinite** | 12.0 × (10.1–14.4) **Element Plus** |
| Update delay, p95 (lower is better) | 296 ms (±31.5) | 111 ms (±13.5) | 791 ms (±39.5) | 19.6 ms (±1.97) | 356 ms (±17.7) | 1.20 × (1.07–1.44) **TanStack** | 3.21 × (2.88–4.01) **AG Grid** | 0.45 × (0.41–0.47) **Infinite** | 18.2 × (16.6–22.5) **Element Plus** |
| Frames committed per second (higher is better) | 4.05 fps (±0.11) | 11.4 fps (±0.70) | 1.00 fps (±0.02) | 56.3 fps (±0.42) | 2.99 fps (±0.16) | 0.74 × (0.68–0.79) **TanStack** | 0.26 × (0.24–0.29) **AG Grid** | 3.00 × (2.76–3.20) **Infinite** | 0.05 × (0.05–0.06) **Element Plus** |
| Gap between frames, p95 (lower is better) | 453 ms (±37.7) | 148 ms (±23.2) | 1584 ms (±76.1) | 30.9 ms (±0.43) | 463 ms (±16.5) | 1.02 × (0.93–1.17) ≈ | 3.12 × (2.36–3.31) **AG Grid** | 0.29 × (0.26–0.30) **Infinite** | 15.0 × (14.1–15.9) **Element Plus** |
| Longest gap between frames (lower is better) | 589 ms (±9.51) | 231 ms (±41.5) | 1771 ms (±93.2) | 165 ms (±7.04) | 479 ms (±23.1) | 0.81 × (0.76–0.86) **Infinite** | 2.07 × (1.66–2.55) **AG Grid** | 0.27 × (0.24–0.29) **Infinite** | 2.90 × (2.72–3.17) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 3389 ms (±90.5) | 1720 ms (±147) | 4721 ms (±124) | 113 ms (±11.1) | 3611 ms (±39.4) | 1.07 × (1.03–1.11) **TanStack** | 2.10 × (1.86–2.32) **AG Grid** | 0.76 × (0.72–0.78) **Infinite** | 32.0 × (31.7–40.3) **Element Plus** |
| Main thread: layout (lower is better) | 13.7 ms (±0.58) | 27.0 ms (±1.58) | 9.75 ms (±0.33) | 188 ms (±7.00) | 5.34 ms (±0.21) | 0.39 × (0.36–0.42) **Infinite** | 0.20 × (0.19–0.22) **Infinite** | 0.55 × (0.52–0.58) **Infinite** | 0.03 × (0.03–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.6 ms (±0.78) | 0.00 ms (±0.00) | 33.0 ms (±1.99) | 47.0 ms (±1.85) | +47.0 (+44.7 to +49.9) **TanStack** | 3.74 × (3.55–4.23) **AG Grid** | +47.0 (+44.7 to +49.9) **PrimeVue** | 1.43 × (1.36–1.59) **Element Plus** |
| Main thread: all tasks (lower is better) | 4341 ms (±118) | 4079 ms (±27.9) | 5033 ms (±119) | 3036 ms (±72.1) | 4355 ms (±26.9) | 1.00 × (0.97–1.03) ≈ | 1.07 × (1.05–1.08) **AG Grid** | 0.87 × (0.82–0.87) **Infinite** | 1.43 × (1.39–1.48) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2327 ms (±102) | 5913 ms (±370) | 16489 ms (±919) | 1005 ms (±348) | 844 ms (±165) | 0.36 × (0.26–0.45) **Infinite** | 0.14 × (0.10–0.17) **Infinite** | 0.05 × (0.04–0.06) **Infinite** | 0.84 × (0.46–1.29) ≈ |
| Update delay, p95 (lower is better) | 1275 ms (±16.6) | 4560 ms (±166) | 10119 ms (±396) | 752 ms (±39.9) | 604 ms (±25.2) | 0.47 × (0.45–0.50) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.80 × (0.73–0.85) **Infinite** |
| Frames committed per second (higher is better) | 0.63 fps (±0.01) | 0.10 fps (±0.00) | 0.05 fps (±0.00) | 1.06 fps (±0.04) | 1.74 fps (±0.10) | 2.75 × (2.49–2.94) **Infinite** | 17.2 × (16.0–18.5) **Infinite** | 35.7 × (33.0–39.1) **Infinite** | 1.65 × (1.53–1.77) **Infinite** |
| Gap between frames, p95 (lower is better) | 2476 ms (±46.2) | 9893 ms (±370) | 20469 ms (±919) | 1536 ms (±88.5) | 729 ms (±25.0) | 0.29 × (0.28–0.31) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.47 × (0.43–0.51) **Infinite** |
| Longest gap between frames (lower is better) | 2693 ms (±52.1) | 9893 ms (±370) | 20469 ms (±919) | 1729 ms (±103) | 757 ms (±28.1) | 0.28 × (0.26–0.29) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.44 × (0.40–0.48) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6057 ms (±102) | 9793 ms (±370) | 20369 ms (±919) | 4684 ms (±320) | 4275 ms (±147) | 0.71 × (0.68–0.75) **Infinite** | 0.44 × (0.41–0.46) **Infinite** | 0.21 × (0.19–0.22) **Infinite** | 0.91 × (0.82–1.00) ≈ |
| Main thread: layout (lower is better) | 7.80 ms (±0.47) | 6.81 ms (±0.27) | 8.21 ms (±6.18) | 16.0 ms (±1.84) | 15.1 ms (±0.52) | 1.94 × (1.85–2.21) **TanStack** | 2.22 × (2.08–2.37) **AG Grid** | 1.84 × (0.69–1.95) ≈ | 0.95 × (0.78–1.02) ≈ |
| Main thread: style recalc (lower is better) | 4.84 ms (±0.37) | 0.03 ms (±0.01) | 5.41 ms (±0.30) | 12.9 ms (±0.73) | 36.3 ms (±7.42) | 7.49 × (6.25–10.5) **TanStack** | 1344 × (885–1887) **AG Grid** | 6.71 × (6.01–9.68) **PrimeVue** | 2.82 × (2.46–4.12) **Element Plus** |
| Main thread: all tasks (lower is better) | 6308 ms (±102) | 9894 ms (±372) | 20500 ms (±918) | 5123 ms (±262) | 4826 ms (±167) | 0.76 × (0.73–0.80) **Infinite** | 0.49 × (0.46–0.50) **Infinite** | 0.24 × (0.22–0.25) **Infinite** | 0.94 × (0.85–1.00) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 440 ms (±39.9) | 440 ms (±78.8) | 867 ms (±62.1) | 40.3 ms (±13.3) | 378 ms (±47.5) | 0.86 × (0.65–1.04) ≈ | 0.86 × (0.60–1.20) ≈ | 0.44 × (0.33–0.47) **Infinite** | 9.37 × (5.33–10.6) **Element Plus** |
| Update delay, p95 (lower is better) | 432 ms (±12.5) | 392 ms (±20.2) | 663 ms (±6.51) | 35.1 ms (±1.09) | 295 ms (±10.5) | 0.68 × (0.65–0.72) **Infinite** | 0.75 × (0.69–0.82) **Infinite** | 0.45 × (0.43–0.46) **Infinite** | 8.40 × (8.00–8.93) **Element Plus** |
| Frames committed per second (higher is better) | 2.49 fps (±0.02) | 3.14 fps (±0.06) | 1.24 fps (±0.02) | 27.8 fps (±0.33) | 3.67 fps (±0.04) | 1.48 × (1.45–1.51) **Infinite** | 1.17 × (1.16–1.21) **Infinite** | 2.97 × (2.93–3.06) **Infinite** | 0.13 × (0.13–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 711 ms (±17.9) | 562 ms (±12.8) | 1311 ms (±18.9) | 43.4 ms (±4.85) | 401 ms (±11.7) | 0.56 × (0.54–0.59) **Infinite** | 0.71 × (0.68–0.75) **Infinite** | 0.31 × (0.29–0.32) **Infinite** | 9.25 × (7.90–10.3) **Element Plus** |
| Longest gap between frames (lower is better) | 847 ms (±9.69) | 593 ms (±23.5) | 1516 ms (±21.2) | 89.3 ms (±3.74) | 412 ms (±16.8) | 0.49 × (0.47–0.52) **Infinite** | 0.69 × (0.65–0.75) **Infinite** | 0.27 × (0.26–0.29) **Infinite** | 4.61 × (4.39–4.96) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 3818 ms (±39.9) | 3668 ms (±60.2) | 4496 ms (±62.2) | 38.8 ms (±8.42) | 3432 ms (±46.7) | 0.90 × (0.88–0.92) **Infinite** | 0.94 × (0.90–0.96) **Infinite** | 0.76 × (0.74–0.77) **Infinite** | 88.3 × (62.9–99.5) **Element Plus** |
| Main thread: layout (lower is better) | 8.65 ms (±0.32) | 11.6 ms (±0.36) | 16.8 ms (±0.57) | 122 ms (±1.34) | 11.4 ms (±0.45) | 1.32 × (1.21–1.40) **TanStack** | 0.98 × (0.91–1.05) ≈ | 0.68 × (0.61–0.70) **Infinite** | 0.09 × (0.09–0.09) **Infinite** |
| Main thread: style recalc (lower is better) | 1.80 ms (±0.13) | 5.17 ms (±0.20) | 9.55 ms (±0.56) | 20.5 ms (±0.38) | 58.7 ms (±1.09) | 32.7 × (29.7–35.7) **TanStack** | 11.4 × (11.0–12.3) **AG Grid** | 6.14 × (5.98–7.02) **PrimeVue** | 2.86 × (2.76–2.95) **Element Plus** |
| Main thread: all tasks (lower is better) | 4440 ms (±50.7) | 4424 ms (±78.7) | 4916 ms (±82.7) | 4019 ms (±13.5) | 4359 ms (±47.6) | 0.98 × (0.96–1.00) ≈ | 0.99 × (0.96–1.01) ≈ | 0.89 × (0.87–0.91) **Infinite** | 1.08 × (1.06–1.09) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1038 ms (±92.7) | 1434 ms (±152) | 1.38 × (1.19–1.66) **TanStack** |
| Update delay, p95 (lower is better) | 798 ms (±26.7) | 1076 ms (±39.2) | 1.35 × (1.26–1.44) **TanStack** |
| Frames committed per second (higher is better) | 1.00 fps (±0.02) | 0.92 fps (±0.02) | 0.93 × (0.88–0.96) **TanStack** |
| Gap between frames, p95 (lower is better) | 1601 ms (±45.8) | 1253 ms (±47.1) | 0.78 × (0.74–0.81) **Infinite** |
| Longest gap between frames (lower is better) | 1800 ms (±50.3) | 1302 ms (±48.0) | 0.72 × (0.67–0.73) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4717 ms (±92.7) | 5138 ms (±151) | 1.09 × (1.05–1.15) **TanStack** |
| Main thread: layout (lower is better) | 2.05 ms (±0.08) | 1.19 ms (±0.03) | 0.58 × (0.54–0.60) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.3 ms (±0.45) | +11.3 (+11.1 to +12.3) **TanStack** |
| Main thread: all tasks (lower is better) | 5019 ms (±92.7) | 5623 ms (±152) | 1.12 × (1.05–1.14) **TanStack** |

# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-30T19:48:27.335Z
- TanStack Table 9.3.8 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.10 · Infinite Table 12.2.1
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
| Time to first rows painted (lower is better) | 205 ms (±1.72) | 2121 ms (±81.5) | 793 ms (±25.7) | 43.7 ms (±3.07) | 368 ms (±16.4) | 1.80 × (1.71–1.89) **TanStack** | 0.17 × (0.16–0.19) **Infinite** | 0.46 × (0.44–0.49) **Infinite** | 8.43 × (7.35–8.94) **Element Plus** |
| Time until settled (lower is better) | 205 ms (±1.72) | 2225 ms (±81.7) | 793 ms (±25.7) | 43.7 ms (±3.07) | 393 ms (±17.0) | 1.92 × (1.76–1.95) **TanStack** | 0.18 × (0.16–0.18) **Infinite** | 0.50 × (0.45–0.51) **Infinite** | 9.00 × (7.84–9.30) **Element Plus** |
| Main thread: layout (lower is better) | 3.62 ms (±0.15) | 6.14 ms (±0.53) | 10.4 ms (±2.60) | 4.48 ms (±0.07) | 4.64 ms (±1.01) | 1.28 × (0.95–1.67) ≈ | 0.76 × (0.56–0.99) **Infinite** | 0.45 × (0.25–0.48) **Infinite** | 1.04 × (0.76–1.35) ≈ |
| Main thread: style recalc (lower is better) | 1.51 ms (±0.19) | 11.9 ms (±0.94) | 7.69 ms (±2.29) | 2.82 ms (±0.12) | 9.00 ms (±3.31) | 5.96 × (4.67–10.5) **TanStack** | 0.75 × (0.62–1.33) ≈ | 1.17 × (0.72–2.06) ≈ | 3.19 × (2.64–5.61) **Element Plus** |
| Main thread: all tasks (lower is better) | 340 ms (±6.52) | 2158 ms (±82.2) | 848 ms (±33.5) | 47.2 ms (±3.17) | 412 ms (±20.7) | 1.21 × (1.10–1.26) **TanStack** | 0.19 × (0.17–0.20) **Infinite** | 0.49 × (0.44–0.53) **Infinite** | 8.74 × (7.68–9.29) **Element Plus** |
| Memory retained by grid: total (lower is better) | 137 MB (±0.00) | 659 MB (±0.00) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 76.9 MB (±0.00) | 0.56 × (0.56–0.56) **Infinite** | 0.12 × (0.12–0.12) **Infinite** | 3.54 × (3.54–3.54) **PrimeVue** | 27.7 × (27.7–27.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 122 MB (±0.00) | 659 MB (±0.00) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 76.9 MB (±0.00) | 0.63 × (0.63–0.63) **Infinite** | 0.12 × (0.12–0.12) **Infinite** | 3.56 × (3.55–3.56) **PrimeVue** | 27.7 × (27.7–27.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.12 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.03 × (0.03–0.06) **Infinite** | 2.00 × (1.99–2.19) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1135 ms (±72.1) | 3687 ms (±69.0) | 7713 ms (±534) | 877 ms (±122) | 827 ms (±42.1) | 0.73 × (0.66–0.83) **Infinite** | 0.22 × (0.22–0.25) **Infinite** | 0.11 × (0.09–0.12) **Infinite** | 0.94 × (0.74–1.07) ≈ |
| Ascending: click to settled (lower is better) | 1135 ms (±72.1) | 3687 ms (±69.0) | 7713 ms (±534) | 877 ms (±122) | 830 ms (±42.0) | 0.73 × (0.66–0.83) **Infinite** | 0.23 × (0.22–0.25) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.95 × (0.75–1.07) ≈ |
| Descending: click to sorted rows painted (lower is better) | 1100 ms (±62.6) | 3466 ms (±236) | 8329 ms (±443) | 862 ms (±88.4) | 562 ms (±19.2) | 0.51 × (0.47–0.55) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.65 × (0.53–0.66) **Infinite** |
| Descending: click to settled (lower is better) | 1100 ms (±62.6) | 3466 ms (±236) | 8329 ms (±443) | 862 ms (±88.4) | 562 ms (±19.2) | 0.51 × (0.47–0.55) **Infinite** | 0.16 × (0.14–0.17) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.65 × (0.53–0.66) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 12.1 ms (±0.97) | 156 ms (±7.99) | 819 ms (±59.8) | 26.3 ms (±1.55) | 61.8 ms (±2.13) | 5.11 × (4.47–5.46) **TanStack** | 0.40 × (0.36–0.42) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 2.35 × (2.21–2.63) **Element Plus** |
| Unsort: click to settled (lower is better) | 12.1 ms (±0.97) | 156 ms (±7.99) | 819 ms (±59.8) | 26.3 ms (±1.55) | 264 ms (±1.19) | 21.8 × (19.1–22.8) **TanStack** | 1.68 × (1.58–1.76) **AG Grid** | 0.32 × (0.29–0.33) **Infinite** | 10.0 × (9.61–11.0) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 1387 ms (±70.4) | 3692 ms (±69.2) | 7731 ms (±535) | 879 ms (±153) | 862 ms (±41.0) | 0.62 × (0.59–0.69) **Infinite** | 0.23 × (0.23–0.26) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.98 × (0.72–1.10) ≈ |
| Descending: main thread, all tasks (lower is better) | 1373 ms (±67.9) | 3469 ms (±237) | 8346 ms (±444) | 862 ms (±127) | 619 ms (±53.0) | 0.45 × (0.38–0.49) **Infinite** | 0.18 × (0.15–0.19) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.72 × (0.54–0.74) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 12.8 ms (±0.53) | 159 ms (±8.27) | 835 ms (±65.6) | 28.8 ms (±1.55) | 69.3 ms (±4.96) | 5.43 × (5.02–6.17) **TanStack** | 0.44 × (0.41–0.50) **Infinite** | 0.08 × (0.07–0.09) **Infinite** | 2.40 × (2.27–2.73) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 904 ms (±57.6) | 4704 ms (±240) | 8458 ms (±557) | 662 ms (±31.3) | 463 ms (±14.3) | 0.51 × (0.46–0.53) **Infinite** | 0.10 × (0.09–0.10) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.70 × (0.64–0.73) **Infinite** |
| Ascending: click to settled (lower is better) | 904 ms (±57.6) | 4704 ms (±240) | 8458 ms (±557) | 662 ms (±31.3) | 467 ms (±14.0) | 0.52 × (0.46–0.54) **Infinite** | 0.10 × (0.09–0.10) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.70 × (0.65–0.74) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 803 ms (±113) | 4869 ms (±312) | 8710 ms (±220) | 681 ms (±43.2) | 483 ms (±26.7) | 0.60 × (0.46–0.66) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.71 × (0.65–0.79) **Infinite** |
| Descending: click to settled (lower is better) | 803 ms (±113) | 4869 ms (±312) | 8710 ms (±220) | 681 ms (±43.2) | 483 ms (±26.7) | 0.60 × (0.46–0.66) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.71 × (0.65–0.79) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 13.7 ms (±0.53) | 164 ms (±13.8) | 950 ms (±46.5) | 29.0 ms (±3.14) | 71.1 ms (±4.83) | 5.17 × (4.90–5.87) **TanStack** | 0.43 × (0.37–0.49) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 2.45 × (2.10–2.78) **Element Plus** |
| Unsort: click to settled (lower is better) | 13.7 ms (±0.53) | 164 ms (±13.8) | 950 ms (±46.5) | 29.0 ms (±3.14) | 263 ms (±0.39) | 19.2 × (18.4–20.0) **TanStack** | 1.60 × (1.39–1.67) **AG Grid** | 0.28 × (0.27–0.31) **Infinite** | 9.09 × (7.78–10.1) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 906 ms (±57.7) | 4710 ms (±240) | 8488 ms (±560) | 720 ms (±74.5) | 492 ms (±9.01) | 0.54 × (0.48–0.57) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.68 × (0.57–0.74) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 1032 ms (±56.8) | 4873 ms (±313) | 8728 ms (±220) | 735 ms (±89.6) | 519 ms (±34.7) | 0.50 × (0.46–0.55) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.71 × (0.61–0.84) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 13.9 ms (±0.99) | 168 ms (±14.3) | 965 ms (±46.6) | 32.0 ms (±3.18) | 87.1 ms (±3.65) | 6.27 × (5.45–6.71) **TanStack** | 0.52 × (0.45–0.56) **Infinite** | 0.09 × (0.09–0.10) **Infinite** | 2.72 × (2.35–3.03) **Element Plus** |

## sort-value-getter - 1,000,000 rows

Click the "code" column header (string column computed with each grid's valueGetter / accessorFn, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid |
|---|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 1239 ms (±100) | 4810 ms (±177) | 904 ms (±58.4) | 0.73 × (0.66–0.80) **Infinite** | 0.19 × (0.17–0.20) **Infinite** |
| Ascending: click to settled (lower is better) | 1239 ms (±100) | 4810 ms (±177) | 906 ms (±59.1) | 0.73 × (0.66–0.81) **Infinite** | 0.19 × (0.17–0.21) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 1157 ms (±105) | 4774 ms (±350) | 712 ms (±18.1) | 0.62 × (0.52–0.65) **Infinite** | 0.15 × (0.14–0.17) **Infinite** |
| Descending: click to settled (lower is better) | 1157 ms (±105) | 4774 ms (±350) | 712 ms (±18.1) | 0.62 × (0.52–0.65) **Infinite** | 0.15 × (0.14–0.17) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 13.6 ms (±0.89) | 152 ms (±29.7) | 64.3 ms (±3.03) | 4.74 × (4.60–5.49) **TanStack** | 0.42 × (0.29–0.46) **Infinite** |
| Unsort: click to settled (lower is better) | 13.6 ms (±0.89) | 152 ms (±29.7) | 264 ms (±7.43) | 19.5 × (18.9–22.5) **TanStack** | 1.74 × (1.21–1.85) **AG Grid** |
| Ascending: main thread, all tasks (lower is better) | 1561 ms (±134) | 4816 ms (±177) | 933 ms (±72.0) | 0.60 × (0.54–0.71) **Infinite** | 0.19 × (0.18–0.22) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 1400 ms (±168) | 4779 ms (±350) | 710 ms (±17.4) | 0.51 × (0.41–0.53) **Infinite** | 0.15 × (0.14–0.17) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 13.1 ms (±0.48) | 155 ms (±30.0) | 73.1 ms (±4.00) | 5.58 × (5.37–6.21) **TanStack** | 0.47 × (0.33–0.52) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 10.6 ms (±0.71) | 23.8 ms (±0.86) | 226 ms (±6.97) | 30.6 ms (±1.88) | 28.1 ms (±1.01) | 2.64 × (2.33–2.81) **TanStack** | 1.18 × (1.10–1.25) **AG Grid** | 0.12 × (0.12–0.13) **Infinite** | 0.92 × (0.85–1.01) ≈ |
| Jump to rows painted (worst jump) (lower is better) | 25.6 ms (±1.90) | 57.5 ms (±1.20) | 339 ms (±21.7) | 46.3 ms (±3.15) | 46.7 ms (±1.50) | 1.82 × (1.64–1.94) **TanStack** | 0.81 × (0.79–0.86) **Infinite** | 0.14 × (0.13–0.16) **Infinite** | 1.01 × (0.94–1.13) ≈ |
| Jump to settled (median of jumps) (lower is better) | 10.6 ms (±0.71) | 23.8 ms (±0.86) | 226 ms (±6.97) | 30.6 ms (±1.88) | 28.1 ms (±1.01) | 2.64 × (2.33–2.81) **TanStack** | 1.18 × (1.10–1.25) **AG Grid** | 0.12 × (0.12–0.13) **Infinite** | 0.92 × (0.85–1.01) ≈ |
| Main thread, all tasks (all jumps) (lower is better) | 275 ms (±18.9) | 300 ms (±10.1) | 2584 ms (±81.5) | 407 ms (±21.1) | 411 ms (±13.2) | 1.49 × (1.38–1.66) **TanStack** | 1.37 × (1.30–1.46) **AG Grid** | 0.16 × (0.15–0.17) **Infinite** | 1.01 × (0.97–1.11) ≈ |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 58.1 % (±24.6) | 64.6 % (±6.31) | 15.1 % (±0.52) | 49.7 % (±0.18) | 81.4 % (±1.65) | 1.40 × (0.81–1.59) ≈ | 1.26 × (1.22–1.61) **Infinite** | 5.39 × (5.23–5.72) **Infinite** | 1.64 × (1.58–1.67) **Infinite** |
| Frames presented without main-thread update (lower is better) | 41.6 % (±24.3) | 34.2 % (±6.29) | 80.2 % (±1.09) | 49.2 % (±0.18) | 18.0 % (±1.69) | -23.6 (-30.6 to +18.8) ≈ | 0.53 × (0.37–0.63) **Infinite** | 0.22 × (0.21–0.27) **Infinite** | 0.37 × (0.35–0.44) **Infinite** |
| Frames dropped (lower is better) | 0.28 % (±0.52) | 1.13 % (±0.83) | 4.35 % (±1.43) | 1.10 % (±0.36) | 0.00 % (±0.26) | -0.28 (-1.26 to +0.30) ≈ | 0.00 × (0.00–0.51) **Infinite** | 0.00 × (0.00–0.13) **Infinite** | 0.00 × (0.00–0.53) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.43) | 59.0 fps (±0.74) | 6.77 fps (±0.21) | 59.0 fps (±0.42) | 54.8 fps (±1.82) | 0.91 × (0.86–0.94) **TanStack** | 0.93 × (0.88–0.96) **AG Grid** | 8.10 × (7.67–8.70) **Infinite** | 0.93 × (0.87–0.96) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.7 ms (±0.05) | 282 ms (±19.6) | 16.8 ms (±0.04) | 33.3 ms (±9.03) | 1.99 × (1.00–1.99) **TanStack** | 1.99 × (1.00–1.99) **AG Grid** | 0.12 × (0.06–0.13) **Infinite** | 1.98 × (1.00–1.99) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±22.3) | 50.0 ms (±29.8) | 317 ms (±32.1) | 33.4 ms (±0.00) | 117 ms (±9.11) | 6.94 × (1.75–6.95) **TanStack** | 2.33 × (1.40–6.94) **AG Grid** | 0.37 × (0.30–0.41) **Infinite** | 3.49 × (2.99–3.49) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.24) | 1.09 % (±0.60) | 61.9 % (±2.29) | 1.63 % (±0.72) | 5.88 % (±3.36) | +5.88 (+2.29 to +10.6) **TanStack** | +4.79 (+1.19 to +9.53) **AG Grid** | 0.10 × (0.04–0.17) **Infinite** | 3.61 × (1.40–10.9) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±16.8) | 2123 ms (±105) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-38.8 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 83.8 ms (±11.1) | 343 ms (±24.8) | 106 ms (±5.51) | 116 ms (±4.87) | 73.8 ms (±5.00) | 0.88 × (0.80–1.13) ≈ | 0.21 × (0.20–0.24) **Infinite** | 0.70 × (0.63–0.80) **Infinite** | 0.64 × (0.58–0.70) **Infinite** |
| Main thread: style recalc (lower is better) | 43.8 ms (±4.73) | 112 ms (±14.4) | 71.3 ms (±3.25) | 110 ms (±7.67) | 209 ms (±16.0) | 4.78 × (4.39–5.92) **TanStack** | 1.87 × (1.60–2.24) **AG Grid** | 2.93 × (2.70–3.39) **PrimeVue** | 1.90 × (1.65–2.15) **Element Plus** |
| Main thread: all tasks (lower is better) | 877 ms (±118) | 1446 ms (±118) | 3054 ms (±55.0) | 2178 ms (±111) | 1597 ms (±89.8) | 1.82 × (1.63–2.28) **TanStack** | 1.10 × (1.01–1.31) **AG Grid** | 0.52 × (0.48–0.56) **Infinite** | 0.73 × (0.65–0.79) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 91.2 % (±8.49) | 100 % (±5.68) | 96.7 % (±0.01) | 80.3 % (±0.06) | 93.0 % (±4.56) | 1.02 × (0.93–1.20) ≈ | 0.93 × (0.85–1.07) ≈ | 0.96 × (0.88–1.00) **PrimeVue** | 1.16 × (1.06–1.20) **Infinite** |
| Frames presented without main-thread update (lower is better) | 8.00 % (±8.36) | 0.00 % (±5.32) | 3.28 % (±0.01) | 19.0 % (±0.25) | 6.99 % (±4.03) | -1.01 (-15.5 to +6.99) ≈ | +6.99 (-4.91 to +13.3) ≈ | 2.13 × (1.06–4.07) **PrimeVue** | 0.37 × (0.18–0.70) **Infinite** |
| Frames dropped (lower is better) | 0.71 % (±0.58) | 0.00 % (±0.35) | 0.00 % (±0.00) | 0.68 % (±0.31) | 0.00 % (±0.60) | -0.71 (-1.63 to +0.62) ≈ | 0.00 (-0.79 to +1.33) ≈ | 0.00 (0.00 to +1.33) ≈ | 0.00 × (0.00–1.96) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.22) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.21) | 60.0 fps (±0.22) | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.00) ≈ | 1.00 × (0.99–1.00) **PrimeVue** | 1.00 × (0.99–1.01) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.7 ms (±0.00) | 16.7 ms (±0.00) | 16.7 ms (±0.05) | 16.7 ms (±0.05) | 1.00 × (0.99–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.38) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±7.42) | 16.8 ms (±7.38) | 1.00 × (0.50–1.98) ≈ | 1.00 × (1.00–1.98) ≈ | 1.00 × (1.00–1.98) ≈ | 1.00 × (0.50–1.98) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.37) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.35) | 0.00 % (±0.38) | 0.00 (-0.82 to +0.84) ≈ | 0.00 (0.00 to +0.84) ≈ | 0.00 (0.00 to +0.84) ≈ | 0.00 (-0.79 to +0.84) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 52.1 ms (±3.06) | 74.2 ms (±10.0) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 24.7 ms (±0.79) | 0.47 × (0.45–0.53) **Infinite** | 0.33 × (0.30–0.44) **Infinite** | +24.7 (+23.9 to +25.6) **PrimeVue** | +24.7 (+23.9 to +25.6) **Element Plus** |
| Main thread: style recalc (lower is better) | 15.8 ms (±0.79) | 35.4 ms (±2.21) | 0.00 ms (±0.00) | 11.7 ms (±0.80) | 31.2 ms (±1.14) | 1.98 × (1.86–2.21) **TanStack** | 0.88 × (0.82–1.00) **Infinite** | +31.2 (+29.4 to +32.3) **PrimeVue** | 2.67 × (2.34–2.77) **Element Plus** |
| Main thread: all tasks (lower is better) | 500 ms (±23.8) | 484 ms (±71.7) | 32.1 ms (±3.13) | 1043 ms (±27.6) | 468 ms (±20.4) | 0.93 × (0.86–1.00) ≈ | 0.97 × (0.84–1.26) ≈ | 14.6 × (12.3–15.6) **PrimeVue** | 0.45 × (0.41–0.46) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.28 % (±0.82) | 2.32 % (±0.64) | 0.00 % (±0.00) | 1.60 % (±0.51) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 11.4 % (±4.11) | 11.6 % (±3.19) | 0.00 % (±0.00) | 8.00 % (±2.55) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 4.41 % (±2.74) | 17.2 % (±3.61) | 94.6 % (±0.60) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 1.34 % (±0.71) | 7.88 % (±1.66) | 90.2 % (±0.10) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 9.00 rows (±5.13) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 69.0 (±2.24) | 55.0 (±1.87) | 74.0 (±0.45) | 60.0 (±3.35) | 73.0 (±2.07) | 1.06 × (1.00–1.11) ≈ | 1.33 × (1.25–1.38) **Infinite** | 0.99 × (0.93–1.00) ≈ | 1.22 × (1.13–1.30) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 174 ms (±6.41) | 86.1 ms (±6.39) | 600 ms (±18.9) | 18.7 ms (±0.81) | 52.2 ms (±2.90) | 0.30 × (0.29–0.33) **Infinite** | 0.61 × (0.58–0.71) **Infinite** | 0.09 × (0.08–0.10) **Infinite** | 2.80 × (2.64–3.12) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 273 ms (±28.2) | 98.6 ms (±7.32) | 707 ms (±22.4) | 25.4 ms (±3.35) | 82.4 ms (±29.0) | 0.30 × (0.20–0.48) **Infinite** | 0.84 × (0.56–1.34) ≈ | 0.12 × (0.08–0.19) **Infinite** | 3.25 × (2.18–5.19) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 174 ms (±6.41) | 86.1 ms (±6.39) | 600 ms (±18.9) | 18.7 ms (±0.81) | 52.2 ms (±2.90) | 0.30 × (0.29–0.33) **Infinite** | 0.61 × (0.58–0.71) **Infinite** | 0.09 × (0.08–0.10) **Infinite** | 2.80 × (2.64–3.12) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.40 ms (±0.30) | 3.08 ms (±0.20) | 9.71 ms (±0.86) | 5.74 ms (±1.07) | 2.33 ms (±0.16) | 0.53 × (0.48–0.58) **Infinite** | 0.76 × (0.69–0.84) **Infinite** | 0.24 × (0.22–0.28) **Infinite** | 0.41 × (0.28–0.45) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.48 ms (±0.07) | 0.00 ms (±0.00) | 0.88 ms (±0.03) | 18.5 ms (±3.50) | +18.5 (+16.3 to +24.7) **TanStack** | 12.5 × (11.0–16.7) **AG Grid** | +18.5 (+16.3 to +24.7) **PrimeVue** | 21.0 × (18.4–28.0) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 960 ms (±26.8) | 430 ms (±30.7) | 3094 ms (±99.8) | 175 ms (±8.18) | 358 ms (±21.9) | 0.37 × (0.35–0.42) **Infinite** | 0.83 × (0.78–0.96) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 2.05 × (1.92–2.30) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 936 ms (±13.0) | 4483 ms (±433) | 6971 ms (±375) | 569 ms (±13.4) | 203 ms (±5.55) | 0.22 × (0.21–0.23) **Infinite** | 0.05 × (0.04–0.05) **Infinite** | 0.03 × (0.03–0.03) **Infinite** | 0.36 × (0.34–0.38) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 1204 ms (±29.9) | 4540 ms (±335) | 7481 ms (±560) | 621 ms (±26.3) | 332 ms (±15.2) | 0.28 × (0.26–0.30) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.04 × (0.04–0.05) **Infinite** | 0.53 × (0.50–0.58) **Infinite** |
| Update to settled (median of updates) (lower is better) | 936 ms (±13.0) | 4483 ms (±433) | 6971 ms (±375) | 569 ms (±13.4) | 203 ms (±5.55) | 0.22 × (0.21–0.23) **Infinite** | 0.05 × (0.04–0.05) **Infinite** | 0.03 × (0.03–0.03) **Infinite** | 0.36 × (0.34–0.38) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 6.88 ms (±0.35) | 14.1 ms (±9.75) | 14.6 ms (±0.30) | 10.3 ms (±0.12) | 8.68 ms (±0.39) | 1.26 × (1.17–1.39) **TanStack** | 0.61 × (0.24–0.68) **Infinite** | 0.60 × (0.58–0.65) **Infinite** | 0.85 × (0.81–0.92) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 5.49 ms (±0.78) | 0.15 ms (±0.06) | 16.6 ms (±0.87) | 8.87 ms (±0.40) | 19.1 ms (±0.91) | 3.47 × (2.66–3.80) **TanStack** | 129 × (71.7–149) **AG Grid** | 1.15 × (1.04–1.24) **PrimeVue** | 2.15 × (2.02–2.38) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 4936 ms (±71.3) | 22680 ms (±2057) | 34520 ms (±1834) | 3097 ms (±161) | 1148 ms (±34.0) | 0.23 × (0.23–0.25) **Infinite** | 0.05 × (0.04–0.06) **Infinite** | 0.03 × (0.03–0.04) **Infinite** | 0.37 × (0.34–0.39) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 267 ms (±11.0) | 246 ms (±49.8) | 486 ms (±11.3) | 35.0 ms (±0.33) | 108 ms (±1.55) | 0.41 × (0.38–0.42) **Infinite** | 0.44 × (0.30–0.45) **Infinite** | 0.22 × (0.22–0.23) **Infinite** | 3.10 × (3.01–3.14) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 396 ms (±21.3) | 260 ms (±47.3) | 579 ms (±22.9) | 41.0 ms (±1.18) | 155 ms (±2.91) | 0.39 × (0.35–0.40) **Infinite** | 0.60 × (0.43–0.63) **Infinite** | 0.27 × (0.25–0.28) **Infinite** | 3.78 × (3.67–3.96) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 267 ms (±11.0) | 246 ms (±49.8) | 486 ms (±11.3) | 35.0 ms (±0.33) | 108 ms (±1.55) | 0.41 × (0.38–0.42) **Infinite** | 0.44 × (0.30–0.45) **Infinite** | 0.22 × (0.22–0.23) **Infinite** | 3.10 × (3.01–3.14) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.16 ms (±0.15) | 4.20 ms (±0.17) | 11.2 ms (±5.03) | 5.32 ms (±0.10) | 4.36 ms (±0.26) | 1.05 × (0.99–1.17) ≈ | 1.04 × (0.99–1.17) ≈ | 0.39 × (0.20–0.44) **Infinite** | 0.82 × (0.79–0.92) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.22 ms (±0.06) | 3.02 ms (±0.25) | 6.86 ms (±0.27) | 1.39 ms (±0.07) | 20.2 ms (±2.06) | 16.5 × (14.9–19.9) **TanStack** | 6.68 × (5.80–8.04) **AG Grid** | 2.94 × (2.78–3.54) **PrimeVue** | 14.5 × (13.6–17.5) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 1459 ms (±45.0) | 1506 ms (±262) | 2502 ms (±25.6) | 324 ms (±34.0) | 639 ms (±4.28) | 0.44 × (0.41–0.45) **Infinite** | 0.42 × (0.31–0.43) **Infinite** | 0.26 × (0.25–0.26) **Infinite** | 1.97 × (1.91–2.55) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 752 ms (±25.8) | 504 ms (±19.0) | 0.67 × (0.63–0.72) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 927 ms (±34.9) | 652 ms (±26.6) | 0.70 × (0.66–0.74) **Infinite** |
| Update to settled (median of updates) (lower is better) | 752 ms (±25.8) | 504 ms (±19.0) | 0.67 × (0.63–0.72) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.36 ms (±0.11) | 1.26 ms (±0.04) | 0.53 × (0.51–0.58) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 10.7 ms (±0.29) | +10.7 (+10.5 to +11.2) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 3918 ms (±128) | 2698 ms (±71.0) | 0.69 × (0.65–0.72) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 243 ms (±33.1) | 97.8 ms (±20.7) | 859 ms (±143) | 27.5 ms (±2.83) | 70.6 ms (±8.37) | 0.29 × (0.20–0.37) **Infinite** | 0.72 × (0.43–0.79) **Infinite** | 0.08 × (0.06–0.09) **Infinite** | 2.57 × (1.87–2.78) **Element Plus** |
| Update delay, p95 (lower is better) | 237 ms (±17.6) | 80.5 ms (±4.17) | 579 ms (±12.2) | 15.4 ms (±0.49) | 42.4 ms (±2.52) | 0.18 × (0.16–0.20) **Infinite** | 0.53 × (0.46–0.56) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 2.76 × (2.44–2.97) **Element Plus** |
| Frames committed per second (higher is better) | 5.27 fps (±0.11) | 12.6 fps (±0.78) | 1.45 fps (±0.04) | 58.4 fps (±0.24) | 23.7 fps (±0.94) | 4.49 × (4.22–4.70) **Infinite** | 1.88 × (1.75–2.12) **Infinite** | 16.4 × (15.4–17.3) **Infinite** | 0.41 × (0.38–0.42) **Element Plus** |
| Gap between frames, p95 (lower is better) | 362 ms (±27.8) | 133 ms (±10.6) | 1099 ms (±32.1) | 28.4 ms (±1.17) | 53.7 ms (±3.00) | 0.15 × (0.14–0.18) **Infinite** | 0.40 × (0.35–0.44) **Infinite** | 0.05 × (0.05–0.05) **Infinite** | 1.89 × (1.77–2.06) **Element Plus** |
| Longest gap between frames (lower is better) | 459 ms (±3.30) | 173 ms (±8.55) | 1312 ms (±39.5) | 77.3 ms (±3.67) | 71.1 ms (±4.92) | 0.16 × (0.14–0.17) **Infinite** | 0.41 × (0.38–0.46) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.92 × (0.85–1.03) ≈ |
| Long tasks: total blocking time (lower is better) | 3058 ms (±30.0) | 1459 ms (±163) | 4439 ms (±143) | 14.7 ms (±8.69) | 23.6 ms (±12.7) | 0.01 × (0.00–0.01) **Infinite** | 0.02 × (0.01–0.03) **Infinite** | 0.01 × (0.00–0.01) **Infinite** | 1.61 × (0.67–2.87) ≈ |
| Main thread: layout (lower is better) | 16.9 ms (±0.33) | 30.6 ms (±1.72) | 12.2 ms (±0.33) | 158 ms (±18.0) | 39.7 ms (±1.98) | 2.35 × (2.21–2.52) **TanStack** | 1.29 × (1.24–1.47) **AG Grid** | 3.25 × (3.09–3.51) **PrimeVue** | 0.25 × (0.22–0.29) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 14.3 ms (±0.92) | 0.00 ms (±0.00) | 27.1 ms (±4.67) | 329 ms (±6.45) | +329 (+318 to +332) **TanStack** | 23.1 × (21.9–26.3) **AG Grid** | +329 (+318 to +332) **PrimeVue** | 12.1 × (9.48–15.0) **Element Plus** |
| Main thread: all tasks (lower is better) | 4224 ms (±33.1) | 4077 ms (±20.9) | 4855 ms (±143) | 2479 ms (±117) | 4045 ms (±10.1) | 0.96 × (0.95–0.97) **Infinite** | 0.99 × (0.98–0.99) **Infinite** | 0.83 × (0.79–0.85) **Infinite** | 1.63 × (1.53–1.74) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1741 ms (±321) | 5786 ms (±1258) | 10064 ms (±801) | 818 ms (±228) | 248 ms (±55.8) | 0.14 × (0.12–0.23) **Infinite** | 0.04 × (0.03–0.07) **Infinite** | 0.02 × (0.02–0.03) **Infinite** | 0.30 × (0.20–0.42) **Infinite** |
| Update delay, p95 (lower is better) | 944 ms (±46.3) | 4070 ms (±541) | 6763 ms (±374) | 570 ms (±29.6) | 212 ms (±19.4) | 0.22 × (0.21–0.27) **Infinite** | 0.05 × (0.04–0.06) **Infinite** | 0.03 × (0.03–0.04) **Infinite** | 0.37 × (0.34–0.44) **Infinite** |
| Frames committed per second (higher is better) | 0.87 fps (±0.04) | 0.12 fps (±0.03) | 0.07 fps (±0.00) | 1.46 fps (±0.07) | 4.77 fps (±0.15) | 5.52 × (5.19–6.02) **Infinite** | 41.1 × (27.1–47.8) **Infinite** | 67.0 × (63.1–73.6) **Infinite** | 3.26 × (3.07–3.51) **Infinite** |
| Gap between frames, p95 (lower is better) | 1844 ms (±88.0) | 8607 ms (±1133) | 14044 ms (±801) | 1046 ms (±65.8) | 304 ms (±32.3) | 0.16 × (0.15–0.20) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.02 × (0.02–0.03) **Infinite** | 0.29 × (0.26–0.35) **Infinite** |
| Longest gap between frames (lower is better) | 2059 ms (±82.6) | 8607 ms (±1075) | 14044 ms (±801) | 1219 ms (±78.7) | 342 ms (±15.2) | 0.17 × (0.16–0.18) **Infinite** | 0.04 × (0.03–0.05) **Infinite** | 0.02 × (0.02–0.03) **Infinite** | 0.28 × (0.25–0.30) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5421 ms (±300) | 9666 ms (±1240) | 13944 ms (±801) | 4398 ms (±209) | 3029 ms (±40.7) | 0.56 × (0.54–0.63) **Infinite** | 0.31 × (0.27–0.38) **Infinite** | 0.22 × (0.20–0.23) **Infinite** | 0.69 × (0.63–0.71) **Infinite** |
| Main thread: layout (lower is better) | 7.75 ms (±0.52) | 6.21 ms (±1.45) | 7.39 ms (±0.31) | 17.3 ms (±1.62) | 36.2 ms (±9.84) | 4.67 × (4.05–7.16) **TanStack** | 5.84 × (3.98–8.86) **AG Grid** | 4.91 × (4.30–7.51) **PrimeVue** | 2.09 × (1.74–3.20) **Element Plus** |
| Main thread: style recalc (lower is better) | 5.25 ms (±0.47) | 0.04 ms (±0.01) | 5.07 ms (±0.18) | 13.7 ms (±0.43) | 98.0 ms (±11.4) | 18.7 × (14.3–20.4) **TanStack** | 2279 × (1762–3267) **AG Grid** | 19.3 × (14.9–21.3) **PrimeVue** | 7.17 × (5.55–7.61) **Element Plus** |
| Main thread: all tasks (lower is better) | 5729 ms (±322) | 9768 ms (±1399) | 14071 ms (±802) | 5005 ms (±162) | 4229 ms (±55.9) | 0.74 × (0.72–0.84) **Infinite** | 0.43 × (0.36–0.52) **Infinite** | 0.30 × (0.27–0.32) **Infinite** | 0.84 × (0.81–0.89) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 358 ms (±74.0) | 429 ms (±50.4) | 668 ms (±213) | 51.8 ms (±29.6) | 158 ms (±26.1) | 0.44 × (0.29–0.56) **Infinite** | 0.37 × (0.30–0.50) **Infinite** | 0.24 × (0.14–0.30) **Infinite** | 3.05 × (1.40–4.13) **Element Plus** |
| Update delay, p95 (lower is better) | 328 ms (±11.9) | 259 ms (±26.1) | 491 ms (±40.3) | 34.0 ms (±3.90) | 114 ms (±40.3) | 0.35 × (0.32–0.62) **Infinite** | 0.44 × (0.38–0.78) **Infinite** | 0.23 × (0.21–0.41) **Infinite** | 3.34 × (3.01–5.94) **Element Plus** |
| Frames committed per second (higher is better) | 3.23 fps (±0.12) | 3.66 fps (±0.26) | 1.76 fps (±0.17) | 32.0 fps (±1.49) | 9.94 fps (±0.73) | 3.08 × (2.70–3.34) **Infinite** | 2.71 × (2.37–2.92) **Infinite** | 5.65 × (4.95–6.31) **Infinite** | 0.31 × (0.27–0.34) **Element Plus** |
| Gap between frames, p95 (lower is better) | 544 ms (±19.3) | 427 ms (±61.9) | 949 ms (±96.0) | 44.5 ms (±6.15) | 156 ms (±43.4) | 0.29 × (0.27–0.46) **Infinite** | 0.36 × (0.31–0.59) **Infinite** | 0.16 × (0.15–0.27) **Infinite** | 3.50 × (3.09–5.66) **Element Plus** |
| Longest gap between frames (lower is better) | 693 ms (±23.2) | 456 ms (±45.1) | 1180 ms (±94.5) | 101 ms (±17.2) | 236 ms (±38.5) | 0.34 × (0.28–0.43) **Infinite** | 0.52 × (0.41–0.65) **Infinite** | 0.20 × (0.16–0.25) **Infinite** | 2.34 × (1.92–3.49) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 3615 ms (±51.0) | 3513 ms (±73.2) | 4147 ms (±226) | 77.9 ms (±45.6) | 1789 ms (±155) | 0.50 × (0.46–0.56) **Infinite** | 0.51 × (0.47–0.59) **Infinite** | 0.43 × (0.39–0.50) **Infinite** | 23.0 × (17.0–645) **Element Plus** |
| Main thread: layout (lower is better) | 11.3 ms (±0.77) | 14.0 ms (±0.38) | 19.2 ms (±0.59) | 126 ms (±7.60) | 26.5 ms (±0.57) | 2.34 × (2.14–2.56) **TanStack** | 1.90 × (1.86–2.00) **AG Grid** | 1.39 × (1.32–1.44) **PrimeVue** | 0.21 × (0.19–0.22) **Infinite** |
| Main thread: style recalc (lower is better) | 2.26 ms (±0.09) | 6.33 ms (±0.23) | 10.0 ms (±0.94) | 24.3 ms (±2.20) | 141 ms (±2.74) | 62.4 × (59.6–66.3) **TanStack** | 22.2 × (21.1–23.2) **AG Grid** | 14.0 × (13.2–16.5) **PrimeVue** | 5.80 × (5.00–6.21) **Element Plus** |
| Main thread: all tasks (lower is better) | 4338 ms (±70.4) | 4412 ms (±50.8) | 4649 ms (±213) | 4047 ms (±66.8) | 4141 ms (±27.7) | 0.95 × (0.92–0.97) **Infinite** | 0.94 × (0.93–0.96) **Infinite** | 0.89 × (0.81–0.91) **Infinite** | 1.02 × (0.99–1.03) ≈ |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 818 ms (±307) | 1071 ms (±123) | 1.31 × (0.71–1.44) ≈ |
| Update delay, p95 (lower is better) | 764 ms (±9.94) | 527 ms (±40.7) | 0.69 × (0.66–0.79) **Infinite** |
| Frames committed per second (higher is better) | 1.04 fps (±0.03) | 1.78 fps (±0.04) | 1.71 × (1.63–1.77) **Infinite** |
| Gap between frames, p95 (lower is better) | 1508 ms (±26.3) | 675 ms (±50.4) | 0.45 × (0.43–0.52) **Infinite** |
| Longest gap between frames (lower is better) | 1697 ms (±19.3) | 689 ms (±69.9) | 0.41 × (0.40–0.50) **Infinite** |
| Long tasks: total blocking time (lower is better) | 4498 ms (±285) | 4546 ms (±122) | 1.01 × (0.88–1.04) ≈ |
| Main thread: layout (lower is better) | 2.21 ms (±0.19) | 2.24 ms (±0.05) | 1.01 × (0.85–1.06) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 18.3 ms (±0.97) | +18.3 (+17.8 to +20.3) **TanStack** |
| Main thread: all tasks (lower is better) | 4799 ms (±307) | 5064 ms (±118) | 1.06 × (0.92–1.08) ≈ |

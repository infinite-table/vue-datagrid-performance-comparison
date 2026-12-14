# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-14T14:38:50.431Z
- TanStack Table 9.3.1 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.9 · Infinite Table 12.1.1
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

Mount the grid with all the rows (data already in memory). "Visible" = from setState to the end of the first frame committed with the whole viewport (first/last visible row and column) showing the right content. "Settled" = until the first frame committed after the grid's last DOM mutation. Memory = what the grid retains after GC: the JS heap and the ArrayBuffers it adds (after mount - before mount), plus all of the page's WebAssembly memory - nothing but a grid would use WebAssembly on these pages, so it is all the grid's, rows it copied before the mount included.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Time to first rows painted (lower is better) | 616 ms (±15.2) | 2196 ms (±59.1) | 900 ms (±28.7) | 50.7 ms (±1.69) | 502 ms (±22.0) | 0.82 × (0.78–0.88) **Infinite** | 0.23 × (0.22–0.25) **Infinite** | 0.56 × (0.53–0.60) **Infinite** | 9.91 × (9.38–10.6) **Element Plus** |
| Time until settled (lower is better) | 616 ms (±15.2) | 2299 ms (±59.2) | 900 ms (±28.7) | 50.7 ms (±1.69) | 513 ms (±24.3) | 0.83 × (0.79–0.91) **Infinite** | 0.22 × (0.21–0.24) **Infinite** | 0.57 × (0.55–0.62) **Infinite** | 10.1 × (9.60–11.0) **Element Plus** |
| Main thread: layout (lower is better) | 3.70 ms (±0.13) | 7.13 ms (±0.68) | 13.3 ms (±2.68) | 4.89 ms (±0.52) | 3.67 ms (±0.56) | 0.99 × (0.92–1.27) ≈ | 0.51 × (0.48–0.73) **Infinite** | 0.28 × (0.25–0.51) **Infinite** | 0.75 × (0.63–1.01) ≈ |
| Main thread: style recalc (lower is better) | 1.78 ms (±0.19) | 11.6 ms (±0.94) | 9.80 ms (±2.42) | 2.51 ms (±0.10) | 6.56 ms (±1.74) | 3.69 × (3.43–5.80) **TanStack** | 0.57 × (0.49–0.88) **Infinite** | 0.67 × (0.58–1.31) ≈ | 2.61 × (2.36–3.95) **Element Plus** |
| Main thread: all tasks (lower is better) | 617 ms (±15.1) | 2238 ms (±61.8) | 949 ms (±37.6) | 53.1 ms (±2.06) | 538 ms (±22.5) | 0.87 × (0.83–0.94) **Infinite** | 0.24 × (0.23–0.26) **Infinite** | 0.57 × (0.53–0.61) **Infinite** | 10.1 × (9.57–11.0) **Element Plus** |
| Memory retained by grid: total (lower is better) | 303 MB (±0.00) | 659 MB (±0.00) | 21.7 MB (±0.05) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.30 × (0.30–0.30) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.20) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 659 MB (±0.00) | 21.6 MB (±0.07) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.23) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.08 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.06 × (0.03–0.06) **Infinite** | 1.97 × (1.97–2.16) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4117 ms (±297) | 4642 ms (±333) | 10537 ms (±487) | 1002 ms (±47.0) | 1553 ms (±86.4) | 0.38 × (0.33–0.40) **Infinite** | 0.33 × (0.30–0.37) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 1.55 × (1.42–1.71) **Element Plus** |
| Ascending: click to settled (lower is better) | 4117 ms (±297) | 4642 ms (±333) | 10537 ms (±487) | 1002 ms (±47.0) | 1556 ms (±86.5) | 0.38 × (0.33–0.40) **Infinite** | 0.34 × (0.30–0.37) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.55 × (1.42–1.71) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 4156 ms (±249) | 4516 ms (±346) | 10577 ms (±435) | 1070 ms (±55.5) | 665 ms (±35.6) | 0.16 × (0.14–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.62 × (0.56–0.67) **Infinite** |
| Descending: click to settled (lower is better) | 4156 ms (±249) | 4516 ms (±346) | 10577 ms (±435) | 1070 ms (±55.5) | 665 ms (±35.6) | 0.16 × (0.14–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.62 × (0.56–0.67) **Infinite** |
| Ascending: main thread, all tasks (lower is better) | 4116 ms (±297) | 4648 ms (±334) | 10551 ms (±487) | 1111 ms (±57.7) | 1581 ms (±85.8) | 0.38 × (0.33–0.41) **Infinite** | 0.34 × (0.31–0.38) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.42 × (1.31–1.52) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 4157 ms (±249) | 4520 ms (±346) | 10590 ms (±434) | 1178 ms (±64.4) | 660 ms (±35.7) | 0.16 × (0.14–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.56 × (0.50–0.61) **Infinite** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3357 ms (±181) | 3990 ms (±367) | 8715 ms (±543) | 646 ms (±52.9) | 580 ms (±29.2) | 0.17 × (0.16–0.19) **Infinite** | 0.15 × (0.12–0.16) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.90 × (0.82–1.04) ≈ |
| Ascending: click to settled (lower is better) | 3357 ms (±181) | 3990 ms (±367) | 8715 ms (±543) | 646 ms (±52.9) | 582 ms (±29.2) | 0.17 × (0.16–0.19) **Infinite** | 0.15 × (0.12–0.16) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.90 × (0.82–1.04) ≈ |
| Descending: click to sorted rows painted (lower is better) | 3354 ms (±178) | 3900 ms (±439) | 8953 ms (±453) | 699 ms (±34.8) | 556 ms (±32.8) | 0.17 × (0.16–0.18) **Infinite** | 0.14 × (0.12–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.80 × (0.77–0.90) **Infinite** |
| Descending: click to settled (lower is better) | 3354 ms (±178) | 3900 ms (±439) | 8953 ms (±453) | 699 ms (±34.8) | 556 ms (±32.8) | 0.17 × (0.16–0.18) **Infinite** | 0.14 × (0.12–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.80 × (0.77–0.90) **Infinite** |
| Ascending: main thread, all tasks (lower is better) | 3416 ms (±167) | 3994 ms (±367) | 8728 ms (±542) | 744 ms (±36.0) | 601 ms (±29.5) | 0.18 × (0.16–0.19) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.81 × (0.76–0.91) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3355 ms (±178) | 3903 ms (±440) | 8966 ms (±453) | 780 ms (±79.2) | 552 ms (±31.4) | 0.16 × (0.16–0.18) **Infinite** | 0.14 × (0.12–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.71 × (0.61–0.81) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 13.3 ms (±0.19) | 25.0 ms (±0.27) | 264 ms (±8.69) | 34.5 ms (±1.47) | 31.6 ms (±1.47) | 2.37 × (2.27–2.55) **TanStack** | 1.27 × (1.21–1.36) **AG Grid** | 0.12 × (0.11–0.13) **Infinite** | 0.92 × (0.87–1.02) ≈ |
| Jump to rows painted (worst jump) (lower is better) | 31.3 ms (±2.86) | 60.0 ms (±2.72) | 401 ms (±12.7) | 53.8 ms (±2.28) | 57.8 ms (±2.75) | 1.85 × (1.72–2.20) **TanStack** | 0.96 × (0.89–1.02) ≈ | 0.14 × (0.13–0.15) **Infinite** | 1.08 × (0.97–1.14) ≈ |
| Jump to settled (median of jumps) (lower is better) | 13.3 ms (±0.19) | 25.0 ms (±0.27) | 264 ms (±8.69) | 34.5 ms (±1.47) | 31.6 ms (±1.47) | 2.37 × (2.27–2.55) **TanStack** | 1.27 × (1.21–1.36) **AG Grid** | 0.12 × (0.11–0.13) **Infinite** | 0.92 × (0.87–1.02) ≈ |
| Main thread, all tasks (all jumps) (lower is better) | 174 ms (±2.50) | 313 ms (±6.57) | 2971 ms (±74.3) | 463 ms (±14.0) | 459 ms (±10.3) | 2.63 × (2.55–2.72) **TanStack** | 1.47 × (1.39–1.52) **AG Grid** | 0.15 × (0.15–0.16) **Infinite** | 0.99 × (0.96–1.06) ≈ |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±21.1) | 65.0 % (±6.59) | 13.3 % (±0.68) | 50.0 % (±0.00) | 79.5 % (±5.24) | 0.80 × (0.68–1.31) ≈ | 1.22 × (1.05–1.58) **Infinite** | 5.97 × (5.11–6.30) **Infinite** | 1.59 × (1.36–1.61) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±21.0) | 34.4 % (±6.93) | 79.9 % (±1.58) | 49.5 % (±0.00) | 20.5 % (±4.99) | +20.5 (-18.5 to +31.2) ≈ | 0.59 × (0.41–0.91) **Infinite** | 0.26 × (0.24–0.39) **Infinite** | 0.41 × (0.40–0.63) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.18) | 0.36 % (±0.83) | 6.67 % (±2.00) | 0.55 % (±0.00) | 0.00 % (±0.26) | 0.00 (-0.34 to +0.57) ≈ | 0.00 × (0.00–1.58) ≈ | 0.00 × (0.00–0.09) **Infinite** | 0.00 × (0.00–1.04) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.71) | 6.00 fps (±0.23) | 59.7 fps (±0.00) | 55.1 fps (±0.39) | 0.92 × (0.91–0.93) **TanStack** | 0.92 × (0.91–0.94) **AG Grid** | 9.19 × (8.66–9.60) **Infinite** | 0.92 × (0.92–0.93) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 302 ms (±33.4) | 16.7 ms (±0.03) | 16.8 ms (±0.00) | 1.01 × (1.00–1.01) **TanStack** | 1.01 × (1.00–1.01) **AG Grid** | 0.06 × (0.05–0.06) **Infinite** | 1.01 × (1.00–1.01) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±23.5) | 333 ms (±49.1) | 33.3 ms (±0.00) | 117 ms (±0.05) | 6.94 × (6.94–6.95) **TanStack** | 6.94 × (1.75–6.95) **AG Grid** | 0.35 × (0.28–0.37) **Infinite** | 3.50 × (3.50–3.50) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.50) | 60.0 % (±1.28) | 0.54 % (±0.00) | 4.12 % (±0.42) | +4.12 (+3.49 to +4.68) **TanStack** | +4.12 (+3.01 to +4.68) **AG Grid** | 0.07 × (0.06–0.08) **Infinite** | 7.66 × (6.49–8.70) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±3.69) | 2405 ms (±33.0) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-8.24 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 65.4 ms (±2.21) | 322 ms (±7.68) | 91.4 ms (±2.77) | 101 ms (±1.59) | 64.7 ms (±2.71) | 0.99 × (0.93–1.05) ≈ | 0.20 × (0.19–0.21) **Infinite** | 0.71 × (0.68–0.77) **Infinite** | 0.64 × (0.61–0.68) **Infinite** |
| Main thread: style recalc (lower is better) | 32.4 ms (±2.48) | 99.0 ms (±6.01) | 61.2 ms (±1.04) | 91.3 ms (±1.44) | 188 ms (±6.34) | 5.82 × (5.00–6.15) **TanStack** | 1.90 × (1.72–2.05) **AG Grid** | 3.08 × (2.97–3.25) **PrimeVue** | 2.06 × (1.99–2.18) **Element Plus** |
| Main thread: all tasks (lower is better) | 788 ms (±14.9) | 1326 ms (±20.2) | 3165 ms (±77.8) | 1978 ms (±46.8) | 1539 ms (±44.7) | 1.95 × (1.87–2.04) **TanStack** | 1.16 × (1.10–1.20) **AG Grid** | 0.49 × (0.46–0.50) **Infinite** | 0.78 × (0.75–0.81) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.3 % (±8.76) | 100 % (±8.22) | 96.8 % (±0.02) | 80.5 % (±0.07) | 90.3 % (±2.23) | 1.13 × (0.90–1.17) ≈ | 0.90 × (0.89–1.11) ≈ | 0.93 × (0.92–0.97) **PrimeVue** | 1.12 × (1.10–1.17) **Infinite** |
| Frames presented without main-thread update (lower is better) | 19.0 % (±8.52) | 0.00 % (±7.89) | 3.20 % (±0.02) | 18.8 % (±0.07) | 9.66 % (±2.04) | -9.36 (-13.0 to +9.66) ≈ | +9.66 (-7.99 to +10.5) ≈ | 3.02 × (1.88–3.28) **PrimeVue** | 0.51 × (0.32–0.56) **Infinite** |
| Frames dropped (lower is better) | 0.70 % (±0.39) | 0.00 % (±0.33) | 0.00 % (±0.00) | 0.67 % (±0.00) | 0.00 % (±0.31) | -0.70 (-0.70 to 0.00) ≈ | 0.00 (-0.74 to +0.70) ≈ | 0.00 (0.00 to +0.70) ≈ | 0.00 × (0.00–1.04) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.00) | 16.8 ms (±0.04) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 1.01 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 1.01 × (0.99–1.01) ≈ | 1.01 × (1.00–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 37.3 ms (±3.25) | 53.9 ms (±1.29) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 18.6 ms (±0.86) | 0.50 × (0.45–0.57) **Infinite** | 0.35 × (0.32–0.37) **Infinite** | +18.6 (+17.7 to +19.7) **PrimeVue** | +18.6 (+17.7 to +19.7) **Element Plus** |
| Main thread: style recalc (lower is better) | 11.8 ms (±0.94) | 29.4 ms (±1.17) | 0.00 ms (±0.00) | 6.47 ms (±0.67) | 24.6 ms (±0.95) | 2.08 × (2.01–2.50) **TanStack** | 0.84 × (0.79–0.90) **Infinite** | +24.6 (+23.8 to +25.9) **PrimeVue** | 3.81 × (3.43–4.43) **Element Plus** |
| Main thread: all tasks (lower is better) | 316 ms (±17.2) | 374 ms (±14.9) | 27.4 ms (±1.91) | 929 ms (±20.5) | 419 ms (±8.29) | 1.33 × (1.24–1.43) **TanStack** | 1.12 × (1.06–1.18) **AG Grid** | 15.3 × (13.4–15.9) **PrimeVue** | 0.45 × (0.44–0.47) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.03 % (±0.46) | 1.87 % (±1.88) | 0.00 % (±0.00) | 1.87 % (±1.09) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 10.1 % (±2.28) | 9.33 % (±9.41) | 0.00 % (±0.00) | 9.33 % (±5.46) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 7.94 % (±1.38) | 15.4 % (±0.89) | 93.3 % (±0.62) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 2.40 % (±0.78) | 9.52 % (±1.59) | 88.9 % (±0.16) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 12.0 rows (±1.92) | 18.0 rows (±0.45) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 66.0 (±1.67) | 52.0 (±2.61) | 75.0 (±0.55) | 61.0 (±2.00) | 73.0 (±1.79) | 1.11 × (1.06–1.16) **Infinite** | 1.40 × (1.26–1.44) **Infinite** | 0.97 × (0.93–1.00) ≈ | 1.20 × (1.15–1.28) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 471 ms (±9.66) | 112 ms (±1.26) | 699 ms (±22.1) | 21.9 ms (±1.01) | 363 ms (±30.8) | 0.77 × (0.72–0.89) **Infinite** | 3.24 × (3.01–3.74) **AG Grid** | 0.52 × (0.48–0.60) **Infinite** | 16.5 × (15.3–19.1) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 662 ms (±15.3) | 125 ms (±2.74) | 868 ms (±12.3) | 30.6 ms (±0.81) | 487 ms (±25.4) | 0.74 × (0.67–0.77) **Infinite** | 3.89 × (3.55–4.07) **AG Grid** | 0.56 × (0.51–0.58) **Infinite** | 15.9 × (14.1–16.4) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 471 ms (±9.66) | 112 ms (±1.26) | 699 ms (±22.1) | 21.9 ms (±1.01) | 363 ms (±30.8) | 0.77 × (0.72–0.89) **Infinite** | 3.24 × (3.01–3.74) **AG Grid** | 0.52 × (0.48–0.60) **Infinite** | 16.5 × (15.3–19.1) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.10 ms (±0.21) | 2.88 ms (±0.23) | 8.71 ms (±0.37) | 6.73 ms (±0.55) | 2.16 ms (±0.09) | 0.53 × (0.50–0.59) **Infinite** | 0.75 × (0.69–0.86) **Infinite** | 0.25 × (0.24–0.28) **Infinite** | 0.32 × (0.29–0.37) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.45 ms (±0.04) | 0.00 ms (±0.00) | 1.12 ms (±0.13) | 16.3 ms (±0.79) | +16.3 (+15.4 to +17.3) **TanStack** | 11.2 × (10.6–12.0) **AG Grid** | +16.3 (+15.4 to +17.3) **PrimeVue** | 14.5 × (11.8–16.0) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2590 ms (±37.9) | 576 ms (±8.81) | 3658 ms (±82.5) | 201 ms (±3.95) | 2036 ms (±99.2) | 0.79 × (0.74–0.83) **Infinite** | 3.54 × (3.33–3.76) **AG Grid** | 0.56 × (0.52–0.60) **Infinite** | 10.1 × (9.35–10.7) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3954 ms (±155) | 5505 ms (±341) | 8592 ms (±481) | 698 ms (±33.8) | 551 ms (±10.3) | 0.14 × (0.13–0.15) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.79 × (0.75–0.86) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 4067 ms (±156) | 5661 ms (±329) | 8792 ms (±458) | 700 ms (±31.7) | 688 ms (±11.6) | 0.17 × (0.16–0.18) **Infinite** | 0.12 × (0.12–0.14) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 0.98 × (0.93–1.05) ≈ |
| Update to settled (median of updates) (lower is better) | 3954 ms (±155) | 5505 ms (±341) | 8592 ms (±481) | 698 ms (±33.8) | 551 ms (±10.3) | 0.14 × (0.13–0.15) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.79 × (0.75–0.86) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 27.2 ms (±11.4) | 14.8 ms (±0.46) | 14.6 ms (±2.53) | 10.6 ms (±0.37) | 9.14 ms (±0.43) | 0.34 × (0.30–1.37) ≈ | 0.62 × (0.56–0.65) **Infinite** | 0.63 × (0.45–0.64) **Infinite** | 0.86 × (0.78–0.89) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 14.7 ms (±7.18) | 0.14 ms (±0.01) | 16.5 ms (±1.15) | 8.25 ms (±0.73) | 19.0 ms (±0.66) | 1.29 × (0.90–4.07) ≈ | 131 × (124–143) **AG Grid** | 1.15 × (1.01–1.20) **PrimeVue** | 2.30 × (2.16–2.76) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 21175 ms (±1237) | 27959 ms (±1706) | 43209 ms (±2350) | 3702 ms (±166) | 2888 ms (±56.4) | 0.14 × (0.13–0.15) **Infinite** | 0.10 × (0.10–0.12) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.78 × (0.72–0.82) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1396 ms (±23.9) | 251 ms (±8.76) | 569 ms (±12.3) | 48.3 ms (±1.08) | 293 ms (±10.2) | 0.21 × (0.20–0.22) **Infinite** | 1.17 × (1.09–1.24) **AG Grid** | 0.52 × (0.50–0.55) **Infinite** | 6.06 × (5.92–6.46) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1556 ms (±45.3) | 265 ms (±8.57) | 711 ms (±21.5) | 56.8 ms (±1.46) | 387 ms (±17.1) | 0.25 × (0.23–0.26) **Infinite** | 1.46 × (1.35–1.54) **AG Grid** | 0.54 × (0.51–0.58) **Infinite** | 6.81 × (6.40–7.20) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1396 ms (±23.9) | 251 ms (±8.76) | 569 ms (±12.3) | 48.3 ms (±1.08) | 293 ms (±10.2) | 0.21 × (0.20–0.22) **Infinite** | 1.17 × (1.09–1.24) **AG Grid** | 0.52 × (0.50–0.55) **Infinite** | 6.06 × (5.92–6.46) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.33 ms (±0.19) | 3.94 ms (±0.27) | 9.54 ms (±2.50) | 5.97 ms (±0.31) | 4.03 ms (±0.22) | 0.93 × (0.88–1.03) ≈ | 1.02 × (0.93–1.15) ≈ | 0.42 × (0.27–0.47) **Infinite** | 0.67 × (0.61–0.75) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.26 ms (±0.08) | 2.91 ms (±0.16) | 7.02 ms (±0.21) | 1.43 ms (±0.12) | 16.7 ms (±0.47) | 13.3 × (11.9–14.1) **TanStack** | 5.74 × (5.17–6.00) **AG Grid** | 2.38 × (2.23–2.48) **PrimeVue** | 11.7 × (9.93–12.2) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6599 ms (±103) | 1528 ms (±53.7) | 2965 ms (±40.9) | 349 ms (±9.67) | 1663 ms (±75.6) | 0.25 × (0.23–0.26) **Infinite** | 1.09 × (0.99–1.12) ≈ | 0.56 × (0.51–0.58) **Infinite** | 4.76 × (4.33–4.93) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1786 ms (±28.6) | 800 ms (±13.5) | 0.45 × (0.43–0.46) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2169 ms (±43.8) | 993 ms (±30.2) | 0.46 × (0.45–0.49) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1786 ms (±28.6) | 800 ms (±13.5) | 0.45 × (0.43–0.46) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.03 ms (±0.04) | 1.17 ms (±0.04) | 0.58 × (0.56–0.62) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 9.73 ms (±0.55) | +9.73 (+9.18 to +10.4) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9412 ms (±167) | 4210 ms (±84.5) | 0.45 × (0.43–0.46) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 490 ms (±83.6) | 144 ms (±28.3) | 831 ms (±217) | 24.4 ms (±1.58) | 517 ms (±46.4) | 1.06 × (0.79–1.18) ≈ | 3.58 × (2.47–4.21) **AG Grid** | 0.62 × (0.41–0.73) **Infinite** | 21.2 × (17.4–22.8) **Element Plus** |
| Update delay, p95 (lower is better) | 545 ms (±10.1) | 104 ms (±3.65) | 654 ms (±38.7) | 16.6 ms (±1.18) | 364 ms (±14.0) | 0.67 × (0.63–0.70) **Infinite** | 3.48 × (3.29–3.80) **AG Grid** | 0.56 × (0.50–0.58) **Infinite** | 21.9 × (20.3–25.2) **Element Plus** |
| Frames committed per second (higher is better) | 1.79 fps (±0.03) | 9.36 fps (±0.33) | 1.25 fps (±0.05) | 57.7 fps (±0.54) | 2.87 fps (±0.13) | 1.61 × (1.48–1.67) **Infinite** | 0.31 × (0.28–0.33) **AG Grid** | 2.30 × (2.11–2.51) **Infinite** | 0.05 × (0.05–0.05) **Element Plus** |
| Gap between frames, p95 (lower is better) | 941 ms (±17.1) | 151 ms (±9.98) | 1274 ms (±45.6) | 30.2 ms (±0.96) | 479 ms (±15.4) | 0.51 × (0.48–0.52) **Infinite** | 3.17 × (2.89–3.46) **AG Grid** | 0.38 × (0.35–0.38) **Infinite** | 15.9 × (15.0–16.9) **Element Plus** |
| Longest gap between frames (lower is better) | 1083 ms (±25.1) | 225 ms (±5.89) | 1472 ms (±47.6) | 85.9 ms (±34.9) | 484 ms (±9.85) | 0.45 × (0.43–0.47) **Infinite** | 2.15 × (2.11–2.27) **AG Grid** | 0.33 × (0.31–0.34) **Infinite** | 5.63 × (3.28–6.16) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4019 ms (±83.6) | 2159 ms (±74.3) | 4460 ms (±217) | 44.0 ms (±32.7) | 3768 ms (±53.4) | 0.94 × (0.90–0.96) **Infinite** | 1.75 × (1.67–1.82) **AG Grid** | 0.84 × (0.77–0.87) **Infinite** | 85.6 × (39.3–176) **Element Plus** |
| Main thread: layout (lower is better) | 5.61 ms (±0.22) | 20.1 ms (±1.33) | 9.75 ms (±0.56) | 148 ms (±8.77) | 5.27 ms (±0.17) | 0.94 × (0.88–0.99) **Infinite** | 0.26 × (0.23–0.28) **Infinite** | 0.54 × (0.50–0.58) **Infinite** | 0.04 × (0.03–0.04) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 9.88 ms (±0.32) | 0.00 ms (±0.00) | 22.3 ms (±1.56) | 38.6 ms (±1.64) | +38.6 (+36.0 to +40.2) **TanStack** | 3.91 × (3.52–4.07) **AG Grid** | +38.6 (+36.0 to +40.2) **PrimeVue** | 1.73 × (1.59–1.94) **Element Plus** |
| Main thread: all tasks (lower is better) | 4486 ms (±86.0) | 4128 ms (±27.9) | 4812 ms (±217) | 2539 ms (±81.4) | 4498 ms (±45.8) | 1.00 × (0.97–1.02) ≈ | 1.09 × (1.07–1.10) **AG Grid** | 0.93 × (0.86–0.96) **Infinite** | 1.77 × (1.74–1.89) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 7110 ms (±1607) | 6059 ms (±590) | 13236 ms (±775) | 817 ms (±198) | 545 ms (±154) | 0.08 × (0.07–0.15) **Infinite** | 0.09 × (0.08–0.15) **Infinite** | 0.04 × (0.04–0.07) **Infinite** | 0.67 × (0.44–1.08) ≈ |
| Update delay, p95 (lower is better) | 3492 ms (±204) | 4750 ms (±304) | 8476 ms (±353) | 656 ms (±31.3) | 586 ms (±29.9) | 0.17 × (0.15–0.18) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.89 × (0.84–1.01) ≈ |
| Frames committed per second (higher is better) | 0.18 fps (±0.02) | 0.10 fps (±0.01) | 0.06 fps (±0.00) | 1.26 fps (±0.08) | 1.77 fps (±0.05) | 9.95 × (9.20–13.3) **Infinite** | 17.8 × (16.8–19.5) **Infinite** | 30.5 × (29.8–32.8) **Infinite** | 1.40 × (1.24–1.46) **Infinite** |
| Gap between frames, p95 (lower is better) | 7028 ms (±342) | 10039 ms (±590) | 17216 ms (±775) | 1261 ms (±74.0) | 704 ms (±41.3) | 0.10 × (0.09–0.11) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.04 × (0.04–0.04) **Infinite** | 0.56 × (0.53–0.64) **Infinite** |
| Longest gap between frames (lower is better) | 7193 ms (±305) | 10039 ms (±590) | 17216 ms (±775) | 1456 ms (±68.2) | 727 ms (±58.8) | 0.10 × (0.09–0.12) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.04 × (0.04–0.05) **Infinite** | 0.50 × (0.48–0.59) **Infinite** |
| Long tasks: total blocking time (lower is better) | 10940 ms (±1585) | 9939 ms (±590) | 17116 ms (±775) | 4447 ms (±177) | 4051 ms (±131) | 0.37 × (0.36–0.54) **Infinite** | 0.41 × (0.37–0.45) **Infinite** | 0.24 × (0.22–0.25) **Infinite** | 0.91 × (0.84–0.97) **Infinite** |
| Main thread: layout (lower is better) | 3.49 ms (±0.65) | 5.75 ms (±0.50) | 6.68 ms (±0.07) | 15.9 ms (±0.97) | 13.8 ms (±0.37) | 3.94 × (3.30–5.78) **TanStack** | 2.39 × (2.01–2.48) **AG Grid** | 2.06 × (2.00–2.13) **PrimeVue** | 0.86 × (0.78–0.92) **Infinite** |
| Main thread: style recalc (lower is better) | 2.19 ms (±0.36) | 0.03 ms (±0.01) | 4.99 ms (±0.54) | 11.0 ms (±0.78) | 27.8 ms (±1.64) | 12.7 × (11.7–19.0) **TanStack** | 1029 × (524–1219) **AG Grid** | 5.57 × (5.17–7.22) **PrimeVue** | 2.53 × (2.24–2.78) **Element Plus** |
| Main thread: all tasks (lower is better) | 11091 ms (±1624) | 10040 ms (±590) | 17230 ms (±845) | 4798 ms (±284) | 4534 ms (±150) | 0.41 × (0.40–0.60) **Infinite** | 0.45 × (0.41–0.49) **Infinite** | 0.26 × (0.24–0.28) **Infinite** | 0.95 × (0.84–1.01) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1158 ms (±27.3) | 349 ms (±75.5) | 765 ms (±28.2) | 73.3 ms (±14.3) | 389 ms (±78.1) | 0.34 × (0.27–0.44) **Infinite** | 1.12 × (0.75–1.47) ≈ | 0.51 × (0.41–0.67) **Infinite** | 5.31 × (4.29–9.37) **Element Plus** |
| Update delay, p95 (lower is better) | 1412 ms (±20.8) | 267 ms (±14.5) | 565 ms (±8.79) | 41.6 ms (±3.16) | 307 ms (±10.1) | 0.22 × (0.21–0.23) **Infinite** | 1.15 × (1.05–1.22) **AG Grid** | 0.54 × (0.52–0.56) **Infinite** | 7.37 × (7.03–8.73) **Element Plus** |
| Frames committed per second (higher is better) | 0.58 fps (±0.00) | 3.51 fps (±0.07) | 1.48 fps (±0.01) | 23.3 fps (±0.47) | 3.25 fps (±0.06) | 5.56 × (5.44–5.72) **Infinite** | 0.92 × (0.88–0.95) **AG Grid** | 2.20 × (2.15–2.26) **Infinite** | 0.14 × (0.13–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2415 ms (±14.9) | 491 ms (±15.1) | 1101 ms (±26.9) | 51.7 ms (±2.05) | 417 ms (±15.0) | 0.17 × (0.16–0.18) **Infinite** | 0.85 × (0.80–0.90) **Infinite** | 0.38 × (0.36–0.39) **Infinite** | 8.08 × (7.62–8.72) **Element Plus** |
| Longest gap between frames (lower is better) | 2502 ms (±16.9) | 509 ms (±10.7) | 1319 ms (±38.9) | 103 ms (±3.81) | 419 ms (±13.5) | 0.17 × (0.16–0.17) **Infinite** | 0.82 × (0.78–0.85) **Infinite** | 0.32 × (0.30–0.33) **Infinite** | 4.05 × (3.84–4.34) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4938 ms (±27.2) | 3526 ms (±50.7) | 4344 ms (±28.2) | 42.6 ms (±5.41) | 3573 ms (±58.3) | 0.72 × (0.71–0.74) **Infinite** | 1.01 × (0.99–1.04) ≈ | 0.82 × (0.80–0.84) **Infinite** | 83.8 × (73.8–102) **Element Plus** |
| Main thread: layout (lower is better) | 2.40 ms (±0.14) | 11.3 ms (±0.21) | 15.9 ms (±0.57) | 94.2 ms (±3.30) | 9.80 ms (±0.44) | 4.08 × (3.76–4.44) **TanStack** | 0.87 × (0.83–0.95) **Infinite** | 0.62 × (0.58–0.67) **Infinite** | 0.10 × (0.10–0.11) **Infinite** |
| Main thread: style recalc (lower is better) | 0.95 ms (±0.02) | 5.52 ms (±0.21) | 10.1 ms (±2.43) | 18.6 ms (±1.72) | 43.7 ms (±1.44) | 46.0 × (44.7–49.3) **TanStack** | 7.91 × (7.42–8.48) **AG Grid** | 4.31 × (2.82–4.62) **PrimeVue** | 2.34 × (2.19–2.76) **Element Plus** |
| Main thread: all tasks (lower is better) | 5154 ms (±27.4) | 4329 ms (±75.9) | 4746 ms (±28.2) | 4047 ms (±14.9) | 4373 ms (±76.7) | 0.85 × (0.83–0.87) **Infinite** | 1.01 × (0.98–1.04) ≈ | 0.92 × (0.90–0.95) **Infinite** | 1.08 × (1.06–1.11) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3393 ms (±61.1) | 1138 ms (±45.4) | 0.34 × (0.32–0.35) **Infinite** |
| Update delay, p95 (lower is better) | 1798 ms (±27.1) | 797 ms (±8.52) | 0.44 × (0.43–0.45) **Infinite** |
| Frames committed per second (higher is better) | 0.41 fps (±0.00) | 1.17 fps (±0.01) | 2.88 × (2.85–2.93) **Infinite** |
| Gap between frames, p95 (lower is better) | 3592 ms (±34.4) | 974 ms (±14.0) | 0.27 × (0.26–0.27) **Infinite** |
| Longest gap between frames (lower is better) | 3790 ms (±37.3) | 993 ms (±18.5) | 0.26 × (0.25–0.27) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7173 ms (±61.1) | 4792 ms (±45.2) | 0.67 × (0.66–0.68) **Infinite** |
| Main thread: layout (lower is better) | 1.19 ms (±0.09) | 1.45 ms (±0.07) | 1.22 × (1.07–1.36) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.3 ms (±0.24) | +11.3 (+11.0 to +11.6) **TanStack** |
| Main thread: all tasks (lower is better) | 7374 ms (±61.1) | 5120 ms (±45.2) | 0.69 × (0.68–0.70) **Infinite** |

# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-17T22:21:35.390Z
- TanStack Table 9.3.1 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.9 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 602 ms (±5.12) | 2162 ms (±29.5) | 884 ms (±22.3) | 45.4 ms (±2.66) | 482 ms (±10.9) | 0.80 × (0.76–0.81) **Infinite** | 0.22 × (0.21–0.23) **Infinite** | 0.55 × (0.52–0.56) **Infinite** | 10.6 × (9.44–10.9) **Element Plus** |
| Time until settled (lower is better) | 602 ms (±5.12) | 2266 ms (±29.6) | 884 ms (±22.3) | 45.4 ms (±2.66) | 493 ms (±11.6) | 0.82 × (0.78–0.84) **Infinite** | 0.22 × (0.21–0.22) **Infinite** | 0.56 × (0.53–0.58) **Infinite** | 10.9 × (9.65–11.1) **Element Plus** |
| Main thread: layout (lower is better) | 3.72 ms (±0.65) | 6.69 ms (±0.40) | 9.40 ms (±1.96) | 4.45 ms (±0.18) | 4.49 ms (±1.54) | 1.20 × (0.90–1.94) ≈ | 0.67 × (0.51–1.08) ≈ | 0.48 × (0.33–0.77) **Infinite** | 1.01 × (0.74–1.62) ≈ |
| Main thread: style recalc (lower is better) | 1.38 ms (±0.25) | 11.6 ms (±0.27) | 6.43 ms (±1.67) | 2.44 ms (±0.04) | 8.21 ms (±0.78) | 5.97 × (3.99–6.69) **TanStack** | 0.71 × (0.58–0.74) **Infinite** | 1.28 × (0.82–1.39) ≈ | 3.37 × (2.74–3.43) **Element Plus** |
| Main thread: all tasks (lower is better) | 604 ms (±5.15) | 2202 ms (±30.2) | 894 ms (±24.8) | 48.6 ms (±2.40) | 523 ms (±14.9) | 0.87 × (0.83–0.89) **Infinite** | 0.24 × (0.23–0.24) **Infinite** | 0.58 × (0.55–0.60) **Infinite** | 10.8 × (9.86–11.1) **Element Plus** |
| Memory retained by grid: total (lower is better) | 303 MB (±0.00) | 659 MB (±0.05) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.30 × (0.30–0.30) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 659 MB (±0.05) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.21) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.14 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.03 × (0.03–0.06) **Infinite** | 2.01 × (1.98–2.01) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3787 ms (±143) | 4024 ms (±329) | 9622 ms (±518) | 934 ms (±64.7) | 1478 ms (±42.5) | 0.39 × (0.36–0.40) **Infinite** | 0.37 × (0.31–0.39) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.58 × (1.39–1.62) **Element Plus** |
| Ascending: click to settled (lower is better) | 3787 ms (±143) | 4024 ms (±329) | 9622 ms (±518) | 934 ms (±64.7) | 1480 ms (±42.4) | 0.39 × (0.36–0.40) **Infinite** | 0.37 × (0.31–0.39) **Infinite** | 0.15 × (0.14–0.16) **Infinite** | 1.58 × (1.39–1.63) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3722 ms (±157) | 4223 ms (±320) | 9627 ms (±541) | 977 ms (±40.1) | 617 ms (±31.2) | 0.17 × (0.15–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.63 × (0.56–0.66) **Infinite** |
| Descending: click to settled (lower is better) | 3722 ms (±157) | 4223 ms (±320) | 9627 ms (±541) | 977 ms (±40.1) | 617 ms (±31.2) | 0.17 × (0.15–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.63 × (0.56–0.66) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 12.9 ms (±0.50) | 182 ms (±11.0) | 975 ms (±43.5) | 28.8 ms (±0.66) | 412 ms (±37.3) | 32.0 × (27.7–35.1) **TanStack** | 2.26 × (1.94–2.52) **AG Grid** | 0.42 × (0.37–0.46) **Infinite** | 14.3 × (12.4–15.6) **Element Plus** |
| Unsort: click to settled (lower is better) | 12.9 ms (±0.50) | 182 ms (±11.0) | 975 ms (±43.5) | 28.8 ms (±0.66) | 696 ms (±38.7) | 54.2 × (49.2–58.3) **TanStack** | 3.82 × (3.40–4.22) **AG Grid** | 0.71 × (0.66–0.77) **Infinite** | 24.1 × (22.4–25.5) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3789 ms (±143) | 4029 ms (±329) | 9636 ms (±519) | 1028 ms (±76.8) | 1498 ms (±44.2) | 0.40 × (0.36–0.41) **Infinite** | 0.37 × (0.32–0.39) **Infinite** | 0.16 × (0.14–0.16) **Infinite** | 1.46 × (1.26–1.50) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 3723 ms (±157) | 4227 ms (±320) | 9638 ms (±542) | 1147 ms (±54.3) | 616 ms (±31.9) | 0.17 × (0.14–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.54 × (0.49–0.59) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 14.2 ms (±1.02) | 185 ms (±11.0) | 985 ms (±43.5) | 30.9 ms (±0.72) | 411 ms (±37.1) | 29.0 × (23.8–32.5) **TanStack** | 2.22 × (1.89–2.50) **AG Grid** | 0.42 × (0.36–0.46) **Infinite** | 13.3 × (11.5–14.5) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3421 ms (±113) | 4761 ms (±205) | 9013 ms (±688) | 656 ms (±21.6) | 612 ms (±12.0) | 0.18 × (0.17–0.18) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.93 × (0.87–0.95) **Infinite** |
| Ascending: click to settled (lower is better) | 3421 ms (±113) | 4761 ms (±205) | 9013 ms (±688) | 656 ms (±21.6) | 615 ms (±12.1) | 0.18 × (0.17–0.18) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.94 × (0.88–0.96) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3274 ms (±167) | 4684 ms (±250) | 9732 ms (±514) | 738 ms (±15.9) | 568 ms (±31.2) | 0.17 × (0.16–0.19) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.77 × (0.75–0.85) **Infinite** |
| Descending: click to settled (lower is better) | 3274 ms (±167) | 4684 ms (±250) | 9732 ms (±514) | 738 ms (±15.9) | 568 ms (±31.2) | 0.17 × (0.16–0.19) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.77 × (0.75–0.85) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 12.3 ms (±0.55) | 185 ms (±3.86) | 991 ms (±43.8) | 29.9 ms (±0.39) | 419 ms (±36.5) | 34.2 × (30.0–38.3) **TanStack** | 2.27 × (1.99–2.54) **AG Grid** | 0.42 × (0.37–0.47) **Infinite** | 14.0 × (12.3–15.7) **Element Plus** |
| Unsort: click to settled (lower is better) | 12.3 ms (±0.55) | 185 ms (±3.86) | 991 ms (±43.8) | 29.9 ms (±0.39) | 696 ms (±36.3) | 56.7 × (51.1–59.4) **TanStack** | 3.77 × (3.41–3.95) **AG Grid** | 0.70 × (0.63–0.75) **Infinite** | 23.3 × (21.1–24.4) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3832 ms (±140) | 4767 ms (±205) | 9033 ms (±688) | 754 ms (±109) | 642 ms (±10.8) | 0.17 × (0.16–0.17) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.85 × (0.72–0.99) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3275 ms (±167) | 4688 ms (±250) | 9745 ms (±516) | 823 ms (±85.1) | 563 ms (±28.8) | 0.17 × (0.16–0.19) **Infinite** | 0.12 × (0.11–0.13) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.68 × (0.61–0.79) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 14.3 ms (±0.55) | 188 ms (±3.96) | 1003 ms (±43.7) | 32.4 ms (±0.64) | 421 ms (±37.1) | 29.5 × (25.7–33.0) **TanStack** | 2.23 × (1.95–2.50) **AG Grid** | 0.42 × (0.37–0.47) **Infinite** | 13.0 × (11.3–14.5) **Element Plus** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 13.5 ms (±0.22) | 24.6 ms (±0.28) | 262 ms (±1.43) | 33.9 ms (±0.88) | 31.4 ms (±0.49) | 2.32 × (2.28–2.39) **TanStack** | 1.28 × (1.25–1.31) **AG Grid** | 0.12 × (0.12–0.12) **Infinite** | 0.93 × (0.90–0.97) **Infinite** |
| Jump to rows painted (worst jump) (lower is better) | 30.8 ms (±1.46) | 61.9 ms (±3.46) | 379 ms (±10.6) | 56.3 ms (±4.80) | 53.4 ms (±3.87) | 1.73 × (1.54–1.88) **TanStack** | 0.86 × (0.74–0.92) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.95 × (0.83–1.08) ≈ |
| Jump to settled (median of jumps) (lower is better) | 13.5 ms (±0.22) | 24.6 ms (±0.28) | 262 ms (±1.43) | 33.9 ms (±0.88) | 31.4 ms (±0.49) | 2.32 × (2.28–2.39) **TanStack** | 1.28 × (1.25–1.31) **AG Grid** | 0.12 × (0.12–0.12) **Infinite** | 0.93 × (0.90–0.97) **Infinite** |
| Main thread, all tasks (all jumps) (lower is better) | 176 ms (±2.36) | 320 ms (±6.23) | 2908 ms (±21.9) | 457 ms (±7.23) | 464 ms (±8.55) | 2.63 × (2.54–2.68) **TanStack** | 1.45 × (1.41–1.51) **AG Grid** | 0.16 × (0.16–0.16) **Infinite** | 1.02 × (0.99–1.05) ≈ |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±21.1) | 64.6 % (±0.37) | 13.3 % (±0.21) | 50.0 % (±0.06) | 81.3 % (±6.90) | 0.81 × (0.66–1.33) ≈ | 1.26 × (1.02–1.27) **Infinite** | 6.13 × (4.97–6.33) **Infinite** | 1.63 × (1.32–1.64) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±21.0) | 33.2 % (±0.71) | 79.7 % (±1.75) | 49.5 % (±0.06) | 18.7 % (±6.90) | +18.7 (-19.8 to +34.1) ≈ | 0.56 × (0.54–1.03) ≈ | 0.23 × (0.23–0.43) **Infinite** | 0.38 × (0.36–0.69) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.18) | 2.19 % (±1.08) | 7.08 % (±1.83) | 0.55 % (±0.12) | 0.00 % (±0.00) | 0.00 (-0.34 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 58.4 fps (±0.95) | 6.00 fps (±0.15) | 59.7 fps (±0.14) | 54.2 fps (±1.29) | 0.90 × (0.87–0.92) **TanStack** | 0.93 × (0.89–0.95) **AG Grid** | 9.03 × (8.67–9.34) **Infinite** | 0.91 × (0.88–0.93) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.8 ms (±0.01) | 318 ms (±7.11) | 16.8 ms (±0.05) | 33.3 ms (±9.03) | 1.98 × (1.00–1.99) **TanStack** | 1.98 × (1.00–1.98) ≈ | 0.10 × (0.05–0.11) **Infinite** | 1.98 × (1.00–1.99) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 66.6 ms (±27.3) | 333 ms (±34.5) | 33.3 ms (±7.39) | 117 ms (±0.04) | 6.95 × (6.94–6.95) **TanStack** | 1.75 × (1.75–6.95) **AG Grid** | 0.35 × (0.29–0.37) **Infinite** | 3.50 × (3.49–6.95) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 1.10 % (±0.74) | 60.0 % (±1.56) | 0.54 % (±0.24) | 5.99 % (±2.02) | +5.99 (+4.09 to +9.26) **TanStack** | +4.88 (+2.99 to +8.15) **AG Grid** | 0.10 × (0.07–0.15) **Infinite** | +5.45 (+3.56 to +8.72) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 13.0 ms (±7.30) | 2437 ms (±49.0) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | -13.0 (-13.6 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 66.8 ms (±1.02) | 328 ms (±4.68) | 92.9 ms (±3.18) | 104 ms (±2.95) | 63.9 ms (±4.45) | 0.96 × (0.93–1.10) ≈ | 0.19 × (0.19–0.22) **Infinite** | 0.69 × (0.65–0.79) **Infinite** | 0.62 × (0.59–0.71) **Infinite** |
| Main thread: style recalc (lower is better) | 33.3 ms (±0.99) | 102 ms (±2.48) | 63.1 ms (±1.20) | 92.9 ms (±2.75) | 193 ms (±11.3) | 5.79 × (5.68–6.55) **TanStack** | 1.89 × (1.86–2.14) **AG Grid** | 3.05 × (3.02–3.45) **PrimeVue** | 2.07 × (1.97–2.35) **Element Plus** |
| Main thread: all tasks (lower is better) | 805 ms (±25.5) | 1340 ms (±44.0) | 3176 ms (±73.7) | 2045 ms (±79.1) | 1583 ms (±63.7) | 1.97 × (1.90–2.12) **TanStack** | 1.18 × (1.11–1.28) **AG Grid** | 0.50 × (0.47–0.54) **Infinite** | 0.77 × (0.73–0.84) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±10.8) | 100 % (±0.00) | 96.8 % (±0.02) | 80.4 % (±0.07) | 95.8 % (±2.75) | 0.96 × (0.90–1.20) ≈ | 0.96 × (0.90–0.96) **AG Grid** | 0.99 × (0.93–0.99) **PrimeVue** | 1.19 × (1.11–1.19) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±10.5) | 0.00 % (±0.00) | 3.23 % (±0.02) | 18.9 % (±0.07) | 4.17 % (±2.75) | +4.17 (-15.0 to +10.4) ≈ | +4.17 (+4.14 to +10.4) **AG Grid** | 1.29 × (1.28–3.23) **PrimeVue** | 0.22 × (0.22–0.55) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.39) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.68 % (±0.00) | 0.00 % (±0.00) | 0.00 (-0.71 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.7 ms (±0.00) | 16.7 ms (±0.00) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (1.00–1.01) ≈ | 1.00 × (0.99–1.01) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 39.3 ms (±2.30) | 57.2 ms (±3.25) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 19.6 ms (±0.54) | 0.50 × (0.45–0.53) **Infinite** | 0.34 × (0.33–0.38) **Infinite** | +19.6 (+19.2 to +20.5) **PrimeVue** | +19.6 (+19.2 to +20.5) **Element Plus** |
| Main thread: style recalc (lower is better) | 11.9 ms (±0.73) | 29.2 ms (±0.66) | 0.00 ms (±0.00) | 7.00 ms (±0.32) | 25.9 ms (±0.66) | 2.18 × (1.94–2.30) **TanStack** | 0.89 × (0.87–0.94) **Infinite** | +25.9 (+25.9 to +27.4) **PrimeVue** | 3.70 × (3.50–4.04) **Element Plus** |
| Main thread: all tasks (lower is better) | 326 ms (±8.63) | 391 ms (±17.3) | 30.1 ms (±4.01) | 930 ms (±15.2) | 429 ms (±8.90) | 1.32 × (1.25–1.37) **TanStack** | 1.10 × (1.08–1.20) **AG Grid** | 14.3 × (11.5–15.9) **PrimeVue** | 0.46 × (0.45–0.48) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 1.79 % (±0.62) | 1.89 % (±0.68) | 0.00 % (±0.00) | 2.40 % (±0.56) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 8.97 % (±3.12) | 9.46 % (±3.41) | 0.00 % (±0.00) | 12.0 % (±2.80) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 7.81 % (±2.71) | 15.1 % (±2.46) | 94.6 % (±0.57) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 2.23 % (±0.62) | 7.88 % (±1.84) | 89.2 % (±0.37) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 11.0 rows (±3.70) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 65.0 (±2.95) | 53.0 (±0.84) | 74.0 (±0.55) | 61.0 (±1.64) | 73.0 (±0.55) | 1.12 × (1.04–1.18) **Infinite** | 1.38 × (1.35–1.40) **Infinite** | 0.99 × (0.97–1.00) ≈ | 1.20 × (1.14–1.22) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 455 ms (±9.44) | 108 ms (±5.61) | 660 ms (±8.43) | 22.2 ms (±1.22) | 358 ms (±24.2) | 0.79 × (0.71–0.84) **Infinite** | 3.31 × (2.98–3.68) **AG Grid** | 0.54 × (0.49–0.58) **Infinite** | 16.1 × (14.2–17.6) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 642 ms (±10.7) | 120 ms (±6.07) | 850 ms (±14.2) | 46.3 ms (±17.6) | 458 ms (±22.2) | 0.71 × (0.66–0.75) **Infinite** | 3.82 × (3.49–4.22) **AG Grid** | 0.54 × (0.50–0.56) **Infinite** | 9.90 × (6.24–15.6) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 455 ms (±9.44) | 108 ms (±5.61) | 660 ms (±8.43) | 22.2 ms (±1.22) | 358 ms (±24.2) | 0.79 × (0.71–0.84) **Infinite** | 3.31 × (2.98–3.68) **AG Grid** | 0.54 × (0.49–0.58) **Infinite** | 16.1 × (14.2–17.6) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.14 ms (±0.29) | 2.61 ms (±0.40) | 8.70 ms (±0.60) | 6.58 ms (±0.97) | 2.15 ms (±0.12) | 0.52 × (0.50–0.60) **Infinite** | 0.82 × (0.64–0.93) **Infinite** | 0.25 × (0.23–0.28) **Infinite** | 0.33 × (0.25–0.36) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.33 ms (±0.12) | 0.00 ms (±0.00) | 1.12 ms (±0.08) | 16.9 ms (±1.09) | +16.9 (+15.7 to +18.7) **TanStack** | 12.7 × (10.7–14.0) **AG Grid** | +16.9 (+15.7 to +18.7) **PrimeVue** | 15.0 × (13.5–16.6) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2487 ms (±41.6) | 555 ms (±29.5) | 3471 ms (±42.4) | 200 ms (±10.5) | 1890 ms (±137) | 0.76 × (0.69–0.82) **Infinite** | 3.40 × (3.09–3.80) **AG Grid** | 0.54 × (0.50–0.59) **Infinite** | 9.46 × (8.29–10.3) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 3847 ms (±231) | 5133 ms (±281) | 8356 ms (±267) | 660 ms (±31.2) | 536 ms (±21.7) | 0.14 × (0.13–0.15) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.81 × (0.77–0.90) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 4093 ms (±226) | 5182 ms (±334) | 8595 ms (±166) | 684 ms (±31.7) | 653 ms (±9.26) | 0.16 × (0.15–0.18) **Infinite** | 0.13 × (0.11–0.13) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 0.96 × (0.93–1.06) ≈ |
| Update to settled (median of updates) (lower is better) | 3847 ms (±231) | 5133 ms (±281) | 8356 ms (±267) | 660 ms (±31.2) | 536 ms (±21.7) | 0.14 × (0.13–0.15) **Infinite** | 0.10 × (0.10–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.81 × (0.77–0.90) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 27.8 ms (±11.8) | 14.6 ms (±0.84) | 15.2 ms (±0.79) | 10.2 ms (±0.27) | 8.22 ms (±0.38) | 0.30 × (0.29–1.42) ≈ | 0.56 × (0.52–0.62) **Infinite** | 0.54 × (0.51–0.60) **Infinite** | 0.80 × (0.76–0.89) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 15.3 ms (±7.03) | 0.16 ms (±0.01) | 17.7 ms (±1.25) | 7.47 ms (±0.73) | 18.6 ms (±0.76) | 1.22 × (0.92–4.47) ≈ | 119 × (112–138) **AG Grid** | 1.06 × (0.98–1.22) ≈ | 2.49 × (2.16–2.77) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 19906 ms (±1114) | 25988 ms (±1448) | 41875 ms (±1211) | 3499 ms (±189) | 2822 ms (±89.0) | 0.14 × (0.13–0.15) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.81 × (0.75–0.87) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1363 ms (±34.3) | 244 ms (±5.57) | 563 ms (±22.7) | 46.9 ms (±1.22) | 282 ms (±11.8) | 0.21 × (0.20–0.22) **Infinite** | 1.16 × (1.11–1.25) **AG Grid** | 0.50 × (0.46–0.54) **Infinite** | 6.01 × (5.69–6.53) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1524 ms (±37.1) | 259 ms (±3.25) | 692 ms (±21.1) | 55.9 ms (±1.39) | 379 ms (±18.2) | 0.25 × (0.24–0.27) **Infinite** | 1.47 × (1.41–1.59) **AG Grid** | 0.55 × (0.52–0.59) **Infinite** | 6.79 × (6.44–7.35) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1363 ms (±34.3) | 244 ms (±5.57) | 563 ms (±22.7) | 46.9 ms (±1.22) | 282 ms (±11.8) | 0.21 × (0.20–0.22) **Infinite** | 1.16 × (1.11–1.25) **AG Grid** | 0.50 × (0.46–0.54) **Infinite** | 6.01 × (5.69–6.53) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.49 ms (±0.44) | 3.90 ms (±0.19) | 9.50 ms (±0.37) | 6.20 ms (±0.51) | 3.95 ms (±0.33) | 0.88 × (0.77–1.04) ≈ | 1.01 × (0.97–1.20) ≈ | 0.42 × (0.39–0.49) **Infinite** | 0.64 × (0.61–0.75) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.32 ms (±0.15) | 2.73 ms (±0.20) | 7.03 ms (±0.18) | 1.35 ms (±0.11) | 17.6 ms (±1.05) | 13.3 × (11.3–15.1) **TanStack** | 6.42 × (5.59–7.15) **AG Grid** | 2.50 × (2.36–2.78) **PrimeVue** | 13.0 × (11.2–14.4) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6306 ms (±171) | 1494 ms (±27.3) | 2960 ms (±121) | 337 ms (±5.37) | 1589 ms (±72.6) | 0.25 × (0.23–0.27) **Infinite** | 1.06 × (0.99–1.13) ≈ | 0.54 × (0.50–0.57) **Infinite** | 4.71 × (4.39–4.99) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1869 ms (±37.7) | 840 ms (±17.5) | 0.45 × (0.43–0.47) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2203 ms (±37.3) | 993 ms (±21.0) | 0.45 × (0.44–0.47) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1869 ms (±37.7) | 840 ms (±17.5) | 0.45 × (0.43–0.47) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.23 ms (±0.16) | 1.23 ms (±0.04) | 0.55 × (0.49–0.60) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 10.8 ms (±0.64) | +10.8 (+9.80 to +11.4) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9725 ms (±193) | 4406 ms (±180) | 0.45 × (0.43–0.48) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 590 ms (±29.4) | 175 ms (±19.1) | 973 ms (±69.6) | 26.1 ms (±1.07) | 499 ms (±140) | 0.85 × (0.58–1.15) ≈ | 2.85 × (1.91–3.87) **AG Grid** | 0.51 × (0.35–0.70) **Infinite** | 19.1 × (13.1–26.0) **Element Plus** |
| Update delay, p95 (lower is better) | 552 ms (±13.3) | 97.8 ms (±5.87) | 673 ms (±15.5) | 16.2 ms (±1.76) | 384 ms (±18.9) | 0.69 × (0.63–0.72) **Infinite** | 3.92 × (3.50–4.08) **AG Grid** | 0.57 × (0.51–0.59) **Infinite** | 23.6 × (20.4–26.8) **Element Plus** |
| Frames committed per second (higher is better) | 1.75 fps (±0.01) | 9.63 fps (±0.44) | 1.21 fps (±0.02) | 57.4 fps (±0.32) | 2.68 fps (±0.08) | 1.53 × (1.47–1.59) **Infinite** | 0.28 × (0.27–0.31) **AG Grid** | 2.21 × (2.13–2.30) **Infinite** | 0.05 × (0.04–0.05) **Element Plus** |
| Gap between frames, p95 (lower is better) | 954 ms (±14.8) | 139 ms (±11.0) | 1335 ms (±15.0) | 29.5 ms (±0.90) | 477 ms (±17.0) | 0.50 × (0.48–0.53) **Infinite** | 3.44 × (2.95–3.64) **AG Grid** | 0.36 × (0.34–0.38) **Infinite** | 16.2 × (15.3–17.1) **Element Plus** |
| Longest gap between frames (lower is better) | 1112 ms (±16.4) | 221 ms (±7.17) | 1548 ms (±14.9) | 87.5 ms (±34.3) | 489 ms (±16.6) | 0.44 × (0.43–0.46) **Infinite** | 2.21 × (2.12–2.39) **AG Grid** | 0.32 × (0.31–0.33) **Infinite** | 5.58 × (3.41–6.91) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4119 ms (±29.4) | 2099 ms (±87.8) | 4602 ms (±69.6) | 42.8 ms (±33.3) | 3802 ms (±138) | 0.92 × (0.88–0.97) **Infinite** | 1.81 × (1.67–1.90) **AG Grid** | 0.83 × (0.79–0.86) **Infinite** | 88.9 × (41.7–198) **Element Plus** |
| Main thread: layout (lower is better) | 5.57 ms (±0.14) | 20.7 ms (±0.65) | 9.87 ms (±0.31) | 153 ms (±5.06) | 5.12 ms (±0.07) | 0.92 × (0.88–0.94) **Infinite** | 0.25 × (0.24–0.26) **Infinite** | 0.52 × (0.50–0.54) **Infinite** | 0.03 × (0.03–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 10.7 ms (±0.41) | 0.00 ms (±0.00) | 23.0 ms (±1.31) | 37.6 ms (±3.49) | +37.6 (+37.1 to +45.3) **TanStack** | 3.50 × (3.44–4.22) **AG Grid** | +37.6 (+37.1 to +45.3) **PrimeVue** | 1.63 × (1.47–1.97) **Element Plus** |
| Main thread: all tasks (lower is better) | 4570 ms (±26.6) | 4155 ms (±19.4) | 4954 ms (±69.6) | 2578 ms (±82.8) | 4480 ms (±140) | 0.98 × (0.94–1.02) ≈ | 1.08 × (1.04–1.12) **AG Grid** | 0.90 × (0.87–0.94) **Infinite** | 1.74 × (1.65–1.81) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 6982 ms (±711) | 5641 ms (±401) | 12485 ms (±482) | 1205 ms (±106) | 879 ms (±46.2) | 0.13 × (0.11–0.14) **Infinite** | 0.16 × (0.14–0.18) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.73 × (0.66–0.85) **Infinite** |
| Update delay, p95 (lower is better) | 3544 ms (±184) | 4527 ms (±255) | 8081 ms (±177) | 618 ms (±14.1) | 564 ms (±11.5) | 0.16 × (0.15–0.17) **Infinite** | 0.12 × (0.12–0.13) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.91 × (0.89–0.94) **Infinite** |
| Frames committed per second (higher is better) | 0.18 fps (±0.01) | 0.10 fps (±0.00) | 0.06 fps (±0.00) | 1.35 fps (±0.03) | 1.85 fps (±0.02) | 10.2 × (9.45–10.9) **Infinite** | 17.8 × (17.1–18.8) **Infinite** | 30.5 × (29.9–32.3) **Infinite** | 1.37 × (1.33–1.40) **Infinite** |
| Gap between frames, p95 (lower is better) | 7129 ms (±327) | 9621 ms (±401) | 16465 ms (±482) | 1165 ms (±16.6) | 684 ms (±12.7) | 0.10 × (0.09–0.10) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.04 × (0.04–0.04) **Infinite** | 0.59 × (0.58–0.60) **Infinite** |
| Longest gap between frames (lower is better) | 7312 ms (±326) | 9621 ms (±401) | 16465 ms (±482) | 1385 ms (±41.3) | 708 ms (±24.3) | 0.10 × (0.10–0.11) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.04 × (0.04–0.05) **Infinite** | 0.51 × (0.50–0.55) **Infinite** |
| Long tasks: total blocking time (lower is better) | 10812 ms (±711) | 9521 ms (±401) | 16365 ms (±482) | 4784 ms (±106) | 4316 ms (±46.1) | 0.40 × (0.37–0.43) **Infinite** | 0.45 × (0.43–0.47) **Infinite** | 0.26 × (0.25–0.27) **Infinite** | 0.90 × (0.88–0.94) **Infinite** |
| Main thread: layout (lower is better) | 3.60 ms (±0.35) | 6.71 ms (±0.64) | 6.58 ms (±0.05) | 17.6 ms (±0.59) | 14.1 ms (±3.94) | 3.93 × (3.36–6.37) **TanStack** | 2.11 × (1.89–3.41) **AG Grid** | 2.15 × (2.11–3.48) **PrimeVue** | 0.80 × (0.77–1.30) ≈ |
| Main thread: style recalc (lower is better) | 2.20 ms (±0.25) | 0.03 ms (±0.00) | 4.26 ms (±0.39) | 12.0 ms (±0.44) | 31.2 ms (±4.39) | 14.2 × (13.4–18.6) **TanStack** | 1116 × (976–1458) **AG Grid** | 7.33 × (6.22–9.59) **PrimeVue** | 2.60 × (2.52–3.39) **Element Plus** |
| Main thread: all tasks (lower is better) | 10963 ms (±620) | 9622 ms (±401) | 16479 ms (±482) | 5280 ms (±130) | 4860 ms (±46.3) | 0.44 × (0.41–0.47) **Infinite** | 0.51 × (0.48–0.53) **Infinite** | 0.29 × (0.28–0.30) **Infinite** | 0.92 × (0.91–0.97) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1027 ms (±604) | 409 ms (±66.1) | 633 ms (±144) | 56.0 ms (±12.4) | 383 ms (±73.4) | 0.37 × (0.16–0.43) **Infinite** | 0.94 × (0.65–1.25) ≈ | 0.61 × (0.40–0.70) **Infinite** | 6.84 × (4.89–10.0) **Element Plus** |
| Update delay, p95 (lower is better) | 1371 ms (±9.96) | 257 ms (±6.89) | 550 ms (±18.8) | 39.1 ms (±1.11) | 290 ms (±8.08) | 0.21 × (0.20–0.22) **Infinite** | 1.13 × (1.07–1.17) **AG Grid** | 0.53 × (0.49–0.54) **Infinite** | 7.41 × (7.15–7.81) **Element Plus** |
| Frames committed per second (higher is better) | 0.60 fps (±0.01) | 3.65 fps (±0.06) | 1.52 fps (±0.04) | 24.9 fps (±0.26) | 3.44 fps (±0.06) | 5.73 × (5.45–5.88) **Infinite** | 0.94 × (0.92–0.97) **AG Grid** | 2.27 × (2.23–2.42) **Infinite** | 0.14 × (0.14–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2363 ms (±46.6) | 429 ms (±33.3) | 1070 ms (±25.8) | 45.9 ms (±1.74) | 387 ms (±8.24) | 0.16 × (0.16–0.17) **Infinite** | 0.90 × (0.82–0.99) **Infinite** | 0.36 × (0.35–0.38) **Infinite** | 8.45 × (8.06–8.88) **Element Plus** |
| Longest gap between frames (lower is better) | 2456 ms (±30.9) | 494 ms (±9.61) | 1284 ms (±30.0) | 102 ms (±3.98) | 398 ms (±12.7) | 0.16 × (0.16–0.17) **Infinite** | 0.81 × (0.78–0.84) **Infinite** | 0.31 × (0.30–0.33) **Infinite** | 3.91 × (3.65–4.13) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4807 ms (±581) | 3536 ms (±66.0) | 4212 ms (±144) | 35.3 ms (±21.4) | 3512 ms (±72.6) | 0.73 × (0.58–0.74) **Infinite** | 0.99 × (0.96–1.03) ≈ | 0.83 × (0.77–0.85) **Infinite** | 99.4 × (43.1–112) **Element Plus** |
| Main thread: layout (lower is better) | 2.36 ms (±0.33) | 11.6 ms (±3.86) | 14.9 ms (±2.77) | 82.9 ms (±2.74) | 10.2 ms (±0.30) | 4.33 × (3.34–4.58) **TanStack** | 0.89 × (0.50–0.92) **Infinite** | 0.69 × (0.48–0.71) **Infinite** | 0.12 × (0.11–0.13) **Infinite** |
| Main thread: style recalc (lower is better) | 0.94 ms (±0.06) | 5.77 ms (±0.20) | 9.10 ms (±0.62) | 13.8 ms (±0.98) | 47.2 ms (±0.36) | 50.1 × (45.4–52.4) **TanStack** | 8.18 × (7.77–8.47) **AG Grid** | 5.18 × (4.65–5.46) **PrimeVue** | 3.41 × (2.96–3.49) **Element Plus** |
| Main thread: all tasks (lower is better) | 5008 ms (±609) | 4390 ms (±66.3) | 4614 ms (±144) | 4029 ms (±12.7) | 4367 ms (±73.7) | 0.87 × (0.69–0.89) **Infinite** | 0.99 × (0.96–1.02) ≈ | 0.95 × (0.89–0.96) **Infinite** | 1.08 × (1.06–1.10) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3492 ms (±744) | 1256 ms (±79.6) | 0.36 × (0.32–0.67) **Infinite** |
| Update delay, p95 (lower is better) | 1848 ms (±50.3) | 815 ms (±11.5) | 0.44 × (0.42–0.45) **Infinite** |
| Frames committed per second (higher is better) | 0.40 fps (±0.03) | 1.15 fps (±0.02) | 2.88 × (2.82–3.35) **Infinite** |
| Gap between frames, p95 (lower is better) | 3678 ms (±131) | 998 ms (±15.5) | 0.27 × (0.26–0.28) **Infinite** |
| Longest gap between frames (lower is better) | 3879 ms (±101) | 1008 ms (±17.2) | 0.26 × (0.25–0.27) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7271 ms (±721) | 4910 ms (±75.5) | 0.68 × (0.65–0.86) **Infinite** |
| Main thread: layout (lower is better) | 1.12 ms (±0.15) | 1.48 ms (±0.06) | 1.33 × (1.23–1.82) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.4 ms (±7.40) | +11.4 (+11.2 to +27.9) **TanStack** |
| Main thread: all tasks (lower is better) | 7473 ms (±744) | 5239 ms (±81.4) | 0.70 × (0.68–0.89) **Infinite** |

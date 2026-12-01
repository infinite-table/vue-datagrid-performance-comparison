# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-01T02:48:38.014Z
- TanStack Table 9.3.1 · AG Grid 36.3.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.9 · Infinite Table 11.0.2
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

Mount the grid with all the rows (data already in memory). "Visible" = from setState to the end of the first frame committed with the whole viewport (first/last visible row and column) showing the right content. "Settled" = until the first frame committed after the grid's last DOM mutation. Memory is the JS heap retained by the grid after GC (heap after mount - heap before mount).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Time to first rows painted (lower is better) | 582 ms (±43.7) | 2355 ms (±63.8) | 839 ms (±29.1) | 46.7 ms (±3.69) | 632 ms (±45.0) | 1.09 × (0.90–1.18) ≈ | 0.27 × (0.23–0.28) **Infinite** | 0.75 × (0.65–0.79) **Infinite** | 13.5 × (11.0–14.2) **Element Plus** |
| Time until settled (lower is better) | 582 ms (±43.7) | 2459 ms (±63.7) | 839 ms (±29.1) | 46.7 ms (±3.69) | 645 ms (±45.8) | 1.11 × (0.92–1.20) ≈ | 0.26 × (0.23–0.27) **Infinite** | 0.77 × (0.66–0.81) **Infinite** | 13.8 × (11.3–14.5) **Element Plus** |
| Main thread: layout (lower is better) | 3.95 ms (±0.88) | 8.08 ms (±3.44) | 15.7 ms (±0.44) | 4.67 ms (±0.22) | 3.93 ms (±0.64) | 0.99 × (0.67–1.31) ≈ | 0.49 × (0.25–0.64) **Infinite** | 0.25 × (0.23–0.33) **Infinite** | 0.84 × (0.76–1.11) ≈ |
| Main thread: style recalc (lower is better) | 2.15 ms (±0.82) | 12.1 ms (±0.13) | 12.0 ms (±0.83) | 3.09 ms (±0.12) | 7.45 ms (±1.13) | 3.47 × (2.04–4.59) **TanStack** | 0.62 × (0.55–0.79) **Infinite** | 0.62 × (0.54–0.80) **Infinite** | 2.41 × (2.16–3.10) **Element Plus** |
| Main thread: all tasks (lower is better) | 585 ms (±48.7) | 2388 ms (±74.2) | 919 ms (±26.5) | 50.9 ms (±3.04) | 669 ms (±59.8) | 1.14 × (0.94–1.25) ≈ | 0.28 × (0.24–0.30) **Infinite** | 0.73 × (0.62–0.79) **Infinite** | 13.1 × (10.9–14.3) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 670 MB (±0.01) | 21.6 MB (±0.00) | 2.77 MB (±0.00) | 90.8 MB (±0.01) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.20) **PrimeVue** | 32.8 × (32.8–32.8) **Element Plus** |
| DOM elements in grid (lower is better) | 352 (±0.00) | 637 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.95 × (0.95–0.95) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3310 ms (±297) | 3276 ms (±421) | 7876 ms (±1544) | 850 ms (±168) | 1325 ms (±296) | 0.40 × (0.35–0.59) **Infinite** | 0.40 × (0.32–0.60) **Infinite** | 0.17 × (0.12–0.25) **Infinite** | 1.56 × (1.11–2.32) **Element Plus** |
| Ascending: click to settled (lower is better) | 3310 ms (±297) | 3276 ms (±421) | 7876 ms (±1544) | 850 ms (±168) | 1328 ms (±296) | 0.40 × (0.35–0.60) **Infinite** | 0.41 × (0.32–0.60) **Infinite** | 0.17 × (0.12–0.25) **Infinite** | 1.56 × (1.11–2.32) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3405 ms (±460) | 3356 ms (±192) | 7535 ms (±1677) | 828 ms (±213) | 1470 ms (±288) | 0.43 × (0.34–0.60) **Infinite** | 0.44 × (0.39–0.61) **Infinite** | 0.20 × (0.13–0.27) **Infinite** | 1.77 × (1.14–2.48) **Element Plus** |
| Descending: click to settled (lower is better) | 3405 ms (±460) | 3356 ms (±192) | 7535 ms (±1677) | 828 ms (±213) | 1470 ms (±288) | 0.43 × (0.34–0.60) **Infinite** | 0.44 × (0.39–0.61) **Infinite** | 0.20 × (0.13–0.27) **Infinite** | 1.77 × (1.14–2.48) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3317 ms (±297) | 3282 ms (±422) | 7893 ms (±1544) | 877 ms (±242) | 1351 ms (±306) | 0.41 × (0.35–0.61) **Infinite** | 0.41 × (0.32–0.61) **Infinite** | 0.17 × (0.12–0.26) **Infinite** | 1.54 × (0.97–2.30) ≈ |
| Descending: main thread, all tasks (lower is better) | 3406 ms (±460) | 3359 ms (±193) | 7551 ms (±1678) | 887 ms (±294) | 1462 ms (±293) | 0.43 × (0.34–0.61) **Infinite** | 0.44 × (0.39–0.61) **Infinite** | 0.19 × (0.13–0.27) **Infinite** | 1.65 × (0.97–2.32) ≈ |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3293 ms (±427) | 4194 ms (±607) | 7555 ms (±1397) | 611 ms (±78.0) | 512 ms (±78.7) | 0.16 × (0.14–0.22) **Infinite** | 0.12 × (0.10–0.17) **Infinite** | 0.07 × (0.05–0.09) **Infinite** | 0.84 × (0.67–1.11) ≈ |
| Ascending: click to settled (lower is better) | 3293 ms (±427) | 4194 ms (±607) | 7555 ms (±1397) | 611 ms (±78.0) | 516 ms (±78.8) | 0.16 × (0.14–0.22) **Infinite** | 0.12 × (0.10–0.18) **Infinite** | 0.07 × (0.05–0.10) **Infinite** | 0.84 × (0.67–1.11) ≈ |
| Descending: click to sorted rows painted (lower is better) | 3030 ms (±342) | 4181 ms (±705) | 8217 ms (±1299) | 675 ms (±85.9) | 538 ms (±76.4) | 0.18 × (0.15–0.23) **Infinite** | 0.13 × (0.11–0.19) **Infinite** | 0.07 × (0.05–0.09) **Infinite** | 0.80 × (0.69–1.05) ≈ |
| Descending: click to settled (lower is better) | 3030 ms (±342) | 4181 ms (±705) | 8217 ms (±1299) | 675 ms (±85.9) | 538 ms (±76.4) | 0.18 × (0.15–0.23) **Infinite** | 0.13 × (0.11–0.19) **Infinite** | 0.07 × (0.05–0.09) **Infinite** | 0.80 × (0.69–1.05) ≈ |
| Ascending: main thread, all tasks (lower is better) | 3719 ms (±358) | 4199 ms (±608) | 7573 ms (±1392) | 794 ms (±110) | 533 ms (±82.4) | 0.14 × (0.14–0.19) **Infinite** | 0.13 × (0.11–0.18) **Infinite** | 0.07 × (0.06–0.10) **Infinite** | 0.67 × (0.57–0.90) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3031 ms (±343) | 4185 ms (±706) | 8265 ms (±1309) | 753 ms (±56.2) | 533 ms (±77.3) | 0.18 × (0.15–0.23) **Infinite** | 0.13 × (0.11–0.19) **Infinite** | 0.06 × (0.05–0.08) **Infinite** | 0.71 × (0.61–0.90) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 13.2 ms (±0.53) | 25.3 ms (±1.04) | 229 ms (±5.70) | 30.9 ms (±1.05) | 28.3 ms (±1.55) | 2.15 × (2.04–2.43) **TanStack** | 1.12 × (1.04–1.24) **AG Grid** | 0.12 × (0.12–0.14) **Infinite** | 0.92 × (0.86–1.01) ≈ |
| Jump to rows painted (worst jump) (lower is better) | 31.4 ms (±1.59) | 55.7 ms (±7.44) | 352 ms (±9.57) | 51.9 ms (±1.87) | 47.7 ms (±10.1) | 1.52 × (1.37–2.20) **TanStack** | 0.86 × (0.66–1.24) ≈ | 0.14 × (0.13–0.20) **Infinite** | 0.92 × (0.84–1.33) ≈ |
| Jump to settled (median of jumps) (lower is better) | 13.2 ms (±0.53) | 25.3 ms (±1.04) | 229 ms (±5.70) | 30.9 ms (±1.05) | 28.3 ms (±1.55) | 2.15 × (2.04–2.43) **TanStack** | 1.12 × (1.04–1.24) **AG Grid** | 0.12 × (0.12–0.14) **Infinite** | 0.92 × (0.86–1.01) ≈ |
| Main thread, all tasks (all jumps) (lower is better) | 172 ms (±5.45) | 292 ms (±15.7) | 2634 ms (±46.0) | 418 ms (±8.26) | 422 ms (±11.2) | 2.46 × (2.26–2.48) **TanStack** | 1.44 × (1.30–1.47) **AG Grid** | 0.16 × (0.15–0.16) **Infinite** | 1.01 × (0.95–1.05) ≈ |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±11.4) | 65.3 % (±7.72) | 15.3 % (±0.84) | 49.9 % (±0.14) | 80.9 % (±4.51) | 0.81 × (0.76–1.06) ≈ | 1.24 × (1.16–1.65) **Infinite** | 5.28 × (4.89–5.77) **Infinite** | 1.62 × (1.52–1.73) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±11.2) | 33.9 % (±7.82) | 79.9 % (±1.19) | 49.3 % (±0.14) | 19.1 % (±4.48) | +19.1 (-3.87 to +23.9) ≈ | 0.56 × (0.29–0.70) **Infinite** | 0.24 × (0.17–0.30) **Infinite** | 0.39 × (0.27–0.48) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.24) | 1.10 % (±0.58) | 4.35 % (±1.13) | 0.82 % (±0.28) | 0.00 % (±0.32) | 0.00 (-0.45 to +0.59) ≈ | 0.00 × (0.00–1.63) ≈ | 0.00 × (0.00–0.15) **Infinite** | 0.00 × (0.00–1.02) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 59.4 fps (±0.58) | 6.77 fps (±0.27) | 59.4 fps (±0.32) | 55.2 fps (±1.98) | 0.92 × (0.86–0.95) **TanStack** | 0.93 × (0.87–0.96) **AG Grid** | 8.15 × (7.62–8.58) **Infinite** | 0.93 × (0.87–0.96) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.05) | 282 ms (±15.2) | 16.8 ms (±0.04) | 16.8 ms (±7.39) | 1.01 × (1.00–1.99) ≈ | 1.00 × (0.99–1.98) ≈ | 0.06 × (0.06–0.12) **Infinite** | 1.00 × (0.99–1.98) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 33.4 ms (±21.7) | 283 ms (±36.2) | 33.4 ms (±0.05) | 117 ms (±14.9) | 6.94 × (4.96–6.95) **TanStack** | 3.49 × (1.75–6.94) **AG Grid** | 0.41 × (0.29–0.44) **Infinite** | 3.49 × (2.49–3.50) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 1.09 % (±0.60) | 61.9 % (±2.38) | 1.07 % (±0.55) | 4.68 % (±3.15) | +4.68 (+2.26 to +10.6) **TanStack** | +3.59 (+1.17 to +9.54) **AG Grid** | 0.08 × (0.04–0.17) **Infinite** | 4.37 × (2.11–9.93) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±4.29) | 2178 ms (±45.9) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (-9.59 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 77.5 ms (±10.2) | 356 ms (±16.2) | 106 ms (±3.90) | 107 ms (±12.4) | 68.7 ms (±7.31) | 0.89 × (0.78–1.19) ≈ | 0.19 × (0.18–0.23) **Infinite** | 0.65 × (0.59–0.76) **Infinite** | 0.64 × (0.52–0.75) **Infinite** |
| Main thread: style recalc (lower is better) | 41.7 ms (±4.15) | 119 ms (±12.6) | 73.8 ms (±2.00) | 102 ms (±8.75) | 185 ms (±16.8) | 4.44 × (3.99–5.65) **TanStack** | 1.55 × (1.34–1.93) **AG Grid** | 2.50 × (2.43–2.95) **PrimeVue** | 1.82 × (1.55–2.15) **Element Plus** |
| Main thread: all tasks (lower is better) | 873 ms (±97.3) | 1582 ms (±121) | 3114 ms (±60.7) | 2067 ms (±141) | 1484 ms (±129) | 1.70 × (1.53–2.20) **TanStack** | 0.94 × (0.87–1.15) ≈ | 0.48 × (0.46–0.55) **Infinite** | 0.72 × (0.64–0.84) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 100 % (±8.82) | 100 % (±7.68) | 97.5 % (±0.37) | 80.3 % (±0.06) | 89.5 % (±0.42) | 0.90 × (0.89–1.11) ≈ | 0.90 × (0.89–1.08) ≈ | 0.92 × (0.91–0.93) **PrimeVue** | 1.12 × (1.11–1.12) **Infinite** |
| Frames presented without main-thread update (lower is better) | 0.00 % (±8.50) | 0.00 % (±7.01) | 2.46 % (±0.37) | 19.0 % (±0.06) | 10.4 % (±0.29) | +10.4 (-8.60 to +10.5) ≈ | +10.4 (-5.25 to +10.5) ≈ | 4.24 × (3.18–4.27) **PrimeVue** | 0.55 × (0.51–0.55) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.31) | 0.00 % (±0.67) | 0.00 % (±0.00) | 0.68 % (±0.00) | 0.00 % (±0.31) | 0.00 (-0.70 to +0.68) ≈ | 0.00 (-1.49 to +0.68) ≈ | 0.00 (0.00 to +0.68) ≈ | 0.00 × (0.00–1.01) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.7 ms (±0.04) | 16.8 ms (±0.04) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 1.00 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 45.3 ms (±6.20) | 65.2 ms (±5.95) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 18.9 ms (±1.60) | 0.42 × (0.38–0.56) **Infinite** | 0.29 × (0.28–0.35) **Infinite** | +18.9 (+18.0 to +22.1) **PrimeVue** | +18.9 (+18.0 to +22.1) **Element Plus** |
| Main thread: style recalc (lower is better) | 14.2 ms (±1.67) | 32.8 ms (±1.78) | 0.00 ms (±0.00) | 8.24 ms (±2.18) | 24.3 ms (±1.54) | 1.71 × (1.61–2.27) **TanStack** | 0.74 × (0.68–0.82) **Infinite** | +24.3 (+22.9 to +27.0) **PrimeVue** | 2.95 × (2.01–3.74) **Element Plus** |
| Main thread: all tasks (lower is better) | 344 ms (±39.8) | 420 ms (±37.0) | 16.2 ms (±9.55) | 876 ms (±57.7) | 371 ms (±20.0) | 1.08 × (0.99–1.37) ≈ | 0.88 × (0.85–1.08) ≈ | 22.9 × (9.78–25.3) **PrimeVue** | 0.42 × (0.37–0.47) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 3.33 % (±0.58) | 2.54 % (±0.66) | 0.00 % (±0.00) | 2.37 % (±0.69) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 16.7 % (±2.89) | 12.7 % (±3.29) | 0.00 % (±0.00) | 11.8 % (±3.44) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 6.35 % (±3.81) | 15.8 % (±1.60) | 93.4 % (±0.68) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 2.21 % (±1.70) | 7.21 % (±1.47) | 89.1 % (±0.66) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 11.0 rows (±6.22) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 66.0 (±3.83) | 55.0 (±1.14) | 75.0 (±0.84) | 61.0 (±2.86) | 72.0 (±0.84) | 1.09 × (1.04–1.22) **Infinite** | 1.31 × (1.26–1.33) **Infinite** | 0.96 × (0.95–0.97) **PrimeVue** | 1.18 × (1.13–1.26) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 373 ms (±9.47) | 89.0 ms (±2.04) | 585 ms (±45.7) | 18.8 ms (±0.45) | 263 ms (±20.9) | 0.70 × (0.63–0.77) **Infinite** | 2.95 × (2.63–3.23) **AG Grid** | 0.45 × (0.39–0.49) **Infinite** | 13.9 × (12.4–15.3) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 551 ms (±11.6) | 104 ms (±3.24) | 735 ms (±33.3) | 27.4 ms (±0.89) | 349 ms (±27.5) | 0.63 × (0.58–0.70) **Infinite** | 3.37 × (3.08–3.75) **AG Grid** | 0.48 × (0.43–0.53) **Infinite** | 12.7 × (11.6–14.4) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 373 ms (±9.47) | 89.0 ms (±2.04) | 585 ms (±45.7) | 18.8 ms (±0.45) | 263 ms (±20.9) | 0.70 × (0.63–0.77) **Infinite** | 2.95 × (2.63–3.23) **AG Grid** | 0.45 × (0.39–0.49) **Infinite** | 13.9 × (12.4–15.3) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.12 ms (±0.29) | 3.19 ms (±0.08) | 9.77 ms (±0.98) | 5.79 ms (±0.88) | 2.13 ms (±0.26) | 0.52 × (0.48–0.66) **Infinite** | 0.67 × (0.65–0.85) **Infinite** | 0.22 × (0.19–0.28) **Infinite** | 0.37 × (0.28–0.47) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.60 ms (±0.06) | 0.00 ms (±0.00) | 0.94 ms (±0.03) | 17.2 ms (±2.18) | +17.2 (+16.3 to +21.7) **TanStack** | 10.7 × (9.82–13.5) **AG Grid** | +17.2 (+16.3 to +21.7) **PrimeVue** | 18.2 × (17.1–22.9) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2065 ms (±43.3) | 464 ms (±7.94) | 3079 ms (±223) | 168 ms (±1.63) | 1363 ms (±85.4) | 0.66 × (0.61–0.72) **Infinite** | 2.94 × (2.72–3.22) **AG Grid** | 0.44 × (0.39–0.48) **Infinite** | 8.14 × (7.53–8.81) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 4405 ms (±363) | 5202 ms (±343) | 8660 ms (±606) | 671 ms (±27.2) | 514 ms (±13.1) | 0.12 × (0.10–0.12) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.77 × (0.73–0.82) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 5115 ms (±319) | 5351 ms (±308) | 8883 ms (±316) | 681 ms (±50.2) | 611 ms (±71.8) | 0.12 × (0.10–0.14) **Infinite** | 0.11 × (0.10–0.13) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.90 × (0.76–1.05) ≈ |
| Update to settled (median of updates) (lower is better) | 4405 ms (±363) | 5202 ms (±343) | 8660 ms (±606) | 671 ms (±27.2) | 514 ms (±13.1) | 0.12 × (0.10–0.12) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.77 × (0.73–0.82) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 7.23 ms (±11.2) | 15.6 ms (±0.59) | 16.0 ms (±1.31) | 10.3 ms (±0.32) | 9.09 ms (±0.26) | 1.26 × (0.33–1.46) ≈ | 0.58 × (0.55–0.61) **Infinite** | 0.57 × (0.52–0.63) **Infinite** | 0.88 × (0.86–0.93) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 5.47 ms (±6.94) | 0.15 ms (±0.01) | 17.6 ms (±2.01) | 8.68 ms (±0.79) | 19.6 ms (±2.22) | 3.58 × (0.94–4.43) ≈ | 132 × (119–163) **AG Grid** | 1.11 × (0.89–1.37) ≈ | 2.26 × (1.95–2.78) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 23741 ms (±511) | 26435 ms (±1617) | 42913 ms (±2441) | 3554 ms (±194) | 2716 ms (±117) | 0.11 × (0.10–0.12) **Infinite** | 0.10 × (0.09–0.12) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.76 × (0.69–0.83) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1412 ms (±39.9) | 293 ms (±17.1) | 534 ms (±21.5) | 36.4 ms (±1.19) | 269 ms (±14.2) | 0.19 × (0.18–0.21) **Infinite** | 0.92 × (0.81–1.00) ≈ | 0.50 × (0.48–0.55) **Infinite** | 7.39 × (7.00–8.08) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1562 ms (±36.5) | 343 ms (±30.5) | 660 ms (±27.7) | 43.3 ms (±1.34) | 344 ms (±24.5) | 0.22 × (0.21–0.25) **Infinite** | 1.00 × (0.92–1.19) ≈ | 0.52 × (0.49–0.59) **Infinite** | 7.95 × (7.45–8.97) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1412 ms (±39.9) | 293 ms (±17.1) | 534 ms (±21.5) | 36.4 ms (±1.19) | 269 ms (±14.2) | 0.19 × (0.18–0.21) **Infinite** | 0.92 × (0.81–1.00) ≈ | 0.50 × (0.48–0.55) **Infinite** | 7.39 × (7.00–8.08) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.42 ms (±0.31) | 5.90 ms (±0.19) | 11.4 ms (±0.46) | 5.91 ms (±0.56) | 4.45 ms (±0.09) | 1.01 × (0.91–1.10) ≈ | 0.75 × (0.72–0.80) **Infinite** | 0.39 × (0.37–0.41) **Infinite** | 0.75 × (0.64–0.81) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.32 ms (±0.14) | 0.72 ms (±0.07) | 7.32 ms (±0.29) | 1.62 ms (±0.09) | 18.5 ms (±0.84) | 14.1 × (11.7–15.0) **TanStack** | 25.7 × (24.0–32.0) **AG Grid** | 2.53 × (2.38–2.73) **PrimeVue** | 11.5 × (10.6–12.5) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6583 ms (±111) | 1844 ms (±91.7) | 2774 ms (±78.0) | 286 ms (±39.6) | 1457 ms (±79.9) | 0.22 × (0.20–0.23) **Infinite** | 0.79 × (0.71–0.87) **Infinite** | 0.53 × (0.48–0.55) **Infinite** | 5.10 × (4.13–5.49) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1763 ms (±33.5) | 931 ms (±28.2) | 0.53 × (0.52–0.56) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2143 ms (±67.4) | 1126 ms (±34.9) | 0.53 × (0.49–0.54) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1763 ms (±33.5) | 931 ms (±28.2) | 0.53 × (0.52–0.56) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.27 ms (±0.20) | 1.31 ms (±0.05) | 0.58 × (0.52–0.66) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 11.1 ms (±0.34) | +11.1 (+10.5 to +11.4) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9187 ms (±192) | 4927 ms (±155) | 0.54 × (0.51–0.56) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 564 ms (±242) | 165 ms (±28.5) | 1164 ms (±246) | 28.7 ms (±4.50) | 546 ms (±101) | 0.97 × (0.56–1.65) ≈ | 3.31 × (2.83–5.54) **AG Grid** | 0.47 × (0.33–0.66) **Infinite** | 19.1 × (13.9–25.2) **Element Plus** |
| Update delay, p95 (lower is better) | 476 ms (±17.9) | 104 ms (±11.0) | 715 ms (±30.1) | 16.6 ms (±3.02) | 423 ms (±84.2) | 0.89 × (0.61–1.05) ≈ | 4.06 × (2.77–5.02) **AG Grid** | 0.59 × (0.40–0.71) **Infinite** | 25.5 × (17.4–33.1) **Element Plus** |
| Frames committed per second (higher is better) | 2.06 fps (±0.04) | 9.55 fps (±0.73) | 1.17 fps (±0.06) | 56.7 fps (±0.77) | 2.46 fps (±0.61) | 1.19 × (0.97–1.70) ≈ | 0.26 × (0.19–0.37) **AG Grid** | 2.11 × (1.68–3.00) **Infinite** | 0.04 × (0.03–0.06) **Element Plus** |
| Gap between frames, p95 (lower is better) | 833 ms (±15.3) | 171 ms (±17.7) | 1361 ms (±45.0) | 30.4 ms (±0.65) | 516 ms (±89.0) | 0.62 × (0.48–0.74) **Infinite** | 3.01 × (2.31–4.03) **AG Grid** | 0.38 × (0.29–0.46) **Infinite** | 17.0 × (13.0–20.3) **Element Plus** |
| Longest gap between frames (lower is better) | 1005 ms (±30.6) | 218 ms (±13.1) | 1566 ms (±52.5) | 84.6 ms (±44.0) | 551 ms (±109) | 0.55 × (0.40–0.68) **Infinite** | 2.53 × (1.83–3.33) **AG Grid** | 0.35 × (0.25–0.43) **Infinite** | 6.51 × (3.18–8.15) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4043 ms (±216) | 2078 ms (±153) | 4794 ms (±245) | 34.6 ms (±47.9) | 3927 ms (±145) | 0.97 × (0.89–1.03) ≈ | 1.89 × (1.77–2.17) **AG Grid** | 0.82 × (0.75–0.87) **Infinite** | 114 × (35.2–279) **Element Plus** |
| Main thread: layout (lower is better) | 7.15 ms (±0.16) | 25.8 ms (±1.21) | 11.7 ms (±0.49) | 192 ms (±14.5) | 5.28 ms (±1.05) | 0.74 × (0.58–0.95) **Infinite** | 0.20 × (0.15–0.26) **Infinite** | 0.45 × (0.36–0.58) **Infinite** | 0.03 × (0.02–0.04) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.6 ms (±0.65) | 0.00 ms (±0.00) | 38.5 ms (±4.01) | 37.5 ms (±8.98) | +37.5 (+30.1 to +52.1) **TanStack** | 2.98 × (2.26–4.15) **AG Grid** | +37.5 (+30.1 to +52.1) **PrimeVue** | 0.97 × (0.69–1.35) ≈ |
| Main thread: all tasks (lower is better) | 4560 ms (±238) | 4145 ms (±28.5) | 5145 ms (±245) | 2807 ms (±160) | 4528 ms (±104) | 0.99 × (0.92–1.05) ≈ | 1.09 × (1.07–1.14) **AG Grid** | 0.88 × (0.82–0.93) **Infinite** | 1.61 × (1.47–1.70) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 8201 ms (±1535) | 5908 ms (±726) | 11975 ms (±1851) | 1102 ms (±230) | 877 ms (±251) | 0.11 × (0.07–0.18) **Infinite** | 0.15 × (0.10–0.22) **Infinite** | 0.07 × (0.05–0.11) **Infinite** | 0.80 × (0.51–1.52) ≈ |
| Update delay, p95 (lower is better) | 3861 ms (±301) | 4525 ms (±407) | 7863 ms (±886) | 658 ms (±50.5) | 557 ms (±56.0) | 0.14 × (0.12–0.16) **Infinite** | 0.12 × (0.10–0.15) **Infinite** | 0.07 × (0.06–0.09) **Infinite** | 0.85 × (0.72–0.98) **Infinite** |
| Frames committed per second (higher is better) | 0.15 fps (±0.03) | 0.10 fps (±0.01) | 0.06 fps (±0.01) | 1.27 fps (±0.09) | 1.79 fps (±0.21) | 12.2 × (10.6–19.8) **Infinite** | 17.7 × (15.3–21.2) **Infinite** | 28.6 × (23.5–34.2) **Infinite** | 1.41 × (1.22–1.69) **Infinite** |
| Gap between frames, p95 (lower is better) | 7922 ms (±1442) | 9888 ms (±726) | 15955 ms (±1851) | 1258 ms (±86.7) | 676 ms (±57.1) | 0.09 × (0.06–0.09) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.04 × (0.04–0.05) **Infinite** | 0.54 × (0.46–0.59) **Infinite** |
| Longest gap between frames (lower is better) | 8046 ms (±1367) | 9888 ms (±726) | 15955 ms (±1851) | 1429 ms (±116) | 691 ms (±56.1) | 0.09 × (0.06–0.10) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.04 × (0.04–0.05) **Infinite** | 0.48 × (0.42–0.54) **Infinite** |
| Long tasks: total blocking time (lower is better) | 12031 ms (±1510) | 9788 ms (±726) | 15855 ms (±1851) | 4694 ms (±222) | 4313 ms (±265) | 0.36 × (0.32–0.45) **Infinite** | 0.44 × (0.41–0.51) **Infinite** | 0.27 × (0.24–0.34) **Infinite** | 0.92 × (0.86–1.04) ≈ |
| Main thread: layout (lower is better) | 3.38 ms (±0.72) | 7.16 ms (±0.54) | 7.40 ms (±0.23) | 15.5 ms (±0.89) | 15.6 ms (±0.64) | 4.61 × (4.01–7.54) **TanStack** | 2.18 × (2.12–2.61) **AG Grid** | 2.10 × (1.99–2.23) **PrimeVue** | 1.01 × (0.92–1.08) ≈ |
| Main thread: style recalc (lower is better) | 2.06 ms (±0.37) | 0.03 ms (±0.00) | 4.82 ms (±0.37) | 12.6 ms (±0.62) | 32.1 ms (±2.01) | 15.6 × (13.4–22.1) **TanStack** | 1037 × (948–1190) **AG Grid** | 6.67 × (5.68–7.23) **PrimeVue** | 2.54 × (2.32–2.76) **Element Plus** |
| Main thread: all tasks (lower is better) | 12182 ms (±1528) | 9890 ms (±726) | 15983 ms (±1851) | 5097 ms (±227) | 4858 ms (±252) | 0.40 × (0.36–0.50) **Infinite** | 0.49 × (0.46–0.56) **Infinite** | 0.30 × (0.27–0.37) **Infinite** | 0.95 × (0.89–1.06) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2318 ms (±676) | 415 ms (±93.4) | 702 ms (±84.4) | 53.9 ms (±4.42) | 431 ms (±92.8) | 0.19 × (0.15–0.39) **Infinite** | 1.04 × (0.57–1.50) ≈ | 0.61 × (0.34–0.76) **Infinite** | 7.99 × (4.42–9.14) **Element Plus** |
| Update delay, p95 (lower is better) | 1331 ms (±60.3) | 276 ms (±42.4) | 504 ms (±45.7) | 32.3 ms (±2.51) | 257 ms (±18.7) | 0.19 × (0.18–0.22) **Infinite** | 0.93 × (0.71–1.05) ≈ | 0.51 × (0.43–0.57) **Infinite** | 7.95 × (6.87–9.12) **Element Plus** |
| Frames committed per second (higher is better) | 0.62 fps (±0.02) | 3.28 fps (±0.36) | 1.70 fps (±0.13) | 31.0 fps (±0.27) | 4.03 fps (±0.24) | 6.47 × (5.82–7.00) **Infinite** | 1.23 × (1.08–1.52) **Infinite** | 2.37 × (2.13–2.76) **Infinite** | 0.13 × (0.12–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2289 ms (±91.1) | 442 ms (±81.5) | 943 ms (±100) | 41.4 ms (±4.23) | 321 ms (±33.1) | 0.14 × (0.13–0.16) **Infinite** | 0.73 × (0.53–0.85) **Infinite** | 0.34 × (0.28–0.40) **Infinite** | 7.75 × (7.02–10.1) **Element Plus** |
| Longest gap between frames (lower is better) | 2375 ms (±81.5) | 524 ms (±66.1) | 1135 ms (±99.2) | 78.1 ms (±50.6) | 391 ms (±37.0) | 0.16 × (0.14–0.18) **Infinite** | 0.75 × (0.59–0.82) **Infinite** | 0.34 × (0.27–0.37) **Infinite** | 5.00 × (2.06–5.40) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 6048 ms (±648) | 3591 ms (±137) | 4231 ms (±96.1) | 10.0 ms (±59.6) | 3384 ms (±88.0) | 0.56 × (0.54–0.70) **Infinite** | 0.94 × (0.87–0.97) **Infinite** | 0.80 × (0.77–0.83) **Infinite** | 337 × (23.8–482) **Element Plus** |
| Main thread: layout (lower is better) | 3.29 ms (±0.40) | 14.4 ms (±1.74) | 20.3 ms (±3.09) | 134 ms (±5.15) | 12.2 ms (±0.62) | 3.70 × (3.44–4.85) **TanStack** | 0.85 × (0.76–1.07) ≈ | 0.60 × (0.47–0.67) **Infinite** | 0.09 × (0.08–0.10) **Infinite** |
| Main thread: style recalc (lower is better) | 1.14 ms (±0.08) | 2.41 ms (±0.35) | 10.3 ms (±0.50) | 28.5 ms (±1.09) | 54.2 ms (±3.65) | 47.7 × (45.8–58.2) **TanStack** | 22.4 × (19.9–30.4) **AG Grid** | 5.24 × (5.03–6.05) **PrimeVue** | 1.90 × (1.83–2.18) **Element Plus** |
| Main thread: all tasks (lower is better) | 6300 ms (±676) | 4396 ms (±93.2) | 4683 ms (±84.4) | 4036 ms (±67.0) | 4412 ms (±93.1) | 0.70 × (0.68–0.87) **Infinite** | 1.00 × (0.96–1.03) ≈ | 0.94 × (0.90–0.97) **Infinite** | 1.09 × (1.04–1.10) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2741 ms (±144) | 1528 ms (±194) | 0.56 × (0.50–0.70) **Infinite** |
| Update delay, p95 (lower is better) | 1592 ms (±117) | 846 ms (±31.1) | 0.53 × (0.45–0.58) **Infinite** |
| Frames committed per second (higher is better) | 0.45 fps (±0.01) | 1.09 fps (±0.04) | 2.44 × (2.28–2.55) **Infinite** |
| Gap between frames, p95 (lower is better) | 3149 ms (±158) | 1054 ms (±45.4) | 0.33 × (0.30–0.35) **Infinite** |
| Longest gap between frames (lower is better) | 3311 ms (±176) | 1060 ms (±45.4) | 0.32 × (0.29–0.33) **Infinite** |
| Long tasks: total blocking time (lower is better) | 6520 ms (±144) | 5182 ms (±194) | 0.79 × (0.76–0.85) **Infinite** |
| Main thread: layout (lower is better) | 1.31 ms (±0.04) | 1.50 ms (±0.19) | 1.15 × (1.09–1.46) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.0 ms (±0.41) | +12.0 (+11.4 to +12.3) **TanStack** |
| Main thread: all tasks (lower is better) | 6722 ms (±144) | 5510 ms (±191) | 0.82 × (0.79–0.88) **Infinite** |

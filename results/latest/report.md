# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-10T03:27:13.710Z
- TanStack Table 9.3.1 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.9 · Infinite Table 12.0.0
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
| Time to first rows painted (lower is better) | 616 ms (±8.56) | 2210 ms (±13.2) | 869 ms (±27.5) | 46.4 ms (±2.17) | 516 ms (±13.5) | 0.84 × (0.79–0.86) **Infinite** | 0.23 × (0.23–0.24) **Infinite** | 0.59 × (0.56–0.62) **Infinite** | 11.1 × (10.2–11.7) **Element Plus** |
| Time until settled (lower is better) | 616 ms (±8.56) | 2313 ms (±13.3) | 869 ms (±27.5) | 46.4 ms (±2.17) | 527 ms (±8.93) | 0.86 × (0.83–0.88) **Infinite** | 0.23 × (0.22–0.23) **Infinite** | 0.61 × (0.58–0.63) **Infinite** | 11.4 × (10.6–11.9) **Element Plus** |
| Main thread: layout (lower is better) | 3.78 ms (±0.39) | 6.34 ms (±0.29) | 13.6 ms (±2.04) | 4.69 ms (±0.26) | 3.58 ms (±0.21) | 0.95 × (0.78–1.05) ≈ | 0.57 × (0.52–0.62) **Infinite** | 0.26 × (0.25–0.40) **Infinite** | 0.76 × (0.71–0.86) **Infinite** |
| Main thread: style recalc (lower is better) | 1.52 ms (±0.18) | 11.6 ms (±0.31) | 10.7 ms (±1.86) | 2.45 ms (±0.03) | 6.46 ms (±0.58) | 4.24 × (3.57–5.01) **TanStack** | 0.56 × (0.51–0.64) **Infinite** | 0.61 × (0.55–0.97) **Infinite** | 2.64 × (2.42–3.02) **Element Plus** |
| Main thread: all tasks (lower is better) | 619 ms (±8.30) | 2252 ms (±22.4) | 945 ms (±18.8) | 49.0 ms (±2.68) | 555 ms (±8.71) | 0.90 × (0.88–0.92) **Infinite** | 0.25 × (0.24–0.25) **Infinite** | 0.59 × (0.57–0.61) **Infinite** | 11.3 × (10.4–11.7) **Element Plus** |
| Memory retained by grid: total (lower is better) | 303 MB (±0.00) | 659 MB (±0.01) | 21.7 MB (±0.06) | 2.78 MB (±0.00) | 90.8 MB (±0.00) | 0.30 × (0.30–0.30) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.21) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 659 MB (±0.01) | 21.6 MB (±0.05) | 2.78 MB (±0.00) | 90.8 MB (±0.00) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.19–4.22) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.08 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.05 × (0.05–0.05) **Infinite** | 0.04 × (0.02–0.04) **Infinite** | 1.52 × (1.52–1.53) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3987 ms (±52.6) | 4216 ms (±204) | 10093 ms (±350) | 985 ms (±13.6) | 1516 ms (±27.6) | 0.38 × (0.37–0.39) **Infinite** | 0.36 × (0.33–0.38) **Infinite** | 0.15 × (0.15–0.16) **Infinite** | 1.54 × (1.50–1.58) **Element Plus** |
| Ascending: click to settled (lower is better) | 3987 ms (±52.6) | 4216 ms (±204) | 10093 ms (±350) | 985 ms (±13.6) | 1519 ms (±27.6) | 0.38 × (0.37–0.39) **Infinite** | 0.36 × (0.33–0.38) **Infinite** | 0.15 × (0.15–0.16) **Infinite** | 1.54 × (1.51–1.59) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 3970 ms (±68.2) | 4223 ms (±257) | 9869 ms (±298) | 1030 ms (±14.4) | 1530 ms (±40.4) | 0.39 × (0.37–0.40) **Infinite** | 0.36 × (0.33–0.39) **Infinite** | 0.16 × (0.15–0.16) **Infinite** | 1.49 × (1.43–1.54) **Element Plus** |
| Descending: click to settled (lower is better) | 3970 ms (±68.2) | 4223 ms (±257) | 9869 ms (±298) | 1030 ms (±14.4) | 1530 ms (±40.4) | 0.39 × (0.37–0.40) **Infinite** | 0.36 × (0.33–0.39) **Infinite** | 0.16 × (0.15–0.16) **Infinite** | 1.49 × (1.43–1.54) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3989 ms (±52.6) | 4221 ms (±204) | 10106 ms (±350) | 1089 ms (±57.9) | 1546 ms (±33.8) | 0.39 × (0.38–0.40) **Infinite** | 0.37 × (0.34–0.39) **Infinite** | 0.15 × (0.15–0.16) **Infinite** | 1.42 × (1.28–1.46) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 3971 ms (±68.2) | 4226 ms (±257) | 9881 ms (±299) | 1162 ms (±46.8) | 1525 ms (±41.2) | 0.38 × (0.37–0.40) **Infinite** | 0.36 × (0.33–0.39) **Infinite** | 0.15 × (0.15–0.16) **Infinite** | 1.31 × (1.22–1.38) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) - first click sorts ascending (cold), second click descending. Measured from pointerdown to the end of the first frame committed with all visible rows sorted (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3216 ms (±77.7) | 4226 ms (±141) | 8468 ms (±360) | 618 ms (±18.8) | 565 ms (±15.5) | 0.18 × (0.17–0.18) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.91 × (0.88–0.98) **Infinite** |
| Ascending: click to settled (lower is better) | 3216 ms (±77.7) | 4226 ms (±141) | 8468 ms (±360) | 618 ms (±18.8) | 567 ms (±15.3) | 0.18 × (0.17–0.18) **Infinite** | 0.13 × (0.13–0.14) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.92 × (0.88–0.98) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3229 ms (±123) | 4285 ms (±121) | 8585 ms (±255) | 694 ms (±27.2) | 561 ms (±36.9) | 0.17 × (0.16–0.19) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.81 × (0.74–0.91) **Infinite** |
| Descending: click to settled (lower is better) | 3229 ms (±123) | 4285 ms (±121) | 8585 ms (±255) | 694 ms (±27.2) | 561 ms (±36.9) | 0.17 × (0.16–0.19) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.81 × (0.74–0.91) **Infinite** |
| Ascending: main thread, all tasks (lower is better) | 3587 ms (±159) | 4232 ms (±141) | 8492 ms (±358) | 740 ms (±77.9) | 590 ms (±14.2) | 0.16 × (0.16–0.18) **Infinite** | 0.14 × (0.13–0.15) **Infinite** | 0.07 × (0.07–0.08) **Infinite** | 0.80 × (0.73–0.98) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3230 ms (±123) | 4285 ms (±121) | 8605 ms (±254) | 791 ms (±69.5) | 557 ms (±37.7) | 0.17 × (0.16–0.19) **Infinite** | 0.13 × (0.12–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.70 × (0.64–0.87) **Infinite** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 13.1 ms (±0.42) | 24.5 ms (±0.46) | 253 ms (±4.18) | 32.6 ms (±0.61) | 31.8 ms (±0.46) | 2.42 × (2.27–2.47) **TanStack** | 1.30 × (1.26–1.35) **AG Grid** | 0.13 × (0.12–0.13) **Infinite** | 0.98 × (0.94–1.00) **Infinite** |
| Jump to rows painted (worst jump) (lower is better) | 32.2 ms (±1.68) | 59.9 ms (±3.07) | 372 ms (±17.9) | 53.8 ms (±2.72) | 54.6 ms (±5.50) | 1.70 × (1.66–2.07) **TanStack** | 0.91 × (0.85–1.12) ≈ | 0.15 × (0.13–0.18) **Infinite** | 1.02 × (0.94–1.24) ≈ |
| Jump to settled (median of jumps) (lower is better) | 13.1 ms (±0.42) | 24.5 ms (±0.46) | 253 ms (±4.18) | 32.6 ms (±0.61) | 31.8 ms (±0.46) | 2.42 × (2.27–2.47) **TanStack** | 1.30 × (1.26–1.35) **AG Grid** | 0.13 × (0.12–0.13) **Infinite** | 0.98 × (0.94–1.00) **Infinite** |
| Main thread, all tasks (all jumps) (lower is better) | 178 ms (±4.66) | 311 ms (±7.29) | 2816 ms (±41.4) | 450 ms (±7.58) | 452 ms (±7.46) | 2.54 × (2.50–2.70) **TanStack** | 1.45 × (1.41–1.50) **AG Grid** | 0.16 × (0.16–0.16) **Infinite** | 1.01 × (0.99–1.05) ≈ |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 61.8 % (±21.0) | 64.9 % (±4.89) | 13.6 % (±0.49) | 50.1 % (±0.08) | 65.2 % (±7.89) | 1.05 × (0.64–1.29) ≈ | 1.01 × (0.98–1.34) ≈ | 4.78 × (4.57–6.05) **Infinite** | 1.30 × (1.26–1.59) **Infinite** |
| Frames presented without main-thread update (lower is better) | 37.8 % (±20.9) | 34.4 % (±4.45) | 78.9 % (±1.37) | 49.6 % (±0.08) | 34.2 % (±7.72) | -3.63 (-17.3 to +35.0) ≈ | 0.99 × (0.53–1.05) ≈ | 0.43 × (0.26–0.46) **Infinite** | 0.69 × (0.41–0.73) **Infinite** |
| Frames dropped (lower is better) | 0.00 % (±0.18) | 1.45 % (±0.66) | 7.51 % (±1.43) | 0.27 % (±0.15) | 0.57 % (±0.26) | +0.57 (0.00 to +0.58) ≈ | 0.39 × (0.00–1.59) ≈ | 0.08 × (0.00–0.08) **Infinite** | 2.08 × (0.00–2.12) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 59.0 fps (±0.69) | 6.18 fps (±0.28) | 60.0 fps (±0.18) | 55.5 fps (±0.83) | 0.92 × (0.90–0.94) **TanStack** | 0.94 × (0.92–0.96) **AG Grid** | 8.98 × (8.53–9.43) **Infinite** | 0.92 × (0.90–0.94) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.8 ms (±0.05) | 16.7 ms (±0.05) | 317 ms (±21.9) | 16.7 ms (±0.04) | 16.8 ms (±5.17) | 1.00 × (1.00–1.69) ≈ | 1.01 × (1.00–1.70) ≈ | 0.05 × (0.05–0.09) **Infinite** | 1.01 × (1.00–1.70) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 66.6 ms (±21.7) | 383 ms (±48.0) | 16.8 ms (±9.06) | 117 ms (±7.46) | 6.94 × (5.95–6.95) **TanStack** | 1.75 × (1.50–6.94) **AG Grid** | 0.30 × (0.26–0.39) **Infinite** | 6.94 × (3.49–6.95) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.55 % (±0.63) | 59.1 % (±3.66) | 0.00 % (±0.29) | 3.49 % (±1.11) | +3.49 (+2.29 to +5.39) **TanStack** | +2.94 (+1.74 to +4.84) **AG Grid** | 0.06 × (0.04–0.09) **Infinite** | +3.49 (+2.29 to +5.39) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 8.65 ms (±8.49) | 2400 ms (±29.6) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | -8.65 (-19.2 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 63.8 ms (±0.53) | 331 ms (±7.71) | 93.8 ms (±1.87) | 101 ms (±1.89) | 60.3 ms (±1.09) | 0.95 × (0.92–0.97) **Infinite** | 0.18 × (0.18–0.19) **Infinite** | 0.64 × (0.63–0.67) **Infinite** | 0.60 × (0.58–0.61) **Infinite** |
| Main thread: style recalc (lower is better) | 31.8 ms (±2.89) | 101 ms (±4.92) | 64.0 ms (±2.63) | 92.6 ms (±2.00) | 183 ms (±2.15) | 5.76 × (4.81–5.95) **TanStack** | 1.81 × (1.66–1.88) **AG Grid** | 2.86 × (2.76–3.06) **PrimeVue** | 1.98 × (1.95–2.06) **Element Plus** |
| Main thread: all tasks (lower is better) | 769 ms (±11.9) | 1309 ms (±16.6) | 3239 ms (±66.0) | 1929 ms (±44.8) | 1487 ms (±31.3) | 1.93 × (1.85–1.97) **TanStack** | 1.14 × (1.09–1.15) **AG Grid** | 0.46 × (0.44–0.47) **Infinite** | 0.77 × (0.74–0.79) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.3 % (±10.8) | 100 % (±0.00) | 96.7 % (±0.03) | 80.3 % (±0.24) | 93.4 % (±3.88) | 1.16 × (0.92–1.19) ≈ | 0.93 × (0.86–0.96) **AG Grid** | 0.97 × (0.89–0.99) **PrimeVue** | 1.16 × (1.08–1.20) **Infinite** |
| Frames presented without main-thread update (lower is better) | 19.0 % (±10.4) | 0.00 % (±0.00) | 3.25 % (±0.03) | 19.0 % (±0.36) | 6.62 % (±3.30) | -12.4 (-14.9 to +6.67) ≈ | +6.62 (+4.11 to +12.2) **AG Grid** | 2.04 × (1.26–3.77) **PrimeVue** | 0.35 × (0.22–0.64) **Infinite** |
| Frames dropped (lower is better) | 0.70 % (±0.39) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.68 % (±0.31) | 0.00 % (±0.74) | -0.70 (-0.71 to +1.33) ≈ | 0.00 (0.00 to +1.36) ≈ | 0.00 (0.00 to +1.36) ≈ | 0.00 × (0.00–2.00) ≈ |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.21) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.01) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.00) | 16.8 ms (±0.05) | 16.8 ms (±0.04) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 1.00 × (1.00–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 1.00 × (0.99–1.00) ≈ | 1.00 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±7.38) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (0.50–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.35) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (-0.79 to 0.00) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 41.9 ms (±2.34) | 56.5 ms (±1.50) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 20.8 ms (±0.69) | 0.50 × (0.46–0.53) **Infinite** | 0.37 × (0.35–0.38) **Infinite** | +20.8 (+19.5 to +21.3) **PrimeVue** | +20.8 (+19.5 to +21.3) **Element Plus** |
| Main thread: style recalc (lower is better) | 12.7 ms (±0.64) | 30.0 ms (±1.25) | 0.00 ms (±0.00) | 8.51 ms (±1.50) | 27.0 ms (±0.48) | 2.13 × (1.96–2.22) **TanStack** | 0.90 × (0.83–0.93) **Infinite** | +27.0 (+26.5 to +27.5) **PrimeVue** | 3.17 × (2.47–3.93) **Element Plus** |
| Main thread: all tasks (lower is better) | 342 ms (±14.7) | 387 ms (±10.7) | 36.8 ms (±2.59) | 973 ms (±28.0) | 439 ms (±6.06) | 1.29 × (1.22–1.37) **TanStack** | 1.13 × (1.08–1.17) **AG Grid** | 11.9 × (10.7–12.8) **PrimeVue** | 0.45 × (0.44–0.47) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.03 % (±0.39) | 2.06 % (±0.45) | 0.00 % (±0.00) | 2.34 % (±1.03) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 10.1 % (±1.96) | 10.3 % (±2.25) | 0.00 % (±0.00) | 11.7 % (±5.17) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 10.4 % (±2.91) | 13.5 % (±1.57) | 94.5 % (±0.73) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 2.48 % (±0.54) | 7.68 % (±1.73) | 89.0 % (±0.55) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 11.0 rows (±3.56) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 64.0 (±1.52) | 54.0 (±1.30) | 74.0 (±0.84) | 60.0 (±1.10) | 73.0 (±1.14) | 1.14 × (1.09–1.16) **Infinite** | 1.35 × (1.31–1.40) **Infinite** | 0.99 × (0.96–1.00) ≈ | 1.22 × (1.18–1.24) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 480 ms (±10.6) | 113 ms (±3.95) | 758 ms (±47.9) | 21.1 ms (±1.19) | 484 ms (±54.4) | 1.01 × (0.76–1.03) ≈ | 4.27 × (3.20–4.49) **AG Grid** | 0.64 × (0.48–0.72) **Infinite** | 22.9 × (17.1–23.2) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 658 ms (±5.06) | 128 ms (±1.85) | 920 ms (±33.8) | 35.1 ms (±17.1) | 532 ms (±46.1) | 0.81 × (0.68–0.86) **Infinite** | 4.16 × (3.50–4.45) **AG Grid** | 0.58 × (0.49–0.63) **Infinite** | 15.2 × (7.40–17.5) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 480 ms (±10.6) | 113 ms (±3.95) | 758 ms (±47.9) | 21.1 ms (±1.19) | 484 ms (±54.4) | 1.01 × (0.76–1.03) ≈ | 4.27 × (3.20–4.49) **AG Grid** | 0.64 × (0.48–0.72) **Infinite** | 22.9 × (17.1–23.2) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 3.97 ms (±0.28) | 2.93 ms (±0.18) | 8.72 ms (±0.89) | 7.12 ms (±2.52) | 2.31 ms (±0.13) | 0.58 × (0.54–0.65) **Infinite** | 0.79 × (0.74–0.90) **Infinite** | 0.26 × (0.23–0.30) **Infinite** | 0.32 × (0.20–0.38) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.52 ms (±0.09) | 0.00 ms (±0.00) | 1.13 ms (±0.07) | 17.3 ms (±2.12) | +17.3 (+17.0 to +22.0) **TanStack** | 11.4 × (10.8–14.5) **AG Grid** | +17.3 (+17.0 to +22.0) **PrimeVue** | 15.4 × (14.5–19.6) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2612 ms (±43.4) | 585 ms (±16.8) | 3942 ms (±221) | 206 ms (±13.2) | 2478 ms (±262) | 0.95 × (0.72–0.97) **Infinite** | 4.24 × (3.23–4.42) **AG Grid** | 0.63 × (0.48–0.69) **Infinite** | 12.0 × (9.18–12.9) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 4488 ms (±144) | 5987 ms (±123) | 9752 ms (±324) | 747 ms (±21.8) | 605 ms (±38.9) | 0.13 × (0.12–0.15) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.81 × (0.74–0.89) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 4645 ms (±302) | 6006 ms (±158) | 10084 ms (±367) | 759 ms (±19.7) | 758 ms (±65.6) | 0.16 × (0.13–0.17) **Infinite** | 0.13 × (0.11–0.13) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 1.00 × (0.87–1.07) ≈ |
| Update to settled (median of updates) (lower is better) | 4488 ms (±144) | 5987 ms (±123) | 9752 ms (±324) | 747 ms (±21.8) | 605 ms (±38.9) | 0.13 × (0.12–0.15) **Infinite** | 0.10 × (0.09–0.11) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.81 × (0.74–0.89) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 27.5 ms (±11.6) | 15.8 ms (±0.71) | 14.8 ms (±1.33) | 10.7 ms (±0.12) | 8.65 ms (±0.10) | 0.31 × (0.31–1.38) ≈ | 0.55 × (0.54–0.60) **Infinite** | 0.58 × (0.51–0.60) **Infinite** | 0.81 × (0.80–0.83) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 15.0 ms (±6.86) | 0.14 ms (±0.02) | 17.6 ms (±1.58) | 8.29 ms (±0.36) | 19.3 ms (±0.63) | 1.29 × (0.98–4.45) ≈ | 135 × (111–139) **AG Grid** | 1.10 × (0.92–1.13) ≈ | 2.33 × (2.20–2.52) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 23777 ms (±461) | 30176 ms (±545) | 49085 ms (±1636) | 4052 ms (±61.4) | 3245 ms (±177) | 0.14 × (0.12–0.14) **Infinite** | 0.11 × (0.10–0.11) **Infinite** | 0.07 × (0.06–0.07) **Infinite** | 0.80 × (0.73–0.83) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1411 ms (±24.5) | 261 ms (±9.74) | 577 ms (±18.8) | 48.1 ms (±1.20) | 300 ms (±32.5) | 0.21 × (0.20–0.25) **Infinite** | 1.15 × (1.07–1.39) **AG Grid** | 0.52 × (0.47–0.61) **Infinite** | 6.24 × (5.79–7.30) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1574 ms (±77.3) | 271 ms (±10.8) | 698 ms (±27.0) | 58.8 ms (±2.67) | 391 ms (±38.8) | 0.25 × (0.22–0.28) **Infinite** | 1.44 × (1.27–1.65) **AG Grid** | 0.56 × (0.48–0.64) **Infinite** | 6.66 × (5.94–7.66) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1411 ms (±24.5) | 261 ms (±9.74) | 577 ms (±18.8) | 48.1 ms (±1.20) | 300 ms (±32.5) | 0.21 × (0.20–0.25) **Infinite** | 1.15 × (1.07–1.39) **AG Grid** | 0.52 × (0.47–0.61) **Infinite** | 6.24 × (5.79–7.30) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.51 ms (±0.18) | 3.89 ms (±0.20) | 10.3 ms (±0.39) | 6.58 ms (±0.60) | 4.07 ms (±0.14) | 0.90 × (0.87–0.99) **Infinite** | 1.05 × (0.97–1.12) ≈ | 0.40 × (0.38–0.43) **Infinite** | 0.62 × (0.53–0.68) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.36 ms (±0.09) | 2.92 ms (±0.16) | 7.54 ms (±0.36) | 1.57 ms (±0.14) | 17.2 ms (±0.44) | 12.6 × (11.8–14.0) **TanStack** | 5.87 × (5.38–6.14) **AG Grid** | 2.28 × (2.15–2.46) **PrimeVue** | 10.9 × (10.1–12.7) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 6605 ms (±191) | 1557 ms (±39.7) | 2972 ms (±108) | 345 ms (±8.76) | 1582 ms (±162) | 0.24 × (0.22–0.28) **Infinite** | 1.02 × (0.94–1.18) ≈ | 0.53 × (0.48–0.62) **Infinite** | 4.59 × (4.25–5.35) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1828 ms (±24.1) | 820 ms (±26.9) | 0.45 × (0.42–0.46) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2186 ms (±29.7) | 970 ms (±22.4) | 0.44 × (0.43–0.46) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1828 ms (±24.1) | 820 ms (±26.9) | 0.45 × (0.42–0.46) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.06 ms (±0.13) | 1.23 ms (±0.04) | 0.60 × (0.55–0.65) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 10.4 ms (±0.38) | +10.4 (+9.95 to +10.9) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9648 ms (±113) | 4239 ms (±104) | 0.44 × (0.42–0.45) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 577 ms (±113) | 123 ms (±30.0) | 821 ms (±93.6) | 24.2 ms (±6.77) | 401 ms (±117) | 0.70 × (0.57–1.43) ≈ | 3.27 × (2.30–5.37) **AG Grid** | 0.49 × (0.40–0.80) **Infinite** | 16.6 × (11.6–27.5) **Element Plus** |
| Update delay, p95 (lower is better) | 563 ms (±14.2) | 96.4 ms (±9.01) | 652 ms (±16.6) | 14.8 ms (±0.82) | 333 ms (±23.0) | 0.59 × (0.57–0.68) **Infinite** | 3.46 × (2.91–3.92) **AG Grid** | 0.51 × (0.49–0.57) **Infinite** | 22.5 × (21.1–26.3) **Element Plus** |
| Frames committed per second (higher is better) | 1.76 fps (±0.04) | 9.80 fps (±0.56) | 1.25 fps (±0.02) | 57.6 fps (±0.45) | 2.97 fps (±0.18) | 1.69 × (1.44–1.73) **Infinite** | 0.30 × (0.26–0.34) **AG Grid** | 2.37 × (2.07–2.47) **Infinite** | 0.05 × (0.04–0.05) **Element Plus** |
| Gap between frames, p95 (lower is better) | 966 ms (±25.3) | 140 ms (±13.4) | 1286 ms (±33.4) | 29.4 ms (±0.84) | 434 ms (±31.8) | 0.45 × (0.42–0.50) **Infinite** | 3.10 × (2.63–3.46) **AG Grid** | 0.34 × (0.32–0.37) **Infinite** | 14.8 × (13.8–16.8) **Element Plus** |
| Longest gap between frames (lower is better) | 1117 ms (±30.1) | 206 ms (±11.3) | 1491 ms (±42.5) | 141 ms (±35.2) | 481 ms (±50.9) | 0.43 × (0.38–0.48) **Infinite** | 2.34 × (1.99–2.56) **AG Grid** | 0.32 × (0.28–0.36) **Infinite** | 3.42 × (2.94–6.35) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4107 ms (±113) | 2019 ms (±119) | 4450 ms (±93.5) | 83.9 ms (±35.6) | 3652 ms (±140) | 0.89 × (0.87–0.99) **Infinite** | 1.81 × (1.61–1.96) **AG Grid** | 0.82 × (0.79–0.89) **Infinite** | 43.5 × (38.8–151) **Element Plus** |
| Main thread: layout (lower is better) | 5.60 ms (±0.07) | 21.1 ms (±1.42) | 9.72 ms (±1.76) | 146 ms (±8.43) | 5.31 ms (±0.16) | 0.95 × (0.90–0.98) **Infinite** | 0.25 × (0.23–0.28) **Infinite** | 0.55 × (0.40–0.60) **Infinite** | 0.04 × (0.03–0.04) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 10.7 ms (±0.40) | 0.00 ms (±0.00) | 21.3 ms (±1.85) | 38.6 ms (±1.31) | +38.6 (+35.9 to +39.0) **TanStack** | 3.62 × (3.37–3.91) **AG Grid** | +38.6 (+35.9 to +39.0) **PrimeVue** | 1.81 × (1.54–1.89) **Element Plus** |
| Main thread: all tasks (lower is better) | 4559 ms (±113) | 4103 ms (±34.2) | 4802 ms (±93.6) | 2465 ms (±90.0) | 4382 ms (±116) | 0.96 × (0.94–1.04) ≈ | 1.07 × (1.05–1.13) **AG Grid** | 0.91 × (0.88–0.97) **Infinite** | 1.78 × (1.67–1.88) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 7256 ms (±900) | 5912 ms (±699) | 13223 ms (±1038) | 952 ms (±314) | 838 ms (±85.8) | 0.12 × (0.10–0.14) **Infinite** | 0.14 × (0.11–0.17) **Infinite** | 0.06 × (0.06–0.08) **Infinite** | 0.88 × (0.56–1.26) ≈ |
| Update delay, p95 (lower is better) | 3517 ms (±240) | 4546 ms (±353) | 8502 ms (±584) | 650 ms (±55.1) | 551 ms (±28.8) | 0.16 × (0.15–0.18) **Infinite** | 0.12 × (0.10–0.14) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.85 × (0.74–0.96) **Infinite** |
| Frames committed per second (higher is better) | 0.18 fps (±0.01) | 0.10 fps (±0.01) | 0.06 fps (±0.00) | 1.25 fps (±0.11) | 1.87 fps (±0.12) | 10.5 × (8.99–11.6) **Infinite** | 18.5 × (15.8–21.1) **Infinite** | 32.1 × (27.5–35.6) **Infinite** | 1.49 × (1.28–1.70) **Infinite** |
| Gap between frames, p95 (lower is better) | 7038 ms (±521) | 9892 ms (±699) | 17203 ms (±1038) | 1248 ms (±120) | 670 ms (±36.0) | 0.10 × (0.09–0.11) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.04 × (0.04–0.04) **Infinite** | 0.54 × (0.46–0.60) **Infinite** |
| Longest gap between frames (lower is better) | 7195 ms (±530) | 9892 ms (±699) | 17203 ms (±1038) | 1450 ms (±131) | 703 ms (±52.4) | 0.10 × (0.09–0.12) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.04 × (0.04–0.05) **Infinite** | 0.49 × (0.42–0.55) **Infinite** |
| Long tasks: total blocking time (lower is better) | 11086 ms (±900) | 9792 ms (±699) | 17103 ms (±1038) | 4582 ms (±314) | 4286 ms (±110) | 0.39 × (0.35–0.43) **Infinite** | 0.44 × (0.38–0.46) **Infinite** | 0.25 × (0.23–0.27) **Infinite** | 0.94 × (0.84–1.00) ≈ |
| Main thread: layout (lower is better) | 4.11 ms (±0.12) | 6.61 ms (±0.34) | 6.72 ms (±0.09) | 15.5 ms (±0.96) | 14.1 ms (±0.34) | 3.44 × (3.28–3.62) **TanStack** | 2.13 × (2.04–2.38) **AG Grid** | 2.10 × (2.01–2.14) **PrimeVue** | 0.91 × (0.80–0.93) **Infinite** |
| Main thread: style recalc (lower is better) | 2.35 ms (±0.23) | 0.03 ms (±0.00) | 4.39 ms (±0.74) | 11.1 ms (±0.41) | 30.1 ms (±1.03) | 12.8 × (11.5–14.5) **TanStack** | 912 × (861–1157) **AG Grid** | 6.86 × (5.07–7.42) **PrimeVue** | 2.71 × (2.51–2.81) **Element Plus** |
| Main thread: all tasks (lower is better) | 11237 ms (±992) | 9893 ms (±699) | 17224 ms (±1040) | 5050 ms (±325) | 4820 ms (±84.9) | 0.43 × (0.37–0.47) **Infinite** | 0.49 × (0.43–0.51) **Infinite** | 0.28 × (0.25–0.30) **Infinite** | 0.95 × (0.88–1.04) ≈ |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1079 ms (±14.7) | 374 ms (±54.2) | 678 ms (±56.9) | 57.9 ms (±12.0) | 368 ms (±93.6) | 0.34 × (0.26–0.49) **Infinite** | 0.98 × (0.75–1.40) ≈ | 0.54 × (0.41–0.77) **Infinite** | 6.35 × (4.64–9.50) **Element Plus** |
| Update delay, p95 (lower is better) | 1391 ms (±20.0) | 253 ms (±4.31) | 554 ms (±7.83) | 39.2 ms (±1.94) | 286 ms (±8.09) | 0.21 × (0.20–0.21) **Infinite** | 1.13 × (1.09–1.17) **AG Grid** | 0.52 × (0.49–0.53) **Infinite** | 7.30 × (6.80–7.89) **Element Plus** |
| Frames committed per second (higher is better) | 0.59 fps (±0.00) | 3.67 fps (±0.04) | 1.50 fps (±0.02) | 24.6 fps (±0.42) | 3.45 fps (±0.07) | 5.82 × (5.62–5.94) **Infinite** | 0.94 × (0.91–0.96) **AG Grid** | 2.30 × (2.22–2.35) **Infinite** | 0.14 × (0.14–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2379 ms (±16.0) | 450 ms (±28.4) | 1075 ms (±14.8) | 44.5 ms (±3.06) | 375 ms (±8.05) | 0.16 × (0.15–0.16) **Infinite** | 0.83 × (0.80–0.94) **Infinite** | 0.35 × (0.34–0.36) **Infinite** | 8.45 × (7.44–8.66) **Element Plus** |
| Longest gap between frames (lower is better) | 2469 ms (±19.7) | 492 ms (±7.16) | 1284 ms (±20.1) | 99.2 ms (±1.91) | 414 ms (±16.6) | 0.17 × (0.16–0.18) **Infinite** | 0.84 × (0.83–0.91) **Infinite** | 0.32 × (0.32–0.35) **Infinite** | 4.18 × (4.04–4.52) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4859 ms (±14.6) | 3499 ms (±53.9) | 4257 ms (±56.9) | 32.5 ms (±14.8) | 3497 ms (±92.2) | 0.72 × (0.70–0.75) **Infinite** | 1.00 × (0.97–1.04) ≈ | 0.82 × (0.80–0.86) **Infinite** | 108 × (55.8–130) **Element Plus** |
| Main thread: layout (lower is better) | 2.36 ms (±0.15) | 12.0 ms (±0.24) | 15.6 ms (±2.85) | 91.7 ms (±1.11) | 10.0 ms (±0.35) | 4.26 × (3.81–4.49) **TanStack** | 0.84 × (0.81–0.90) **Infinite** | 0.64 × (0.46–0.69) **Infinite** | 0.11 × (0.11–0.12) **Infinite** |
| Main thread: style recalc (lower is better) | 0.93 ms (±0.03) | 5.79 ms (±0.17) | 10.1 ms (±0.33) | 16.4 ms (±0.52) | 47.1 ms (±0.69) | 50.8 × (49.0–53.9) **TanStack** | 8.13 × (7.67–8.29) **AG Grid** | 4.64 × (4.50–4.97) **PrimeVue** | 2.87 × (2.74–2.99) **Element Plus** |
| Main thread: all tasks (lower is better) | 5060 ms (±18.6) | 4355 ms (±53.1) | 4659 ms (±57.0) | 4030 ms (±13.7) | 4349 ms (±93.6) | 0.86 × (0.84–0.89) **Infinite** | 1.00 × (0.97–1.03) ≈ | 0.93 × (0.91–0.97) **Infinite** | 1.08 × (1.06–1.12) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 2003 ms (±886) | 1469 ms (±178) | 0.73 × (0.39–0.82) **Infinite** |
| Update delay, p95 (lower is better) | 1888 ms (±86.1) | 852 ms (±29.1) | 0.45 × (0.41–0.47) **Infinite** |
| Frames committed per second (higher is better) | 0.34 fps (±0.03) | 1.10 fps (±0.04) | 3.24 × (2.72–3.43) **Infinite** |
| Gap between frames, p95 (lower is better) | 3883 ms (±168) | 1039 ms (±40.1) | 0.27 × (0.25–0.29) **Infinite** |
| Longest gap between frames (lower is better) | 3988 ms (±123) | 1041 ms (±38.8) | 0.26 × (0.24–0.27) **Infinite** |
| Long tasks: total blocking time (lower is better) | 5833 ms (±859) | 5124 ms (±173) | 0.88 × (0.68–0.91) **Infinite** |
| Main thread: layout (lower is better) | 0.97 ms (±0.17) | 1.56 ms (±0.09) | 1.61 × (1.27–1.97) **TanStack** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.9 ms (±7.58) | +11.9 (+11.0 to +28.4) **TanStack** |
| Main thread: all tasks (lower is better) | 5985 ms (±886) | 5460 ms (±176) | 0.91 × (0.71–0.94) **Infinite** |

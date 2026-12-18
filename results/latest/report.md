# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-18T05:42:45.740Z
- TanStack Table 9.3.1 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.10 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 670 ms (±11.3) | 2555 ms (±30.7) | 1019 ms (±39.4) | 52.3 ms (±2.99) | 567 ms (±45.5) | 0.85 × (0.75–0.94) **Infinite** | 0.22 × (0.20–0.24) **Infinite** | 0.56 × (0.49–0.62) **Infinite** | 10.8 × (9.60–12.0) **Element Plus** |
| Time until settled (lower is better) | 670 ms (±11.3) | 2658 ms (±30.2) | 1019 ms (±39.4) | 52.3 ms (±2.99) | 581 ms (±46.0) | 0.87 × (0.77–0.96) **Infinite** | 0.22 × (0.19–0.24) **Infinite** | 0.57 × (0.51–0.63) **Infinite** | 11.1 × (9.88–12.3) **Element Plus** |
| Main thread: layout (lower is better) | 4.04 ms (±0.09) | 6.36 ms (±0.21) | 16.1 ms (±3.00) | 5.17 ms (±0.11) | 4.07 ms (±0.24) | 1.01 × (0.94–1.09) ≈ | 0.64 × (0.60–0.69) **Infinite** | 0.25 × (0.23–0.38) **Infinite** | 0.79 × (0.73–0.85) **Infinite** |
| Main thread: style recalc (lower is better) | 1.65 ms (±0.09) | 13.2 ms (±0.41) | 12.9 ms (±3.20) | 3.24 ms (±0.06) | 8.17 ms (±0.63) | 4.94 × (4.44–5.67) **TanStack** | 0.62 × (0.60–0.71) **Infinite** | 0.63 × (0.55–1.05) ≈ | 2.52 × (2.40–2.90) **Element Plus** |
| Main thread: all tasks (lower is better) | 690 ms (±11.9) | 2601 ms (±29.7) | 1068 ms (±28.0) | 56.7 ms (±3.17) | 616 ms (±47.2) | 0.89 × (0.80–0.99) **Infinite** | 0.24 × (0.21–0.26) **Infinite** | 0.58 × (0.52–0.63) **Infinite** | 10.9 × (9.68–12.0) **Element Plus** |
| Memory retained by grid: total (lower is better) | 303 MB (±0.00) | 659 MB (±0.00) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.30 × (0.30–0.30) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 659 MB (±0.00) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 90.9 MB (±0.01) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.20 × (4.20–4.21) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.08 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.06 × (0.03–0.06) **Infinite** | 1.98 × (1.98–2.19) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4696 ms (±449) | 4301 ms (±270) | 12492 ms (±546) | 1152 ms (±94.7) | 1956 ms (±209) | 0.42 × (0.36–0.49) **Infinite** | 0.45 × (0.40–0.53) **Infinite** | 0.16 × (0.14–0.19) **Infinite** | 1.70 × (1.48–2.03) **Element Plus** |
| Ascending: click to settled (lower is better) | 4696 ms (±449) | 4301 ms (±270) | 12492 ms (±546) | 1152 ms (±94.7) | 1960 ms (±210) | 0.42 × (0.36–0.49) **Infinite** | 0.46 × (0.40–0.53) **Infinite** | 0.16 × (0.14–0.19) **Infinite** | 1.70 × (1.49–2.03) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 4617 ms (±278) | 4438 ms (±284) | 12475 ms (±439) | 1126 ms (±23.7) | 709 ms (±26.6) | 0.15 × (0.14–0.17) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.63 × (0.61–0.67) **Infinite** |
| Descending: click to settled (lower is better) | 4617 ms (±278) | 4438 ms (±284) | 12475 ms (±439) | 1126 ms (±23.7) | 709 ms (±26.6) | 0.15 × (0.14–0.17) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.63 × (0.61–0.67) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 14.1 ms (±3.88) | 179 ms (±2.71) | 1125 ms (±43.4) | 33.8 ms (±0.99) | 461 ms (±83.4) | 32.8 × (17.9–38.1) **TanStack** | 2.58 × (1.85–3.01) **AG Grid** | 0.41 × (0.29–0.48) **Infinite** | 13.6 × (9.78–15.9) **Element Plus** |
| Unsort: click to settled (lower is better) | 14.1 ms (±3.88) | 179 ms (±2.71) | 1125 ms (±43.4) | 33.8 ms (±0.99) | 730 ms (±84.7) | 51.8 × (30.4–56.5) **TanStack** | 4.09 × (3.31–4.46) **AG Grid** | 0.65 × (0.53–0.72) **Infinite** | 21.6 × (17.5–23.6) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 4698 ms (±449) | 4306 ms (±269) | 12514 ms (±547) | 1209 ms (±94.1) | 2004 ms (±211) | 0.43 × (0.37–0.50) **Infinite** | 0.47 × (0.41–0.54) **Infinite** | 0.16 × (0.14–0.19) **Infinite** | 1.66 × (1.45–1.93) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 4618 ms (±278) | 4441 ms (±284) | 12496 ms (±439) | 1193 ms (±93.8) | 709 ms (±26.3) | 0.15 × (0.14–0.17) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.59 × (0.53–0.66) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 16.4 ms (±1.62) | 181 ms (±2.63) | 1143 ms (±42.3) | 36.8 ms (±0.71) | 464 ms (±82.8) | 28.3 × (19.3–32.9) **TanStack** | 2.56 × (1.85–2.97) **AG Grid** | 0.41 × (0.29–0.47) **Infinite** | 12.6 × (9.14–14.7) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3486 ms (±237) | 4128 ms (±280) | 10563 ms (±573) | 671 ms (±17.2) | 622 ms (±35.0) | 0.18 × (0.16–0.19) **Infinite** | 0.15 × (0.14–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.93 × (0.87–1.01) ≈ |
| Ascending: click to settled (lower is better) | 3486 ms (±237) | 4128 ms (±280) | 10563 ms (±573) | 671 ms (±17.2) | 624 ms (±35.3) | 0.18 × (0.16–0.20) **Infinite** | 0.15 × (0.14–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.93 × (0.87–1.02) ≈ |
| Descending: click to sorted rows painted (lower is better) | 3522 ms (±187) | 4247 ms (±259) | 10930 ms (±369) | 800 ms (±23.7) | 644 ms (±52.1) | 0.18 × (0.16–0.20) **Infinite** | 0.15 × (0.13–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.81 × (0.69–0.86) **Infinite** |
| Descending: click to settled (lower is better) | 3522 ms (±187) | 4247 ms (±259) | 10930 ms (±369) | 800 ms (±23.7) | 644 ms (±52.1) | 0.18 × (0.16–0.20) **Infinite** | 0.15 × (0.13–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.81 × (0.69–0.86) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 14.0 ms (±3.72) | 174 ms (±6.61) | 1107 ms (±44.7) | 32.9 ms (±1.03) | 474 ms (±45.3) | 33.7 × (21.2–34.9) **TanStack** | 2.72 × (2.18–2.88) **AG Grid** | 0.43 × (0.34–0.46) **Infinite** | 14.4 × (11.5–15.3) **Element Plus** |
| Unsort: click to settled (lower is better) | 14.0 ms (±3.72) | 174 ms (±6.61) | 1107 ms (±44.7) | 32.9 ms (±1.03) | 762 ms (±43.7) | 54.3 × (34.2–55.2) **TanStack** | 4.38 × (3.81–4.55) **AG Grid** | 0.69 × (0.60–0.74) **Infinite** | 23.1 × (20.1–24.6) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3794 ms (±410) | 4133 ms (±280) | 10586 ms (±572) | 792 ms (±39.9) | 668 ms (±47.3) | 0.18 × (0.16–0.21) **Infinite** | 0.16 × (0.15–0.18) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.84 × (0.75–0.95) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3523 ms (±187) | 4250 ms (±259) | 10952 ms (±370) | 900 ms (±29.6) | 646 ms (±54.0) | 0.18 × (0.15–0.20) **Infinite** | 0.15 × (0.13–0.17) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.72 × (0.61–0.76) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 16.5 ms (±4.07) | 177 ms (±6.75) | 1126 ms (±45.1) | 35.5 ms (±1.24) | 476 ms (±45.4) | 28.9 × (19.1–32.1) **TanStack** | 2.69 × (2.14–2.83) **AG Grid** | 0.42 × (0.34–0.45) **Infinite** | 13.4 × (10.7–14.3) **Element Plus** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 15.3 ms (±0.68) | 30.2 ms (±0.26) | 314 ms (±6.47) | 39.0 ms (±0.80) | 37.5 ms (±1.48) | 2.46 × (2.27–2.60) **TanStack** | 1.24 × (1.18–1.32) **AG Grid** | 0.12 × (0.11–0.13) **Infinite** | 0.96 × (0.92–1.02) ≈ |
| Jump to rows painted (worst jump) (lower is better) | 35.0 ms (±6.60) | 69.6 ms (±5.98) | 486 ms (±11.9) | 61.7 ms (±2.75) | 61.5 ms (±5.36) | 1.76 × (1.23–1.96) **TanStack** | 0.88 × (0.77–0.99) **Infinite** | 0.13 × (0.11–0.14) **Infinite** | 1.00 × (0.86–1.11) ≈ |
| Jump to settled (median of jumps) (lower is better) | 15.3 ms (±0.68) | 30.2 ms (±0.26) | 314 ms (±6.47) | 39.0 ms (±0.80) | 37.5 ms (±1.48) | 2.46 × (2.27–2.60) **TanStack** | 1.24 × (1.18–1.32) **AG Grid** | 0.12 × (0.11–0.13) **Infinite** | 0.96 × (0.92–1.02) ≈ |
| Main thread, all tasks (all jumps) (lower is better) | 202 ms (±8.72) | 375 ms (±5.20) | 3587 ms (±43.9) | 509 ms (±6.71) | 539 ms (±12.7) | 2.67 × (2.47–2.71) **TanStack** | 1.44 × (1.37–1.48) **AG Grid** | 0.15 × (0.14–0.15) **Infinite** | 1.06 × (1.01–1.07) **Element Plus** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 61.4 % (±0.25) | 50.4 % (±3.62) | 11.1 % (±0.13) | 49.4 % (±0.26) | 84.2 % (±3.37) | 1.37 × (1.25–1.39) **Infinite** | 1.67 × (1.45–1.72) **Infinite** | 7.61 × (6.96–7.75) **Infinite** | 1.70 × (1.56–1.73) **Infinite** |
| Frames presented without main-thread update (lower is better) | 38.0 % (±0.21) | 48.3 % (±4.24) | 78.8 % (±1.17) | 48.9 % (±0.27) | 15.8 % (±3.45) | 0.42 × (0.38–0.60) **Infinite** | 0.33 × (0.30–0.48) **Infinite** | 0.20 × (0.19–0.29) **Infinite** | 0.32 × (0.30–0.47) **Infinite** |
| Frames dropped (lower is better) | 0.34 % (±0.30) | 1.41 % (±1.20) | 10.1 % (±1.30) | 1.67 % (±0.53) | 0.00 % (±0.34) | 0.00 × (0.00–1.84) ≈ | 0.00 × (0.00–0.73) **Infinite** | 0.00 × (0.00–0.07) **Infinite** | 0.00 × (0.00–0.45) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.29) | 58.7 fps (±1.25) | 5.17 fps (±0.06) | 58.4 fps (±0.60) | 45.8 fps (±3.10) | 0.76 × (0.65–0.78) **TanStack** | 0.78 × (0.66–0.81) **AG Grid** | 8.86 × (7.55–9.05) **Infinite** | 0.78 × (0.67–0.80) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.04) | 419 ms (±27.8) | 16.8 ms (±0.00) | 33.4 ms (±8.25) | 2.00 × (1.99–2.99) **TanStack** | 1.99 × (1.99–2.98) **AG Grid** | 0.08 × (0.08–0.12) **Infinite** | 1.99 × (1.99–2.98) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±14.8) | 50.0 ms (±16.7) | 433 ms (±7.46) | 33.4 ms (±0.00) | 133 ms (±7.44) | 7.93 × (2.67–7.94) **TanStack** | 2.67 × (2.00–4.00) **AG Grid** | 0.31 × (0.27–0.31) **Infinite** | 3.99 × (3.49–3.99) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.30) | 1.65 % (±0.91) | 55.6 % (±0.00) | 2.75 % (±1.06) | 18.3 % (±9.49) | +18.3 (+15.9 to +38.8) **TanStack** | 11.1 × (6.45–35.5) **AG Grid** | 0.33 × (0.29–0.70) **Infinite** | 6.66 × (4.10–14.1) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.90 ms (±14.9) | 2610 ms (±56.1) | 0.00 ms (±0.00) | 0.00 ms (±3.17) | 0.00 (0.00 to +7.09) ≈ | -0.90 (-30.7 to +6.18) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to +7.09) ≈ |
| Main thread: layout (lower is better) | 85.1 ms (±3.90) | 405 ms (±20.5) | 94.5 ms (±5.48) | 130 ms (±2.53) | 75.2 ms (±0.56) | 0.88 × (0.83–0.94) **Infinite** | 0.19 × (0.17–0.19) **Infinite** | 0.80 × (0.75–0.88) **Infinite** | 0.58 × (0.56–0.59) **Infinite** |
| Main thread: style recalc (lower is better) | 45.3 ms (±1.98) | 136 ms (±7.97) | 60.0 ms (±1.86) | 123 ms (±4.62) | 226 ms (±8.76) | 4.99 × (4.65–5.36) **TanStack** | 1.66 × (1.55–1.84) **AG Grid** | 3.77 × (3.51–3.89) **PrimeVue** | 1.85 × (1.72–1.96) **Element Plus** |
| Main thread: all tasks (lower is better) | 1006 ms (±39.0) | 1664 ms (±36.2) | 3333 ms (±57.7) | 2599 ms (±60.0) | 1858 ms (±32.0) | 1.85 × (1.76–1.95) **TanStack** | 1.12 × (1.10–1.16) **AG Grid** | 0.56 × (0.55–0.58) **Infinite** | 0.72 × (0.70–0.74) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.3 % (±4.73) | 100 % (±12.2) | 96.7 % (±0.01) | 80.1 % (±3.42) | 85.4 % (±7.74) | 1.06 × (0.98–1.23) ≈ | 0.85 × (0.79–1.18) ≈ | 0.88 × (0.82–1.00) **PrimeVue** | 1.07 × (0.99–1.21) ≈ |
| Frames presented without main-thread update (lower is better) | 19.0 % (±4.51) | 0.00 % (±11.3) | 3.25 % (±0.36) | 18.5 % (±2.94) | 14.6 % (±7.74) | 0.77 × (0.18–1.10) ≈ | +14.6 (-10.9 to +21.0) ≈ | 4.50 × (1.02–6.46) **PrimeVue** | 0.79 × (0.18–1.14) ≈ |
| Frames dropped (lower is better) | 0.70 % (±0.23) | 0.00 % (±0.86) | 0.00 % (±0.37) | 1.37 % (±0.48) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (-1.96 to 0.00) ≈ | 0.00 (-0.82 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 59.5 fps (±0.00) | 60.0 fps (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.01 × (1.01–1.01) **Infinite** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.8 ms (±0.04) | 16.7 ms (±0.04) | 16.8 ms (±0.04) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 1.00 × (0.99–1.01) ≈ | 1.00 × (1.00–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 33.4 ms (±0.04) | 16.8 ms (±0.00) | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 1.00 × (1.00–1.00) ≈ | 0.50 × (0.50–0.50) **Infinite** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.79 % (±0.01) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 55.1 ms (±2.23) | 80.9 ms (±3.67) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 24.3 ms (±0.41) | 0.44 × (0.41–0.45) **Infinite** | 0.30 × (0.28–0.31) **Infinite** | +24.3 (+23.9 to +24.9) **PrimeVue** | +24.3 (+23.9 to +24.9) **Element Plus** |
| Main thread: style recalc (lower is better) | 15.4 ms (±0.78) | 38.8 ms (±0.30) | 0.00 ms (±0.00) | 11.0 ms (±0.07) | 31.4 ms (±0.34) | 2.03 × (1.83–2.06) **TanStack** | 0.81 × (0.79–0.82) **Infinite** | +31.4 (+30.9 to +31.8) **PrimeVue** | 2.85 × (2.81–2.89) **Element Plus** |
| Main thread: all tasks (lower is better) | 443 ms (±26.6) | 532 ms (±21.1) | 42.9 ms (±1.29) | 1269 ms (±12.7) | 528 ms (±12.8) | 1.19 × (1.07–1.24) **TanStack** | 0.99 × (0.91–1.03) ≈ | 12.3 × (11.6–12.8) **PrimeVue** | 0.42 × (0.41–0.43) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.31 % (±0.34) | 2.62 % (±0.50) | 0.00 % (±0.00) | 2.22 % (±1.74) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 11.5 % (±1.70) | 13.1 % (±2.48) | 0.00 % (±0.00) | 11.1 % (±8.72) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 14.1 % (±2.31) | 20.0 % (±5.64) | 94.6 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 6.20 % (±0.94) | 13.2 % (±2.68) | 90.2 % (±0.04) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 18.0 rows (±2.17) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 61.0 (±2.28) | 47.0 (±2.17) | 74.0 (±0.00) | 47.0 (±0.55) | 69.0 (±2.12) | 1.13 × (1.06–1.20) **Infinite** | 1.47 × (1.38–1.57) **Infinite** | 0.93 × (0.89–0.96) **PrimeVue** | 1.47 × (1.40–1.54) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 470 ms (±13.3) | 86.2 ms (±7.04) | 802 ms (±17.1) | 22.4 ms (±1.43) | 366 ms (±33.8) | 0.78 × (0.70–0.89) **Infinite** | 4.24 × (3.74–4.98) **AG Grid** | 0.46 × (0.41–0.52) **Infinite** | 16.3 × (14.5–18.8) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 732 ms (±8.39) | 103 ms (±6.20) | 965 ms (±29.6) | 34.9 ms (±5.75) | 484 ms (±23.3) | 0.66 × (0.63–0.72) **Infinite** | 4.72 × (4.39–5.22) **AG Grid** | 0.50 × (0.47–0.55) **Infinite** | 13.9 × (10.7–16.0) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 470 ms (±13.3) | 86.2 ms (±7.04) | 802 ms (±17.1) | 22.4 ms (±1.43) | 366 ms (±33.8) | 0.78 × (0.70–0.89) **Infinite** | 4.24 × (3.74–4.98) **AG Grid** | 0.46 × (0.41–0.52) **Infinite** | 16.3 × (14.5–18.8) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.28 ms (±0.35) | 3.38 ms (±0.26) | 9.67 ms (±1.29) | 6.93 ms (±0.32) | 2.26 ms (±0.05) | 0.53 × (0.45–0.55) **Infinite** | 0.67 × (0.62–0.76) **Infinite** | 0.23 × (0.18–0.24) **Infinite** | 0.33 × (0.31–0.35) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.63 ms (±0.13) | 0.00 ms (±0.00) | 1.08 ms (±0.04) | 19.2 ms (±0.77) | +19.2 (+18.8 to +20.7) **TanStack** | 11.8 × (11.5–14.2) **AG Grid** | +19.2 (+18.8 to +20.7) **PrimeVue** | 17.8 × (16.7–19.2) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2635 ms (±52.7) | 442 ms (±34.2) | 4199 ms (±71.7) | 205 ms (±4.53) | 1981 ms (±95.5) | 0.75 × (0.69–0.80) **Infinite** | 4.48 × (4.13–5.14) **AG Grid** | 0.47 × (0.45–0.50) **Infinite** | 9.68 × (8.94–10.3) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 4876 ms (±289) | 4839 ms (±220) | 10550 ms (±352) | 732 ms (±42.8) | 534 ms (±40.4) | 0.11 × (0.10–0.13) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.64–0.81) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 5157 ms (±398) | 5075 ms (±145) | 10940 ms (±445) | 806 ms (±41.1) | 667 ms (±36.2) | 0.13 × (0.12–0.15) **Infinite** | 0.13 × (0.13–0.15) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.83 × (0.80–0.96) **Infinite** |
| Update to settled (median of updates) (lower is better) | 4876 ms (±289) | 4839 ms (±220) | 10550 ms (±352) | 732 ms (±42.8) | 534 ms (±40.4) | 0.11 × (0.10–0.13) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.64–0.81) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 10.9 ms (±18.4) | 16.5 ms (±1.16) | 16.5 ms (±1.46) | 12.2 ms (±0.13) | 9.97 ms (±13.7) | 0.92 × (0.20–3.74) ≈ | 0.60 × (0.55–2.46) ≈ | 0.60 × (0.51–2.45) ≈ | 0.82 × (0.79–3.32) ≈ |
| Main thread: style recalc (all updates) (lower is better) | 10.1 ms (±18.9) | 0.13 ms (±0.01) | 20.2 ms (±1.90) | 9.74 ms (±0.65) | 22.7 ms (±0.89) | 2.25 × (0.45–4.04) ≈ | 180 × (154–201) **AG Grid** | 1.12 × (0.99–1.28) ≈ | 2.33 × (2.15–2.58) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 25205 ms (±2050) | 25120 ms (±964) | 52912 ms (±1638) | 4006 ms (±193) | 2769 ms (±194) | 0.11 × (0.10–0.13) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.69 × (0.62–0.77) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1618 ms (±35.7) | 285 ms (±8.76) | 651 ms (±14.4) | 40.3 ms (±1.24) | 272 ms (±7.69) | 0.17 × (0.16–0.18) **Infinite** | 0.95 × (0.90–1.00) ≈ | 0.42 × (0.41–0.44) **Infinite** | 6.74 × (6.46–7.14) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1701 ms (±40.6) | 293 ms (±17.3) | 799 ms (±18.3) | 49.6 ms (±1.16) | 382 ms (±24.0) | 0.22 × (0.22–0.25) **Infinite** | 1.30 × (1.16–1.48) **AG Grid** | 0.48 × (0.46–0.54) **Infinite** | 7.69 × (7.43–8.72) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1618 ms (±35.7) | 285 ms (±8.76) | 651 ms (±14.4) | 40.3 ms (±1.24) | 272 ms (±7.69) | 0.17 × (0.16–0.18) **Infinite** | 0.95 × (0.90–1.00) ≈ | 0.42 × (0.41–0.44) **Infinite** | 6.74 × (6.46–7.14) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.11 ms (±0.25) | 4.41 ms (±0.21) | 12.1 ms (±0.44) | 6.03 ms (±0.58) | 4.63 ms (±0.18) | 1.13 × (0.99–1.18) ≈ | 1.05 × (0.99–1.16) ≈ | 0.38 × (0.35–0.40) **Infinite** | 0.77 × (0.64–0.80) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.31 ms (±0.13) | 3.14 ms (±0.24) | 7.70 ms (±0.20) | 1.36 ms (±0.09) | 21.0 ms (±1.52) | 16.1 × (13.6–18.2) **TanStack** | 6.71 × (6.01–7.85) **AG Grid** | 2.73 × (2.54–3.04) **PrimeVue** | 15.4 × (13.8–17.1) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 7253 ms (±134) | 1738 ms (±49.8) | 3407 ms (±31.9) | 308 ms (±4.73) | 1558 ms (±38.8) | 0.21 × (0.21–0.23) **Infinite** | 0.90 × (0.85–0.94) **Infinite** | 0.46 × (0.45–0.48) **Infinite** | 5.06 × (4.96–5.32) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1866 ms (±21.4) | 1014 ms (±39.8) | 0.54 × (0.50–0.56) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2286 ms (±49.1) | 1225 ms (±31.8) | 0.54 × (0.51–0.56) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1866 ms (±21.4) | 1014 ms (±39.8) | 0.54 × (0.50–0.56) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.23 ms (±0.09) | 1.17 ms (±0.04) | 0.52 × (0.50–0.57) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 12.0 ms (±0.43) | +12.0 (+11.6 to +12.5) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9857 ms (±162) | 5415 ms (±261) | 0.55 × (0.51–0.57) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 792 ms (±55.4) | 144 ms (±15.2) | 1356 ms (±291) | 27.4 ms (±1.53) | 505 ms (±46.5) | 0.64 × (0.55–0.72) **Infinite** | 3.50 × (3.08–4.13) **AG Grid** | 0.37 × (0.33–0.63) **Infinite** | 18.5 × (16.4–21.0) **Element Plus** |
| Update delay, p95 (lower is better) | 612 ms (±8.67) | 117 ms (±25.5) | 774 ms (±50.3) | 19.6 ms (±2.40) | 344 ms (±42.3) | 0.56 × (0.55–0.70) **Infinite** | 2.93 × (2.38–4.77) **AG Grid** | 0.44 × (0.40–0.55) **Infinite** | 17.5 × (14.8–22.1) **Element Plus** |
| Frames committed per second (higher is better) | 1.68 fps (±0.02) | 11.4 fps (±1.12) | 1.02 fps (±0.07) | 56.4 fps (±0.58) | 3.11 fps (±0.38) | 1.85 × (1.44–1.90) **Infinite** | 0.27 × (0.21–0.32) **AG Grid** | 3.05 × (2.36–3.35) **Infinite** | 0.06 × (0.04–0.06) **Element Plus** |
| Gap between frames, p95 (lower is better) | 1039 ms (±13.3) | 153 ms (±16.2) | 1539 ms (±111) | 30.4 ms (±0.55) | 456 ms (±44.3) | 0.44 × (0.43–0.51) **Infinite** | 2.99 × (2.56–3.55) **AG Grid** | 0.30 × (0.26–0.35) **Infinite** | 15.0 × (14.3–17.6) **Element Plus** |
| Longest gap between frames (lower is better) | 1224 ms (±20.7) | 220 ms (±53.6) | 1728 ms (±111) | 160 ms (±12.8) | 494 ms (±45.5) | 0.40 × (0.37–0.45) **Infinite** | 2.24 × (1.53–2.77) **AG Grid** | 0.29 × (0.24–0.32) **Infinite** | 3.08 × (2.62–3.47) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4321 ms (±55.3) | 1729 ms (±249) | 5035 ms (±281) | 106 ms (±14.9) | 3705 ms (±117) | 0.86 × (0.84–0.91) **Infinite** | 2.14 × (1.80–2.49) **AG Grid** | 0.74 × (0.72–0.85) **Infinite** | 34.9 × (27.1–37.4) **Element Plus** |
| Main thread: layout (lower is better) | 6.23 ms (±0.18) | 27.0 ms (±2.83) | 10.2 ms (±0.99) | 183 ms (±18.3) | 5.76 ms (±0.52) | 0.92 × (0.77–0.94) **Infinite** | 0.21 × (0.16–0.25) **Infinite** | 0.57 × (0.45–0.63) **Infinite** | 0.03 × (0.02–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 12.4 ms (±1.15) | 0.00 ms (±0.00) | 30.7 ms (±5.29) | 49.2 ms (±4.36) | +49.2 (+41.3 to +49.9) **TanStack** | 3.97 × (3.14–4.51) **AG Grid** | +49.2 (+41.3 to +49.9) **PrimeVue** | 1.60 × (1.10–1.81) **Element Plus** |
| Main thread: all tasks (lower is better) | 4773 ms (±56.2) | 4123 ms (±15.6) | 5351 ms (±291) | 2980 ms (±170) | 4505 ms (±84.3) | 0.94 × (0.92–0.97) **Infinite** | 1.09 × (1.07–1.13) **AG Grid** | 0.84 × (0.82–0.95) **Infinite** | 1.51 × (1.39–1.59) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 4932 ms (±2221) | 6855 ms (±934) | 16040 ms (±2280) | 1274 ms (±111) | 821 ms (±317) | 0.17 × (0.08–0.27) **Infinite** | 0.12 × (0.07–0.20) **Infinite** | 0.05 × (0.03–0.08) **Infinite** | 0.64 × (0.37–1.06) ≈ |
| Update delay, p95 (lower is better) | 4464 ms (±1191) | 5041 ms (±464) | 9797 ms (±1107) | 764 ms (±132) | 614 ms (±44.5) | 0.14 × (0.09–0.16) **Infinite** | 0.12 × (0.11–0.15) **Infinite** | 0.06 × (0.05–0.07) **Infinite** | 0.80 × (0.59–0.91) **Infinite** |
| Frames committed per second (higher is better) | 0.11 fps (±0.02) | 0.09 fps (±0.01) | 0.05 fps (±0.00) | 1.13 fps (±0.17) | 1.80 fps (±0.24) | 16.0 × (11.7–24.3) **Infinite** | 19.5 × (14.2–20.5) **Infinite** | 35.9 × (26.3–44.9) **Infinite** | 1.58 × (1.16–2.35) **Infinite** |
| Gap between frames, p95 (lower is better) | 8912 ms (±2221) | 10835 ms (±934) | 20020 ms (±2280) | 1458 ms (±272) | 755 ms (±146) | 0.08 × (0.06–0.12) **Infinite** | 0.07 × (0.06–0.10) **Infinite** | 0.04 × (0.03–0.05) **Infinite** | 0.52 × (0.37–0.72) **Infinite** |
| Longest gap between frames (lower is better) | 8912 ms (±2221) | 10835 ms (±934) | 20020 ms (±2280) | 1684 ms (±247) | 785 ms (±153) | 0.09 × (0.06–0.12) **Infinite** | 0.07 × (0.07–0.10) **Infinite** | 0.04 × (0.03–0.06) **Infinite** | 0.47 × (0.35–0.66) **Infinite** |
| Long tasks: total blocking time (lower is better) | 8812 ms (±2221) | 10735 ms (±934) | 19920 ms (±2280) | 4938 ms (±118) | 4252 ms (±343) | 0.48 × (0.32–0.55) **Infinite** | 0.40 × (0.37–0.48) **Infinite** | 0.21 × (0.17–0.25) **Infinite** | 0.86 × (0.80–0.99) **Infinite** |
| Main thread: layout (lower is better) | 2.68 ms (±9.84) | 7.56 ms (±0.83) | 8.87 ms (±0.45) | 17.9 ms (±1.43) | 15.5 ms (±0.77) | 5.79 × (0.63–6.59) ≈ | 2.05 × (1.70–2.21) **AG Grid** | 1.75 × (1.55–1.90) **PrimeVue** | 0.87 × (0.79–1.06) ≈ |
| Main thread: style recalc (lower is better) | 2.06 ms (±12.5) | 0.03 ms (±0.00) | 5.36 ms (±0.56) | 13.3 ms (±0.44) | 34.2 ms (±2.32) | 16.6 × (1.15–23.0) **TanStack** | 1315 × (1093–1495) **AG Grid** | 6.37 × (5.18–6.76) **PrimeVue** | 2.57 × (2.32–2.75) **Element Plus** |
| Main thread: all tasks (lower is better) | 8913 ms (±2297) | 10838 ms (±934) | 20053 ms (±2282) | 5429 ms (±109) | 4802 ms (±318) | 0.54 × (0.35–0.60) **Infinite** | 0.44 × (0.41–0.53) **Infinite** | 0.24 × (0.19–0.27) **Infinite** | 0.88 × (0.82–0.98) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1642 ms (±46.2) | 454 ms (±75.5) | 727 ms (±295) | 64.1 ms (±9.21) | 423 ms (±82.5) | 0.26 × (0.16–0.29) **Infinite** | 0.93 × (0.58–1.25) ≈ | 0.58 × (0.32–0.70) **Infinite** | 6.60 × (4.11–8.10) **Element Plus** |
| Update delay, p95 (lower is better) | 1559 ms (±14.2) | 376 ms (±27.1) | 628 ms (±9.36) | 35.7 ms (±1.16) | 286 ms (±6.77) | 0.18 × (0.18–0.19) **Infinite** | 0.76 × (0.67–0.81) **Infinite** | 0.46 × (0.43–0.46) **Infinite** | 8.01 × (7.52–8.29) **Element Plus** |
| Frames committed per second (higher is better) | 0.53 fps (±0.00) | 3.16 fps (±0.05) | 1.30 fps (±0.03) | 27.8 fps (±0.57) | 3.85 fps (±0.12) | 7.21 × (6.72–7.33) **Infinite** | 1.22 × (1.13–1.24) **Infinite** | 2.95 × (2.76–3.02) **Infinite** | 0.14 × (0.13–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2722 ms (±9.29) | 554 ms (±14.1) | 1243 ms (±27.1) | 46.1 ms (±4.45) | 391 ms (±6.26) | 0.14 × (0.14–0.15) **Infinite** | 0.71 × (0.67–0.72) **Infinite** | 0.31 × (0.31–0.33) **Infinite** | 8.47 × (7.46–9.48) **Element Plus** |
| Longest gap between frames (lower is better) | 2834 ms (±7.39) | 586 ms (±23.6) | 1438 ms (±7.02) | 89.1 ms (±3.75) | 396 ms (±10.6) | 0.14 × (0.14–0.15) **Infinite** | 0.68 × (0.63–0.71) **Infinite** | 0.28 × (0.27–0.29) **Infinite** | 4.45 × (4.15–4.72) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 5422 ms (±46.3) | 3682 ms (±75.5) | 4356 ms (±268) | 35.6 ms (±7.09) | 3427 ms (±78.6) | 0.63 × (0.61–0.65) **Infinite** | 0.93 × (0.90–0.96) **Infinite** | 0.79 × (0.71–0.81) **Infinite** | 96.2 × (67.7–104) **Element Plus** |
| Main thread: layout (lower is better) | 2.41 ms (±0.26) | 11.8 ms (±0.18) | 14.8 ms (±1.24) | 120 ms (±1.29) | 11.5 ms (±0.48) | 4.75 × (3.96–5.04) **TanStack** | 0.98 × (0.88–1.00) **Infinite** | 0.78 × (0.65–0.79) **Infinite** | 0.10 × (0.09–0.10) **Infinite** |
| Main thread: style recalc (lower is better) | 1.01 ms (±0.02) | 5.03 ms (±0.12) | 9.09 ms (±0.48) | 21.0 ms (±0.59) | 60.2 ms (±1.71) | 59.7 × (55.7–61.1) **TanStack** | 12.0 × (11.1–12.3) **AG Grid** | 6.62 × (6.07–7.10) **PrimeVue** | 2.86 × (2.70–2.99) **Element Plus** |
| Main thread: all tasks (lower is better) | 5624 ms (±46.2) | 4437 ms (±75.1) | 4708 ms (±295) | 4042 ms (±9.24) | 4407 ms (±83.1) | 0.78 × (0.75–0.79) **Infinite** | 0.99 × (0.96–1.02) ≈ | 0.94 × (0.84–0.96) **Infinite** | 1.09 × (1.05–1.10) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3401 ms (±93.0) | 1393 ms (±176) | 0.41 × (0.32–0.46) **Infinite** |
| Update delay, p95 (lower is better) | 1811 ms (±39.9) | 1132 ms (±110) | 0.63 × (0.53–0.67) **Infinite** |
| Frames committed per second (higher is better) | 0.41 fps (±0.01) | 0.93 fps (±0.03) | 2.29 × (2.21–2.42) **Infinite** |
| Gap between frames, p95 (lower is better) | 3602 ms (±70.2) | 1294 ms (±83.1) | 0.36 × (0.31–0.37) **Infinite** |
| Longest gap between frames (lower is better) | 3799 ms (±77.0) | 1323 ms (±81.3) | 0.35 × (0.30–0.36) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7180 ms (±93.0) | 5097 ms (±176) | 0.71 × (0.67–0.74) **Infinite** |
| Main thread: layout (lower is better) | 1.23 ms (±0.02) | 1.15 ms (±0.03) | 0.94 × (0.91–0.97) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.0 ms (±0.12) | +11.0 (+10.8 to +11.1) **TanStack** |
| Main thread: all tasks (lower is better) | 7382 ms (±93.1) | 5374 ms (±94.6) | 0.73 × (0.72–0.75) **Infinite** |

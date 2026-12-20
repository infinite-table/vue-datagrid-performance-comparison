# TanStack Table vs AG Grid vs PrimeVue DataTable vs Element Plus Table V2 vs Infinite Table — benchmark report

- Run: `ci` · 2026-12-20T21:50:24.351Z
- TanStack Table 9.3.3 · AG Grid 37.0.0 · PrimeVue DataTable 4.5.5 · Element Plus Table V2 2.14.10 · Infinite Table 12.2.0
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
| Time to first rows painted (lower is better) | 667 ms (±11.9) | 2554 ms (±31.9) | 975 ms (±44.0) | 54.9 ms (±3.52) | 519 ms (±15.9) | 0.78 × (0.73–0.80) **Infinite** | 0.20 × (0.19–0.21) **Infinite** | 0.53 × (0.49–0.55) **Infinite** | 9.45 × (8.58–10.3) **Element Plus** |
| Time until settled (lower is better) | 667 ms (±11.9) | 2658 ms (±31.9) | 975 ms (±44.0) | 54.9 ms (±3.52) | 533 ms (±16.0) | 0.80 × (0.75–0.82) **Infinite** | 0.20 × (0.19–0.20) **Infinite** | 0.55 × (0.50–0.57) **Infinite** | 9.71 × (8.82–10.6) **Element Plus** |
| Main thread: layout (lower is better) | 3.88 ms (±0.04) | 6.12 ms (±0.10) | 11.8 ms (±3.06) | 4.98 ms (±0.15) | 3.77 ms (±0.12) | 0.97 × (0.95–1.02) ≈ | 0.61 × (0.60–0.65) **Infinite** | 0.32 × (0.23–0.37) **Infinite** | 0.76 × (0.73–0.80) **Infinite** |
| Main thread: style recalc (lower is better) | 2.25 ms (±0.27) | 12.5 ms (±0.40) | 8.24 ms (±2.73) | 3.16 ms (±0.08) | 9.97 ms (±1.70) | 4.44 × (3.13–6.08) **TanStack** | 0.80 × (0.56–0.90) **Infinite** | 1.21 × (0.66–1.46) ≈ | 3.16 × (2.22–3.57) **Element Plus** |
| Main thread: all tasks (lower is better) | 687 ms (±19.2) | 2593 ms (±35.6) | 1036 ms (±36.7) | 56.7 ms (±3.76) | 568 ms (±16.0) | 0.83 × (0.78–0.87) **Infinite** | 0.22 × (0.21–0.22) **Infinite** | 0.55 × (0.51–0.58) **Infinite** | 10.0 × (9.00–10.7) **Element Plus** |
| Memory retained by grid: total (lower is better) | 303 MB (±0.00) | 659 MB (±0.01) | 21.7 MB (±0.01) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.30 × (0.30–0.30) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.18 × (4.18–4.18) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| JS heap retained by grid (lower is better) | 287 MB (±0.00) | 659 MB (±0.01) | 21.6 MB (±0.02) | 2.78 MB (±0.00) | 90.9 MB (±0.00) | 0.32 × (0.32–0.32) **Infinite** | 0.14 × (0.14–0.14) **Infinite** | 4.21 × (4.20–4.21) **PrimeVue** | 32.7 × (32.7–32.7) **Element Plus** |
| ArrayBuffers retained by grid (lower is better) | 15.3 MB (±0.00) | 0.06 MB (±0.00) | 0.14 MB (±0.03) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.07 × (0.07–0.07) **Infinite** | 0.03 × (0.03–0.06) **Infinite** | 2.01 × (1.98–2.17) **Element Plus** |
| WebAssembly memory (lower is better) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 MB (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| DOM elements in grid (lower is better) | 352 (±0.00) | 634 (±0.00) | 1028 (±0.00) | 992 (±0.00) | 608 (±0.00) | 1.73 × (1.73–1.73) **TanStack** | 0.96 × (0.96–0.96) **Infinite** | 0.59 × (0.59–0.59) **Infinite** | 0.61 × (0.61–0.61) **Infinite** |

## sort-string - 1,000,000 rows

Click the "code" column header (string column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 4719 ms (±321) | 4367 ms (±291) | 11922 ms (±404) | 1118 ms (±62.9) | 1911 ms (±60.2) | 0.40 × (0.39–0.46) **Infinite** | 0.44 × (0.40–0.48) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 1.71 × (1.62–1.91) **Element Plus** |
| Ascending: click to settled (lower is better) | 4719 ms (±321) | 4367 ms (±291) | 11922 ms (±404) | 1118 ms (±62.9) | 1914 ms (±60.5) | 0.41 × (0.39–0.47) **Infinite** | 0.44 × (0.40–0.48) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 1.71 × (1.62–1.91) **Element Plus** |
| Descending: click to sorted rows painted (lower is better) | 4621 ms (±324) | 4264 ms (±213) | 11960 ms (±507) | 1102 ms (±54.2) | 716 ms (±35.6) | 0.15 × (0.14–0.18) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.65 × (0.59–0.70) **Infinite** |
| Descending: click to settled (lower is better) | 4621 ms (±324) | 4264 ms (±213) | 11960 ms (±507) | 1102 ms (±54.2) | 716 ms (±35.6) | 0.15 × (0.14–0.18) **Infinite** | 0.17 × (0.16–0.19) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.65 × (0.59–0.70) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 14.2 ms (±5.15) | 177 ms (±8.33) | 1121 ms (±35.3) | 33.2 ms (±0.55) | 445 ms (±32.5) | 31.5 × (17.8–34.8) **TanStack** | 2.52 × (2.12–2.63) **AG Grid** | 0.40 × (0.33–0.42) **Infinite** | 13.4 × (11.3–13.7) **Element Plus** |
| Unsort: click to settled (lower is better) | 14.2 ms (±5.15) | 177 ms (±8.33) | 1121 ms (±35.3) | 33.2 ms (±0.55) | 713 ms (±24.6) | 50.3 × (28.5–55.1) **TanStack** | 4.03 × (3.72–4.21) **AG Grid** | 0.64 × (0.59–0.68) **Infinite** | 21.4 × (20.0–21.9) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 4722 ms (±321) | 4373 ms (±291) | 11944 ms (±404) | 1215 ms (±127) | 1959 ms (±61.8) | 0.41 × (0.40–0.48) **Infinite** | 0.45 × (0.41–0.49) **Infinite** | 0.16 × (0.15–0.17) **Infinite** | 1.61 × (1.46–1.96) **Element Plus** |
| Descending: main thread, all tasks (lower is better) | 4622 ms (±324) | 4267 ms (±213) | 11980 ms (±506) | 1201 ms (±119) | 711 ms (±36.5) | 0.15 × (0.14–0.18) **Infinite** | 0.17 × (0.15–0.19) **Infinite** | 0.06 × (0.05–0.06) **Infinite** | 0.59 × (0.51–0.67) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 15.2 ms (±3.72) | 180 ms (±8.41) | 1142 ms (±35.5) | 36.1 ms (±0.48) | 446 ms (±33.0) | 29.3 × (18.9–30.1) **TanStack** | 2.48 × (2.09–2.59) **AG Grid** | 0.39 × (0.33–0.42) **Infinite** | 12.4 × (10.4–12.7) **Element Plus** |

## sort-number - 1,000,000 rows

Click the "salary" column header (number column, unique-ish values) three times - the first click sorts ascending (cold), the second one descending, and the third one removes the sort. Measured from pointerdown to the end of the first frame committed with all visible rows sorted - or, for the third click, back in the order of the data (and each row consistent: its cells belong to the same data row).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Ascending: click to sorted rows painted (lower is better) | 3359 ms (±52.6) | 3805 ms (±15.3) | 9651 ms (±222) | 633 ms (±20.4) | 576 ms (±14.8) | 0.17 × (0.17–0.18) **Infinite** | 0.15 × (0.15–0.16) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.91 × (0.85–0.95) **Infinite** |
| Ascending: click to settled (lower is better) | 3359 ms (±52.6) | 3805 ms (±15.3) | 9651 ms (±222) | 633 ms (±20.4) | 580 ms (±14.7) | 0.17 × (0.17–0.18) **Infinite** | 0.15 × (0.15–0.16) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.91 × (0.86–0.96) **Infinite** |
| Descending: click to sorted rows painted (lower is better) | 3245 ms (±30.2) | 3868 ms (±27.0) | 9844 ms (±278) | 725 ms (±21.3) | 595 ms (±38.1) | 0.18 × (0.17–0.20) **Infinite** | 0.15 × (0.14–0.17) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.82 × (0.74–0.89) **Infinite** |
| Descending: click to settled (lower is better) | 3245 ms (±30.2) | 3868 ms (±27.0) | 9844 ms (±278) | 725 ms (±21.3) | 595 ms (±38.1) | 0.18 × (0.17–0.20) **Infinite** | 0.15 × (0.14–0.17) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.82 × (0.74–0.89) **Infinite** |
| Unsort: click to unsorted rows painted (lower is better) | 13.7 ms (±0.50) | 167 ms (±6.17) | 1089 ms (±38.9) | 32.9 ms (±0.43) | 448 ms (±15.9) | 32.6 × (30.6–35.1) **TanStack** | 2.68 × (2.45–2.75) **AG Grid** | 0.41 × (0.38–0.43) **Infinite** | 13.6 × (12.8–14.0) **Element Plus** |
| Unsort: click to settled (lower is better) | 13.7 ms (±0.50) | 167 ms (±6.17) | 1089 ms (±38.9) | 32.9 ms (±0.43) | 730 ms (±21.5) | 53.1 × (49.6–57.2) **TanStack** | 4.36 × (3.99–4.47) **AG Grid** | 0.67 × (0.62–0.70) **Infinite** | 22.2 × (20.7–22.7) **Element Plus** |
| Ascending: main thread, all tasks (lower is better) | 3790 ms (±112) | 3810 ms (±14.9) | 9684 ms (±223) | 737 ms (±20.2) | 618 ms (±15.0) | 0.16 × (0.16–0.17) **Infinite** | 0.16 × (0.16–0.17) **Infinite** | 0.06 × (0.06–0.07) **Infinite** | 0.84 × (0.79–0.87) **Infinite** |
| Descending: main thread, all tasks (lower is better) | 3245 ms (±30.6) | 3871 ms (±25.9) | 9875 ms (±278) | 857 ms (±47.0) | 596 ms (±39.9) | 0.18 × (0.17–0.20) **Infinite** | 0.15 × (0.14–0.17) **Infinite** | 0.06 × (0.06–0.06) **Infinite** | 0.70 × (0.61–0.75) **Infinite** |
| Unsort: main thread, all tasks (lower is better) | 14.6 ms (±0.19) | 170 ms (±6.17) | 1107 ms (±38.9) | 35.4 ms (±0.45) | 448 ms (±17.6) | 30.6 × (28.6–32.1) **TanStack** | 2.63 × (2.40–2.72) **AG Grid** | 0.40 × (0.37–0.42) **Infinite** | 12.7 × (11.8–13.1) **Element Plus** |

## scroll-jump - 1,000,000 rows

Programmatic jumps to 10 far-away scroll positions (like dragging the scrollbar thumb). Measured from setting scrollTop to the end of the first frame committed with the first and last visible rows showing the right content, at the right position.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Jump to rows painted (median of jumps) (lower is better) | 14.7 ms (±0.64) | 28.4 ms (±0.68) | 312 ms (±6.33) | 37.8 ms (±1.22) | 36.1 ms (±0.82) | 2.45 × (2.27–2.58) **TanStack** | 1.27 × (1.21–1.31) **AG Grid** | 0.12 × (0.11–0.12) **Infinite** | 0.95 × (0.91–1.00) **Infinite** |
| Jump to rows painted (worst jump) (lower is better) | 35.5 ms (±1.80) | 66.0 ms (±2.74) | 457 ms (±8.29) | 59.8 ms (±3.78) | 62.3 ms (±7.00) | 1.75 × (1.55–2.06) **TanStack** | 0.94 × (0.84–1.11) ≈ | 0.14 × (0.12–0.16) **Infinite** | 1.04 × (0.90–1.23) ≈ |
| Jump to settled (median of jumps) (lower is better) | 14.7 ms (±0.64) | 28.4 ms (±0.68) | 312 ms (±6.33) | 37.8 ms (±1.22) | 36.1 ms (±0.82) | 2.45 × (2.27–2.58) **TanStack** | 1.27 × (1.21–1.31) **AG Grid** | 0.12 × (0.11–0.12) **Infinite** | 0.95 × (0.91–1.00) **Infinite** |
| Main thread, all tasks (all jumps) (lower is better) | 195 ms (±4.86) | 357 ms (±8.81) | 3504 ms (±30.1) | 493 ms (±8.43) | 522 ms (±11.4) | 2.68 × (2.56–2.74) **TanStack** | 1.46 × (1.40–1.51) **AG Grid** | 0.15 × (0.14–0.15) **Infinite** | 1.06 × (1.00–1.09) **Element Plus** |

## scroll-vertical - 1,000,000 rows

Wheel-scroll down 24000px at 8000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 61.3 % (±19.0) | 49.7 % (±4.07) | 11.7 % (±0.37) | 49.6 % (±0.06) | 79.3 % (±3.59) | 1.29 × (0.79–1.51) ≈ | 1.59 × (1.35–1.69) **Infinite** | 6.75 × (6.49–7.43) **Infinite** | 1.60 × (1.54–1.70) **Infinite** |
| Frames presented without main-thread update (lower is better) | 38.3 % (±18.8) | 47.7 % (±4.41) | 79.8 % (±0.97) | 49.0 % (±0.06) | 20.7 % (±3.78) | -17.5 (-27.8 to +20.7) ≈ | 0.43 × (0.32–0.54) **Infinite** | 0.26 × (0.19–0.30) **Infinite** | 0.42 × (0.31–0.48) **Infinite** |
| Frames dropped (lower is better) | 0.30 % (±0.24) | 2.57 % (±0.83) | 8.45 % (±1.23) | 1.39 % (±0.13) | 0.00 % (±0.27) | -0.30 (-0.67 to +0.31) ≈ | 0.00 × (0.00–0.24) **Infinite** | 0.00 × (0.00–0.07) **Infinite** | 0.00 × (0.00–0.44) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.14) | 57.4 fps (±0.85) | 5.27 fps (±0.07) | 58.7 fps (±0.14) | 40.3 fps (±4.04) | 0.67 × (0.63–0.80) **TanStack** | 0.70 × (0.66–0.83) **AG Grid** | 7.65 × (7.16–9.06) **Infinite** | 0.69 × (0.64–0.81) **Element Plus** |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.05) | 16.8 ms (±0.04) | 377 ms (±30.3) | 16.8 ms (±0.00) | 34.2 ms (±7.09) | 2.05 × (1.99–2.99) **TanStack** | 2.04 × (1.99–2.98) **AG Grid** | 0.09 × (0.08–0.13) **Infinite** | 2.04 × (1.99–2.98) **Element Plus** |
| Worst rAF frame interval (lower is better) | 16.8 ms (±7.38) | 83.3 ms (±14.9) | 433 ms (±9.11) | 33.4 ms (±0.05) | 133 ms (±9.11) | 7.93 × (4.00–7.94) **TanStack** | 1.60 × (1.40–2.67) **AG Grid** | 0.31 × (0.26–0.31) **Infinite** | 3.99 × (3.49–4.00) **Element Plus** |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.24) | 1.69 % (±0.54) | 55.6 % (±2.48) | 2.19 % (±0.25) | 32.0 % (±11.2) | +32.0 (+14.9 to +42.7) **TanStack** | 19.0 × (8.77–25.4) **AG Grid** | 0.58 × (0.27–0.77) **Infinite** | 14.6 × (6.80–19.6) **Element Plus** |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 37.0 ms (±20.9) | 2627 ms (±43.6) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | -37.0 (-55.4 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 83.2 ms (±3.45) | 397 ms (±13.2) | 95.0 ms (±4.89) | 125 ms (±1.75) | 74.0 ms (±1.75) | 0.89 × (0.86–0.96) **Infinite** | 0.19 × (0.18–0.20) **Infinite** | 0.78 × (0.75–0.86) **Infinite** | 0.59 × (0.57–0.61) **Infinite** |
| Main thread: style recalc (lower is better) | 44.9 ms (±5.03) | 119 ms (±9.97) | 59.5 ms (±1.98) | 119 ms (±2.83) | 221 ms (±5.74) | 4.93 × (4.10–5.49) **TanStack** | 1.86 × (1.64–2.00) **AG Grid** | 3.72 × (3.52–3.90) **PrimeVue** | 1.86 × (1.80–1.97) **Element Plus** |
| Main thread: all tasks (lower is better) | 996 ms (±37.3) | 1558 ms (±69.9) | 3239 ms (±58.8) | 2503 ms (±15.7) | 1829 ms (±16.3) | 1.84 × (1.80–1.98) **TanStack** | 1.17 × (1.11–1.24) **AG Grid** | 0.56 × (0.54–0.57) **Infinite** | 0.73 × (0.72–0.74) **Infinite** |

## scroll-horizontal - 1,000,000 rows

Wheel-scroll right/left over all columns, 4 sweeps at 4000px/s (Input.synthesizeScrollGesture - real input pipeline, same gesture for every grid). Frame outcomes come from Chrome's compositor (PipelineReporter): "partial" = frame shown without the main thread's update, "dropped" = no new frame. rAF frame intervals and Long Animation Frames come from the page.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Frames fully presented (higher is better) | 80.3 % (±0.00) | 96.5 % (±11.8) | 96.7 % (±0.72) | 80.1 % (±2.64) | 94.0 % (±5.62) | 1.17 × (1.07–1.24) **Infinite** | 0.97 × (0.88–1.28) ≈ | 0.97 × (0.89–1.03) ≈ | 1.17 × (1.07–1.29) **Infinite** |
| Frames presented without main-thread update (lower is better) | 19.0 % (±0.00) | 3.51 % (±10.7) | 3.28 % (±0.72) | 19.0 % (±2.21) | 6.04 % (±5.62) | 0.32 × (0.04–0.75) **Infinite** | +2.53 (-18.0 to +11.7) ≈ | 1.84 × (0.21–4.37) ≈ | 0.32 × (0.04–0.75) **Infinite** |
| Frames dropped (lower is better) | 0.70 % (±0.00) | 0.00 % (±1.16) | 0.00 % (±0.00) | 1.37 % (±0.69) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 (-2.67 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Main thread frame rate (rAF) (higher is better) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 60.0 fps (±0.00) | 59.5 fps (±0.39) | 60.0 fps (±0.22) | 1.00 × (0.99–1.00) ≈ | 1.00 × (0.99–1.00) ≈ | 1.00 × (0.99–1.00) ≈ | 1.01 × (1.00–1.02) ≈ |
| p95 rAF frame interval (lower is better) | 16.7 ms (±0.04) | 16.7 ms (±0.05) | 16.8 ms (±0.05) | 16.8 ms (±0.05) | 16.7 ms (±0.04) | 1.00 × (0.99–1.01) ≈ | 1.00 × (0.99–1.01) ≈ | 0.99 × (0.99–1.00) ≈ | 0.99 × (0.99–1.00) ≈ |
| Worst rAF frame interval (lower is better) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 16.8 ms (±0.00) | 33.3 ms (±9.07) | 16.8 ms (±7.42) | 1.00 × (1.00–1.99) ≈ | 1.00 × (1.00–1.99) ≈ | 1.00 × (1.00–1.99) ≈ | 0.50 × (0.50–1.00) ≈ |
| rAF intervals > 25ms (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.79 % (±0.66) | 0.00 % (±0.37) | 0.00 (0.00 to +0.83) ≈ | 0.00 (0.00 to +0.83) ≈ | 0.00 (0.00 to +0.83) ≈ | -0.79 (-1.59 to +0.04) ≈ |
| Long animation frames: total blocking (lower is better) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Main thread: layout (lower is better) | 48.4 ms (±2.35) | 73.8 ms (±6.79) | 0.00 ms (±0.00) | 0.00 ms (±0.00) | 22.1 ms (±0.36) | 0.46 × (0.43–0.49) **Infinite** | 0.30 × (0.26–0.33) **Infinite** | +22.1 (+21.5 to +22.4) **PrimeVue** | +22.1 (+21.5 to +22.4) **Element Plus** |
| Main thread: style recalc (lower is better) | 14.2 ms (±0.84) | 35.2 ms (±0.78) | 0.00 ms (±0.00) | 9.01 ms (±0.80) | 27.5 ms (±0.55) | 1.93 × (1.83–2.13) **TanStack** | 0.78 × (0.75–0.81) **Infinite** | +27.5 (+27.3 to +28.6) **PrimeVue** | 3.06 × (2.82–3.47) **Element Plus** |
| Main thread: all tasks (lower is better) | 396 ms (±16.4) | 468 ms (±16.9) | 34.4 ms (±2.46) | 1188 ms (±32.9) | 481 ms (±3.70) | 1.21 × (1.15–1.28) **TanStack** | 1.03 × (0.97–1.06) ≈ | 14.0 × (13.0–15.1) **PrimeVue** | 0.40 × (0.39–0.42) **Infinite** |

## correctness-vertical - 1,000,000 rows

Same kind of vertical wheel gesture, faster (20000px/s). After every painted frame, samples points across the body and checks the cell there is the one that should be there for the current scroll position: "blank" = no cell, "wrong" = a cell for another row/column (stale content, or position lagging behind the scroll). This is the main thread's view of the frame; it reads layout, so it is never combined with the timing passes.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Blank samples (lower is better) | 2.28 % (±1.22) | 2.19 % (±0.47) | 0.00 % (±0.00) | 2.32 % (±1.09) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
| Wrong/stale samples (lower is better) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ | 0.00 (0.00 to 0.00) ≈ |
| Frames with any blank/wrong sample (lower is better) | 11.4 % (±6.08) | 10.9 % (±2.35) | 0.00 % (±0.00) | 11.6 % (±5.46) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ | 0.00 × (0.00–0.00) **Infinite** |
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
| Captured frames with blank rows (lower is better) | 14.3 % (±1.67) | 20.0 % (±3.92) | 94.5 % (±0.07) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Blank body area (avg over frames) (lower is better) | 5.73 % (±0.72) | 11.4 % (±1.63) | 90.1 % (±0.12) | 0.00 % (±0.00) | 0.00 % (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Worst frame: blank rows (lower is better) | 18.0 rows (±2.17) | 18.0 rows (±0.00) | 18.0 rows (±0.00) | 0.00 rows (±0.00) | 0.00 rows (±0.00) | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 × (0.00–0.00) **Infinite** | 0.00 (0.00 to 0.00) ≈ |
| Captured frames (higher is better) | 62.0 (±1.52) | 48.0 (±1.14) | 73.0 (±0.89) | 49.0 (±1.14) | 69.0 (±0.71) | 1.11 × (1.10–1.15) **Infinite** | 1.44 × (1.38–1.47) **Infinite** | 0.95 × (0.92–0.96) **PrimeVue** | 1.41 × (1.38–1.47) **Infinite** |

## updates-low - 1,000,000 rows

Live updates, low frequency. The grid shows the rows in the order of the data. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 478 ms (±14.8) | 84.9 ms (±5.90) | 835 ms (±27.9) | 23.0 ms (±1.55) | 380 ms (±16.7) | 0.79 × (0.72–0.83) **Infinite** | 4.47 × (3.94–4.73) **AG Grid** | 0.45 × (0.43–0.49) **Infinite** | 16.5 × (14.6–17.4) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 729 ms (±19.1) | 100 ms (±9.75) | 1002 ms (±42.7) | 35.0 ms (±3.19) | 494 ms (±19.6) | 0.68 × (0.63–0.71) **Infinite** | 4.92 × (4.07–5.09) **AG Grid** | 0.49 × (0.46–0.53) **Infinite** | 14.1 × (12.7–15.7) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 478 ms (±14.8) | 84.9 ms (±5.90) | 835 ms (±27.9) | 23.0 ms (±1.55) | 380 ms (±16.7) | 0.79 × (0.72–0.83) **Infinite** | 4.47 × (3.94–4.73) **AG Grid** | 0.45 × (0.43–0.49) **Infinite** | 16.5 × (14.6–17.4) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.15 ms (±0.31) | 3.07 ms (±0.30) | 10.3 ms (±0.85) | 9.31 ms (±1.67) | 2.25 ms (±0.07) | 0.54 × (0.49–0.59) **Infinite** | 0.73 × (0.63–0.81) **Infinite** | 0.22 × (0.19–0.23) **Infinite** | 0.24 × (0.21–0.32) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 1.39 ms (±0.12) | 0.00 ms (±0.00) | 1.15 ms (±0.09) | 19.3 ms (±0.66) | +19.3 (+18.6 to +20.2) **TanStack** | 13.8 × (11.9–14.9) **AG Grid** | +19.3 (+18.6 to +20.2) **PrimeVue** | 16.8 × (14.9–18.3) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 2696 ms (±61.5) | 437 ms (±27.3) | 4318 ms (±147) | 209 ms (±3.74) | 2027 ms (±105) | 0.75 × (0.68–0.79) **Infinite** | 4.64 × (4.10–4.81) **AG Grid** | 0.47 × (0.43–0.50) **Infinite** | 9.68 × (8.79–10.1) **Element Plus** |

## updates-low-sorted - 1,000,000 rows

Live updates, low frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 4274 ms (±485) | 4709 ms (±64.0) | 9786 ms (±480) | 686 ms (±33.0) | 502 ms (±30.7) | 0.12 × (0.10–0.13) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.68–0.83) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 4632 ms (±753) | 4845 ms (±106) | 10309 ms (±394) | 754 ms (±40.2) | 726 ms (±47.8) | 0.16 × (0.12–0.17) **Infinite** | 0.15 × (0.13–0.16) **Infinite** | 0.07 × (0.06–0.08) **Infinite** | 0.96 × (0.83–1.04) ≈ |
| Update to settled (median of updates) (lower is better) | 4274 ms (±485) | 4709 ms (±64.0) | 9786 ms (±480) | 686 ms (±33.0) | 502 ms (±30.7) | 0.12 × (0.10–0.13) **Infinite** | 0.11 × (0.10–0.12) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.73 × (0.68–0.83) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 7.46 ms (±0.25) | 17.1 ms (±5.54) | 16.7 ms (±1.78) | 12.3 ms (±2.08) | 9.54 ms (±0.26) | 1.28 × (1.25–1.39) **TanStack** | 0.56 × (0.33–0.60) **Infinite** | 0.57 × (0.48–0.61) **Infinite** | 0.77 × (0.58–0.84) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 5.59 ms (±0.39) | 0.12 ms (±0.01) | 18.8 ms (±2.95) | 9.15 ms (±0.89) | 21.6 ms (±1.03) | 3.86 × (3.61–4.36) **TanStack** | 178 × (162–190) **AG Grid** | 1.15 × (0.86–1.22) ≈ | 2.36 × (2.01–2.56) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 23084 ms (±2002) | 24073 ms (±347) | 49366 ms (±2278) | 3751 ms (±161) | 2703 ms (±225) | 0.12 × (0.10–0.14) **Infinite** | 0.11 × (0.11–0.13) **Infinite** | 0.05 × (0.05–0.06) **Infinite** | 0.72 × (0.67–0.85) **Infinite** |

## updates-low-filtered - 1,000,000 rows

Live updates, low frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1617 ms (±26.5) | 282 ms (±6.23) | 647 ms (±14.2) | 41.5 ms (±1.72) | 268 ms (±7.37) | 0.17 × (0.16–0.17) **Infinite** | 0.95 × (0.91–0.99) **Infinite** | 0.41 × (0.39–0.43) **Infinite** | 6.46 × (6.22–7.09) **Element Plus** |
| Update to rows painted (worst update) (lower is better) | 1685 ms (±22.6) | 290 ms (±16.6) | 780 ms (±7.62) | 49.6 ms (±1.25) | 394 ms (±15.4) | 0.23 × (0.22–0.25) **Infinite** | 1.36 × (1.21–1.43) **AG Grid** | 0.51 × (0.48–0.53) **Infinite** | 7.94 × (7.36–8.35) **Element Plus** |
| Update to settled (median of updates) (lower is better) | 1617 ms (±26.5) | 282 ms (±6.23) | 647 ms (±14.2) | 41.5 ms (±1.72) | 268 ms (±7.37) | 0.17 × (0.16–0.17) **Infinite** | 0.95 × (0.91–0.99) **Infinite** | 0.41 × (0.39–0.43) **Infinite** | 6.46 × (6.22–7.09) **Element Plus** |
| Main thread: layout (all updates) (lower is better) | 4.36 ms (±0.27) | 4.28 ms (±0.17) | 11.8 ms (±4.91) | 6.39 ms (±0.37) | 4.44 ms (±0.31) | 1.02 × (0.98–1.18) ≈ | 1.04 × (0.96–1.18) ≈ | 0.38 × (0.20–0.43) **Infinite** | 0.70 × (0.66–0.80) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 1.46 ms (±0.16) | 3.07 ms (±0.07) | 7.44 ms (±0.10) | 1.43 ms (±0.15) | 20.4 ms (±1.74) | 14.0 × (12.9–18.2) **TanStack** | 6.64 × (6.12–7.54) **AG Grid** | 2.74 × (2.52–3.07) **PrimeVue** | 14.3 × (12.5–17.7) **Element Plus** |
| Main thread: all tasks (all updates) (lower is better) | 7217 ms (±38.2) | 1723 ms (±40.3) | 3351 ms (±38.6) | 306 ms (±3.34) | 1568 ms (±44.5) | 0.22 × (0.21–0.23) **Infinite** | 0.91 × (0.87–0.96) **Infinite** | 0.47 × (0.46–0.49) **Infinite** | 5.12 × (5.03–5.40) **Element Plus** |

## updates-low-grouped - 1,000,000 rows

Live updates, low frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. 5 updates of 1,000 random rows each, one at a time: each update is sent 500 ms after the previous one is painted. An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. Measured from sending the update to the end of the first frame committed with the viewport showing it (the right rows, with the new values, in the right order).

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Update to rows painted (median of updates) (lower is better) | 1782 ms (±15.5) | 985 ms (±19.1) | 0.55 × (0.54–0.56) **Infinite** |
| Update to rows painted (worst update) (lower is better) | 2170 ms (±64.0) | 1178 ms (±20.9) | 0.54 × (0.52–0.57) **Infinite** |
| Update to settled (median of updates) (lower is better) | 1782 ms (±15.5) | 985 ms (±19.1) | 0.55 × (0.54–0.56) **Infinite** |
| Main thread: layout (all updates) (lower is better) | 2.17 ms (±0.13) | 1.16 ms (±0.06) | 0.53 × (0.50–0.62) **Infinite** |
| Main thread: style recalc (all updates) (lower is better) | 0.00 ms (±0.00) | 11.7 ms (±0.44) | +11.7 (+11.2 to +12.3) **TanStack** |
| Main thread: all tasks (all updates) (lower is better) | 9426 ms (±136) | 5158 ms (±105) | 0.55 × (0.54–0.57) **Infinite** |

## updates-high - 1,000,000 rows

Live updates, high frequency. The grid shows the rows in the order of the data. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 785 ms (±117) | 94.6 ms (±42.1) | 863 ms (±314) | 28.2 ms (±0.91) | 504 ms (±122) | 0.64 × (0.41–0.96) **Infinite** | 5.33 × (2.76–7.50) **AG Grid** | 0.58 × (0.33–0.76) **Infinite** | 17.9 × (11.3–22.3) **Element Plus** |
| Update delay, p95 (lower is better) | 592 ms (±13.7) | 110 ms (±12.3) | 771 ms (±10.5) | 19.1 ms (±3.13) | 331 ms (±28.5) | 0.56 × (0.51–0.64) **Infinite** | 3.01 × (2.76–3.81) **AG Grid** | 0.43 × (0.39–0.49) **Infinite** | 17.3 × (13.1–19.9) **Element Plus** |
| Frames committed per second (higher is better) | 1.68 fps (±0.04) | 12.2 fps (±1.19) | 1.04 fps (±0.02) | 56.1 fps (±0.22) | 3.12 fps (±0.14) | 1.86 × (1.74–1.97) **Infinite** | 0.26 × (0.23–0.29) **AG Grid** | 3.00 × (2.80–3.16) **Infinite** | 0.06 × (0.05–0.06) **Element Plus** |
| Gap between frames, p95 (lower is better) | 1014 ms (±16.7) | 139 ms (±13.4) | 1521 ms (±38.4) | 30.3 ms (±0.53) | 441 ms (±18.6) | 0.44 × (0.42–0.47) **Infinite** | 3.17 × (2.70–3.43) **AG Grid** | 0.29 × (0.28–0.31) **Infinite** | 14.6 × (14.1–15.7) **Element Plus** |
| Longest gap between frames (lower is better) | 1185 ms (±19.6) | 239 ms (±39.3) | 1704 ms (±22.7) | 166 ms (±15.9) | 450 ms (±33.5) | 0.38 × (0.37–0.44) **Infinite** | 1.89 × (1.72–2.58) **AG Grid** | 0.26 × (0.26–0.31) **Infinite** | 2.72 × (2.30–3.16) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 4314 ms (±117) | 1534 ms (±255) | 4543 ms (±292) | 114 ms (±10.2) | 3711 ms (±110) | 0.86 × (0.81–0.90) **Infinite** | 2.42 × (2.04–2.96) **AG Grid** | 0.82 × (0.72–0.84) **Infinite** | 32.6 × (28.5–36.5) **Element Plus** |
| Main thread: layout (lower is better) | 5.98 ms (±0.50) | 28.0 ms (±4.80) | 9.99 ms (±0.67) | 175 ms (±7.04) | 5.73 ms (±0.26) | 0.96 × (0.82–1.00) ≈ | 0.20 × (0.15–0.23) **Infinite** | 0.57 × (0.52–0.62) **Infinite** | 0.03 × (0.03–0.03) **Infinite** |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 13.3 ms (±1.27) | 0.00 ms (±0.00) | 28.4 ms (±1.97) | 49.8 ms (±1.93) | +49.8 (+46.8 to +52.2) **TanStack** | 3.74 × (3.39–4.31) **AG Grid** | +49.8 (+46.8 to +52.2) **PrimeVue** | 1.75 × (1.53–1.84) **Element Plus** |
| Main thread: all tasks (lower is better) | 4782 ms (±115) | 4074 ms (±42.2) | 4860 ms (±309) | 2907 ms (±55.1) | 4604 ms (±177) | 0.96 × (0.90–1.01) ≈ | 1.13 × (1.06–1.17) **AG Grid** | 0.95 × (0.83–0.98) **Infinite** | 1.58 × (1.47–1.64) **Element Plus** |

## updates-high-sorted - 1,000,000 rows

Live updates, high frequency. The grid shows sorted by salary, highest first - the updates change the salaries, so rows move. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 5398 ms (±616) | 5653 ms (±601) | 16146 ms (±1470) | 1203 ms (±128) | 847 ms (±263) | 0.16 × (0.09–0.21) **Infinite** | 0.15 × (0.08–0.20) **Infinite** | 0.05 × (0.03–0.07) **Infinite** | 0.70 × (0.40–0.94) **Infinite** |
| Update delay, p95 (lower is better) | 4438 ms (±370) | 4469 ms (±280) | 9838 ms (±758) | 747 ms (±50.7) | 640 ms (±45.1) | 0.14 × (0.12–0.17) **Infinite** | 0.14 × (0.12–0.15) **Infinite** | 0.07 × (0.05–0.07) **Infinite** | 0.86 × (0.75–0.91) **Infinite** |
| Frames committed per second (higher is better) | 0.11 fps (±0.01) | 0.10 fps (±0.01) | 0.05 fps (±0.00) | 1.13 fps (±0.09) | 1.74 fps (±0.12) | 16.3 × (14.5–17.7) **Infinite** | 16.7 × (14.8–19.0) **Infinite** | 34.9 × (31.4–40.7) **Infinite** | 1.54 × (1.37–1.80) **Infinite** |
| Gap between frames, p95 (lower is better) | 9378 ms (±616) | 9633 ms (±601) | 20126 ms (±1470) | 1437 ms (±114) | 759 ms (±45.0) | 0.08 × (0.07–0.09) **Infinite** | 0.08 × (0.07–0.08) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.53 × (0.46–0.56) **Infinite** |
| Longest gap between frames (lower is better) | 9378 ms (±616) | 9633 ms (±601) | 20126 ms (±1470) | 1664 ms (±109) | 776 ms (±52.7) | 0.08 × (0.08–0.09) **Infinite** | 0.08 × (0.07–0.09) **Infinite** | 0.04 × (0.03–0.04) **Infinite** | 0.47 × (0.42–0.51) **Infinite** |
| Long tasks: total blocking time (lower is better) | 9278 ms (±616) | 9533 ms (±601) | 20026 ms (±1470) | 4883 ms (±125) | 4277 ms (±257) | 0.46 × (0.42–0.51) **Infinite** | 0.45 × (0.39–0.49) **Infinite** | 0.21 × (0.18–0.23) **Infinite** | 0.88 × (0.81–0.94) **Infinite** |
| Main thread: layout (lower is better) | 2.72 ms (±0.24) | 6.87 ms (±0.22) | 8.56 ms (±0.33) | 17.6 ms (±0.82) | 15.3 ms (±0.36) | 5.62 × (5.21–6.44) **TanStack** | 2.22 × (2.10–2.32) **AG Grid** | 1.78 × (1.65–1.84) **PrimeVue** | 0.87 × (0.85–0.97) **Infinite** |
| Main thread: style recalc (lower is better) | 2.15 ms (±0.36) | 0.03 ms (±0.01) | 5.29 ms (±0.56) | 13.3 ms (±0.79) | 35.0 ms (±1.48) | 16.3 × (15.2–24.0) **TanStack** | 1205 × (857–1664) **AG Grid** | 6.61 × (5.40–6.92) **PrimeVue** | 2.63 × (2.42–2.89) **Element Plus** |
| Main thread: all tasks (lower is better) | 9379 ms (±700) | 9634 ms (±602) | 20154 ms (±1465) | 5298 ms (±124) | 4829 ms (±261) | 0.51 × (0.45–0.57) **Infinite** | 0.50 × (0.44–0.54) **Infinite** | 0.24 × (0.20–0.25) **Infinite** | 0.91 × (0.84–0.97) **Infinite** |

## updates-high-filtered - 1,000,000 rows

Live updates, high frequency. The grid shows filtered to a salary of at least 115,000 (about half of the rows) - the updates change the salaries, so rows go in and out of the filter. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | AG Grid median (sd) | PrimeVue median (sd) | Element Plus median (sd) | Infinite median (sd) | Infinite vs TanStack | Infinite vs AG Grid | Infinite vs PrimeVue | Infinite vs Element Plus |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 1599 ms (±54.1) | 442 ms (±77.4) | 747 ms (±93.9) | 51.5 ms (±8.71) | 353 ms (±42.7) | 0.22 × (0.19–0.25) **Infinite** | 0.80 × (0.67–1.13) ≈ | 0.47 × (0.37–0.57) **Infinite** | 6.84 × (5.08–7.83) **Element Plus** |
| Update delay, p95 (lower is better) | 1543 ms (±14.6) | 372 ms (±41.7) | 651 ms (±14.6) | 34.9 ms (±0.54) | 314 ms (±22.4) | 0.20 × (0.17–0.21) **Infinite** | 0.84 × (0.71–0.99) **Infinite** | 0.48 × (0.41–0.50) **Infinite** | 8.98 × (7.58–9.23) **Element Plus** |
| Frames committed per second (higher is better) | 0.54 fps (±0.01) | 3.17 fps (±0.06) | 1.27 fps (±0.03) | 28.0 fps (±0.06) | 3.50 fps (±0.18) | 6.51 × (6.39–7.28) **Infinite** | 1.10 × (1.07–1.23) **Infinite** | 2.76 × (2.68–3.06) **Infinite** | 0.12 × (0.12–0.14) **Element Plus** |
| Gap between frames, p95 (lower is better) | 2691 ms (±50.4) | 539 ms (±38.0) | 1287 ms (±29.9) | 42.2 ms (±1.51) | 421 ms (±20.3) | 0.16 × (0.14–0.16) **Infinite** | 0.78 × (0.70–0.87) **Infinite** | 0.33 × (0.29–0.34) **Infinite** | 9.98 × (8.93–10.1) **Element Plus** |
| Longest gap between frames (lower is better) | 2801 ms (±58.8) | 573 ms (±34.6) | 1488 ms (±39.9) | 89.3 ms (±2.20) | 442 ms (±27.6) | 0.16 × (0.14–0.16) **Infinite** | 0.77 × (0.67–0.83) **Infinite** | 0.30 × (0.26–0.31) **Infinite** | 4.96 × (4.31–5.15) **Element Plus** |
| Long tasks: total blocking time (lower is better) | 5379 ms (±54.1) | 3669 ms (±77.4) | 4376 ms (±93.9) | 34.8 ms (±3.33) | 3421 ms (±39.8) | 0.64 × (0.62–0.65) **Infinite** | 0.93 × (0.91–0.97) **Infinite** | 0.78 × (0.76–0.81) **Infinite** | 98.4 × (87.0–108) **Element Plus** |
| Main thread: layout (lower is better) | 2.40 ms (±0.09) | 11.6 ms (±0.28) | 15.3 ms (±0.76) | 122 ms (±0.52) | 10.8 ms (±0.49) | 4.48 × (4.20–4.87) **TanStack** | 0.92 × (0.88–1.00) ≈ | 0.70 × (0.65–0.76) **Infinite** | 0.09 × (0.09–0.10) **Infinite** |
| Main thread: style recalc (lower is better) | 1.03 ms (±0.05) | 5.30 ms (±0.16) | 9.07 ms (±0.44) | 20.7 ms (±0.39) | 56.6 ms (±2.11) | 55.0 × (53.7–60.8) **TanStack** | 10.7 × (10.2–11.5) **AG Grid** | 6.24 × (5.84–6.77) **PrimeVue** | 2.73 × (2.69–2.95) **Element Plus** |
| Main thread: all tasks (lower is better) | 5589 ms (±53.0) | 4423 ms (±77.3) | 4728 ms (±94.0) | 4030 ms (±8.65) | 4334 ms (±43.4) | 0.78 × (0.76–0.79) **Infinite** | 0.98 × (0.96–1.01) ≈ | 0.92 × (0.89–0.94) **Infinite** | 1.08 × (1.06–1.09) **Element Plus** |

## updates-high-grouped - 1,000,000 rows

Live updates, high frequency. The grid shows grouped by department (10 collapsed groups), with the sum of the salaries of each group - the updates change the salaries, so the sums change. A feed of 50 updates a second, of 100 random rows each, for 4 s (200 updates). An update changes salary, bonus, hours, score (by up to ±1%) in new copies of the rows: random rows, plus all the rows in the viewport, so that every update changes what is on screen. Every grid gets the same updates, through the API it documents for changing rows. The page hands the grid the updates once per animation frame: all the ones that arrived since the previous frame, as one update - so a grid that keeps the main thread busy gets them later, and more at once. "Lag at the end" = from the arrival of the last update to the end of the first frame committed with the viewport showing it. "Update delay" = from the arrival of an update to the frame that hands it to the grid. Frames, gaps and blocking time come from the trace, from the first update until the last one is painted: the frames the main thread committed, and the part over 50 ms of every task.

| Metric | TanStack median (sd) | Infinite median (sd) | Infinite vs TanStack |
|---|---:|---:|---:|
| Lag at the end: last update to painted (lower is better) | 3351 ms (±667) | 1452 ms (±118) | 0.43 × (0.35–0.77) **Infinite** |
| Update delay, p95 (lower is better) | 1885 ms (±113) | 1023 ms (±72.3) | 0.54 × (0.50–0.62) **Infinite** |
| Frames committed per second (higher is better) | 0.41 fps (±0.03) | 0.92 fps (±0.02) | 2.27 × (2.20–2.71) **Infinite** |
| Gap between frames, p95 (lower is better) | 3643 ms (±162) | 1204 ms (±67.9) | 0.33 × (0.31–0.37) **Infinite** |
| Longest gap between frames (lower is better) | 3850 ms (±132) | 1246 ms (±63.6) | 0.32 × (0.30–0.35) **Infinite** |
| Long tasks: total blocking time (lower is better) | 7131 ms (±645) | 5132 ms (±114) | 0.72 × (0.69–0.90) **Infinite** |
| Main thread: layout (lower is better) | 1.20 ms (±0.19) | 1.19 ms (±0.02) | 0.99 × (0.91–1.43) ≈ |
| Main thread: style recalc (lower is better) | 0.00 ms (±0.00) | 11.7 ms (±10.6) | +11.7 (+11.2 to +35.2) **TanStack** |
| Main thread: all tasks (lower is better) | 7332 ms (±667) | 5440 ms (±120) | 0.74 × (0.73–0.93) **Infinite** |

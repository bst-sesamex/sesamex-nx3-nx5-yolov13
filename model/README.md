English | [简体中文](./README_cn.md)

# YOLOv13 (Official) Model Files (C1200 & A1000)

See [current performance](../README.md) and [the per-package protocol](../evaluator/README.md). The following demo measurements are separate references. Accuracy results are from earlier evaluations. This benchmark measured performance only. The original C++ demo includes input and output memory synchronization.

- `model/c1200/<submodel>-c1200/`: 10 compiled Aura C1200 sub-model packages (4 complete YOLOv13 models).
- `model/a1000/<submodel>-a1000/`: 10 compiled Kalos A1000 (`A1000B0`) sub-model packages (4 complete YOLOv13 models).

## Default Model

- Detection: `yolov13n_part1-{c1200,a1000}` + `yolov13n_part2-{c1200,a1000}`

Each `<submodel>-{c1200,a1000}/` directory contains `weights.bin`, `<submodel>.meta`, `<submodel>.ModelGraph.bin`, `<submodel>.ModelGraph.bin.txt`, and `<submodel>.sdag.bin`.

## 1. Aura C1200 Sub-Model Packages (`bsnn_sample_internal`)

| Sub-Model Directory | DAGs | Weight / Total Alloc | `bsnn_sample` Default FPS (ms) | `bsnn_sample` `-p 1` FPS (ms) |
|---|:---:|:---:|---:|---:|
| `yolov13n_part1-c1200` | 138 | 1.80 MB / 0.09 GB | 34.88 (28.67) | 33.60 (29.76) |
| `yolov13n_part2-c1200` | 183 | 2.26 MB / 0.03 GB | 125.80 (7.95) | 115.95 (8.62) |
| `yolov13s_part1-c1200` | 138 | 4.82 MB / 0.16 GB | 19.46 (51.39) | 19.21 (52.06) |
| `yolov13s_part2-c1200` | 183 | 6.73 MB / 0.06 GB | 88.36 (11.32) | 84.79 (11.79) |
| `yolov13l_part1-c1200` | 189 | 7.63 MB / 0.42 GB | 7.98 (125.31) | 7.88 (126.90) |
| `yolov13l_part2-c1200` | 184 | 11.95 MB / 0.15 GB | 22.41 (44.62) | 21.93 (45.60) |
| `yolov13l_part3-c1200` | 169 | 14.55 MB / 0.12 GB | 65.68 (15.23) | 62.45 (16.01) |
| `yolov13x_part1-c1200` | 189 | 15.22 MB / 0.06 GB | 5.68 (176.06) | 5.65 (176.99) |
| `yolov13x_part2-c1200` | 184 | 0.03 GB / 0.24 GB | 15.41 (64.89) | 15.22 (65.70) |
| `yolov13x_part3-c1200` | 169 | 0.03 GB / 0.18 GB | 44.82 (22.31) | 42.62 (23.46) |

## 2. Kalos A1000 Sub-Model Packages (`bsnn_sample_internal`)

| Sub-Model Directory | Weight / Total Alloc | `bsnn_sample` Default FPS (ms) | `bsnn_sample` `-p 1` FPS (ms) |
|---|:---:|---:|---:|
| `yolov13n_part1-a1000` | 1.9 MB / 0.06 GB | 25.43 (39.32) | 18.58 (53.82) |
| `yolov13n_part2-a1000` | 2.4 MB / 0.03 GB | 77.39 (12.92) | 60.30 (16.58) |
| `yolov13s_part1-a1000` | 4.82 MB / 0.12 GB | 14.90 (67.11) | 10.73 (93.20) |
| `yolov13s_part2-a1000` | 6.99 MB / 0.06 GB | 47.29 (21.15) | 33.98 (29.43) |
| `yolov13l_part1-a1000` | 7.63 MB / 0.34 GB | 7.17 (139.47) | 4.80 (208.33) |
| `yolov13l_part2-a1000` | 12.26 MB / 0.11 GB | 14.99 (66.71) | 10.42 (95.97) |
| `yolov13l_part3-a1000` | 14.55 MB / 0.12 GB | 49.83 (20.07) | 39.94 (25.04) |
| `yolov13x_part1-a1000` | 15.22 MB / 0.05 GB | 4.64 (215.52) | 3.16 (316.46) |
| `yolov13x_part2-a1000` | 0.03 GB / 0.18 GB | 10.43 (95.88) | 7.04 (142.05) |
| `yolov13x_part3-a1000` | 0.03 GB / 0.18 GB | 32.84 (30.45) | 26.30 (38.02) |

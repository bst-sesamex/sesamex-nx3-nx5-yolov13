# yolov13 · `yolov13n_part1-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov13n`

## Test environment

| Item | Value |
|---|---|
| Board | Kalos · NX-3 (A1000) |
| System | BST OS `2.1.0_20261117-001338_371859`, kernel `5.10.59+2.0.0-rt52` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.1.5`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **52.026 ms** (rounds: 52.026, 52.026, 52.022 ms, 20 inferences per round) |
| Equivalent rate | **19.22 FPS** |
| Probe latency | 52.064 ms |
| NPU memory | 62.9 MiB (weights 1.8 MiB, internal 58.8 MiB, I/O 2.3 MiB) |
| Stability | 96 inferences in 5.03 s, 0 failures |
| `yolov13n` (each package once) | **67.484 ms / 14.82 FPS** |
| Model UID | `0x846961fb` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 128 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 128 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 256 × 20 × 20 × 1 | INT16 | DWH |

## Package

Directory `model/a1000/yolov13n_part1-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 1,888,640 | `9b68804f1f00c48850bbc4abc7a78a5bdc9ceeb0beaf7b0cc75e566a969ea156` |
| `yolov13n_part1.ModelGraph.bin` | 1,140 | `1c778c7481db9c71e2f160958999cb1361183620e097d2c7ed4d327a2fe5cf17` |
| `yolov13n_part1.ModelGraph.bin.txt` | 20,282 | `2ab571dd1d04bc2586547c6ac5f4f91503c808195fec13b0d12b8ddaabf08a1a` |
| `yolov13n_part1.meta` | 2,681 | `3d2656b776e248a25b620a4aafa92732a44b41eb3666c65ea9d2b881af823446` |
| `yolov13n_part1.sdag.bin` | 134,656 | `79e4e565d8b0a57c287532266fa19143a25b383ee2c7496fc3f231a7e9de53b9` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13n_part1-a1000
```

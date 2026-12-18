# yolov13 · `yolov13s_part1-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov13s`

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
| Latency (median) | **91.079 ms** (rounds: 91.106, 91.079, 91.077 ms, 8 inferences per round) |
| Equivalent rate | **10.98 FPS** |
| Probe latency | 91.115 ms |
| NPU memory | 125.6 MiB (weights 4.8 MiB, internal 117.3 MiB, I/O 3.5 MiB) |
| Stability | 55 inferences in 5.03 s, 0 failures |
| `yolov13s` (each package once) | **119.523 ms / 8.37 FPS** |
| Model UID | `0xfb3b55cf` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 256 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 256 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 512 × 20 × 20 × 1 | INT16 | DWH |

## Package

Directory `model/a1000/yolov13s_part1-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 5,053,696 | `2778d73c16a5430e47a437ef1ba1221a59268b5e155d5ce5c26ca654ee11c445` |
| `yolov13s_part1.ModelGraph.bin` | 1,140 | `1c778c7481db9c71e2f160958999cb1361183620e097d2c7ed4d327a2fe5cf17` |
| `yolov13s_part1.ModelGraph.bin.txt` | 20,282 | `2ab571dd1d04bc2586547c6ac5f4f91503c808195fec13b0d12b8ddaabf08a1a` |
| `yolov13s_part1.meta` | 2,680 | `23a5cd337789b49a6af111f150d89cfd2e26794a985dfe619ae9e635ca332535` |
| `yolov13s_part1.sdag.bin` | 177,664 | `6738857d9e60450013f37f6f47c5471cc6cfa2cd052915cefb1787b7fb4c609a` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13s_part1-a1000
```

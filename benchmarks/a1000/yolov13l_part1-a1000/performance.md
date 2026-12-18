# yolov13 · `yolov13l_part1-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov13l`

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
| Latency (median) | **204.130 ms** (rounds: 204.130, 204.131, 204.130 ms, 8 inferences per round) |
| Equivalent rate | **4.90 FPS** |
| Probe latency | 204.156 ms |
| NPU memory | 343.6 MiB (weights 7.6 MiB, internal 330.9 MiB, I/O 5.1 MiB) |
| Stability | 25 inferences in 5.12 s, 0 failures |
| `yolov13l` (each package once) | **321.189 ms / 3.11 FPS** |
| Model UID | `0x7cffc2e1` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 512 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 512 × 40 × 40 × 1 | INT8 | DWH |

## Package

Directory `model/a1000/yolov13l_part1-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 7,998,464 | `58ef54f0a029de1bd6e9d5f592586e2026e3c8f8ec3e0b0daab40f097759d48a` |
| `yolov13l_part1.ModelGraph.bin` | 1,560 | `d29c229f2996420487b5479df0daec46f0b5ccfb585e264dc310a3d80ae8f338` |
| `yolov13l_part1.ModelGraph.bin.txt` | 27,851 | `081de46abbf3ffadfec91c20311f4d849c64ed5a2448ebd75a679ea796e47de5` |
| `yolov13l_part1.meta` | 2,116 | `115826e78f5de130f949adcf3e675929d2f09898bb71948db1bd749728f77a0f` |
| `yolov13l_part1.sdag.bin` | 363,264 | `e8476fdaf3b33805565e2d2dbf03d1bb144a57aeddf9375d8bfb227d6168bcc0` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13l_part1-a1000
```

# yolov13 · `yolov13x_part1-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov13x`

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
| Latency (median) | **309.211 ms** (rounds: 309.182, 309.211, 309.220 ms, 3 inferences per round) |
| Equivalent rate | **3.23 FPS** |
| Probe latency | 309.247 ms |
| NPU memory | 48.0 MiB (weights 15.2 MiB, internal 25.8 MiB, I/O 7.0 MiB) |
| Stability | 17 inferences in 5.27 s, 0 failures |
| `yolov13x` (each package once) | **486.565 ms / 2.06 FPS** |
| Model UID | `0x827b4beb` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 768 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 768 × 40 × 40 × 1 | INT8 | DWH |

## Package

Directory `model/a1000/yolov13x_part1-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 15,963,648 | `b19cc7ac1108f67ab2e868cf94fe319d9c2030c3e9f9ca5393349a516bc8fab2` |
| `yolov13x_part1.ModelGraph.bin` | 1,560 | `d29c229f2996420487b5479df0daec46f0b5ccfb585e264dc310a3d80ae8f338` |
| `yolov13x_part1.ModelGraph.bin.txt` | 27,851 | `081de46abbf3ffadfec91c20311f4d849c64ed5a2448ebd75a679ea796e47de5` |
| `yolov13x_part1.meta` | 2,116 | `19be5fc2a23c92caf8d293eda1d5cafc68d876a13ddba0e609b66840b297a84d` |
| `yolov13x_part1.sdag.bin` | 473,856 | `525eb352aad3e9905ec1bf884c5ba58b8f354431c8b3bda2d64e98007749a0fd` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13x_part1-a1000
```

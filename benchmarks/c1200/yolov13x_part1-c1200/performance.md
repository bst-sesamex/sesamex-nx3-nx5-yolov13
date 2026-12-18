# yolov13 · `yolov13x_part1-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov13x`

## Test environment

| Item | Value |
|---|---|
| Board | Aura · NX-5 (C1200) |
| System | BST OS `V2.1.1_20261210-224245_391612`, kernel `6.1.64-rt17` |
| Runtime | libbsnnrt `0.13.0`, bstnpu `0.2.3`, firmware `master-v8.0.0`, auto engine |
| Tool | `tools/bench/bsnn_bench` (native C++17 build) |
| Method | Random input, batch 1. One untimed warm-up. Each of three rounds averages N synchronous `bsnn_run` + `bsnn_wait` calls. Report the median of the round means. Exclude input copies, explicit memory synchronization, CPU preprocessing and postprocessing. |
| Round length | A separate probe selects 50, 20, 8 or 3 calls per round at thresholds of 15, 80 and 300 ms. |
| Stability | Separate back-to-back run for at least 5 seconds after timing. |
| Date | 2026-12-18 |

## Results

| Item | Value |
|---|---|
| Timing status | Completed |
| Latency (median) | **175.843 ms** (rounds: 175.843, 175.812, 175.908 ms, 8 inferences per round) |
| Equivalent rate | **5.69 FPS** |
| Probe latency | 175.951 ms |
| NPU memory | 62.3 MiB (weights 15.2 MiB, internal 40.0 MiB, I/O 7.0 MiB) |
| Stability | 29 inferences in 5.11 s, 0 failures |
| `yolov13x` (each package once) | **263.715 ms / 3.79 FPS** |
| Model UID | `0x0f3633ea` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 768 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 768 × 40 × 40 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/yolov13x_part1-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 15,963,648 | `77a3a81d79b0fe9f1dd68bb3146ed568a9540f2f58f2c49a59e586a71055e533` |
| `yolov13x_part1.ModelGraph.bin` | 1,560 | `d29c229f2996420487b5479df0daec46f0b5ccfb585e264dc310a3d80ae8f338` |
| `yolov13x_part1.ModelGraph.bin.txt` | 27,851 | `081de46abbf3ffadfec91c20311f4d849c64ed5a2448ebd75a679ea796e47de5` |
| `yolov13x_part1.meta` | 2,113 | `f816b544551ff7b3f503ed7a3226cfb0ddf2b18515bd0bc444f01aeceafa088f` |
| `yolov13x_part1.sdag.bin` | 471,808 | `1261ac244b11816c3ad13aba76c1429cd79a81a1e299ed4eb8e376bc8d4aa4e1` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13x_part1-c1200
```

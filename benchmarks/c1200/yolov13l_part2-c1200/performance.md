# yolov13 · `yolov13l_part2-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov13l`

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
| Latency (median) | **45.020 ms** (rounds: 45.020, 45.011, 45.036 ms, 20 inferences per round) |
| Equivalent rate | **22.21 FPS** |
| Probe latency | 44.888 ms |
| NPU memory | 154.8 MiB (weights 12.0 MiB, internal 137.2 MiB, I/O 5.7 MiB) |
| Stability | 110 inferences in 5.03 s, 0 failures |
| `yolov13l` (each package once) | **186.542 ms / 5.36 FPS** |
| Model UID | `0xf354a203` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 512 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 512 × 40 × 40 × 1 | INT8 | DWH |
| out 0 | 512 × 20 × 20 × 1 | INT8 | DWH |
| out 1 | 512 × 40 × 40 × 1 | INT16 | DWH |

## Package

Directory `model/c1200/yolov13l_part2-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 12,535,424 | `0dd66322a3632883d59a5e207bf2049981278ac4ef174af3bc1764c335a022cd` |
| `yolov13l_part2.ModelGraph.bin` | 1,516 | `82fa2234e1bab4fa7bbce3e926fd66730208fc5ca51f83c4cdcbf5688d3df56f` |
| `yolov13l_part2.ModelGraph.bin.txt` | 27,098 | `84dbb77f1f3d469adcbf7b3045809f8ad085bdf108253f4b289a2742de388eb0` |
| `yolov13l_part2.meta` | 2,673 | `9002e60630992adea36ccb9d612255d3a3c30b75a3af7ede6e335982fc89ce5f` |
| `yolov13l_part2.sdag.bin` | 177,664 | `e1c476da881a1c091c6fabe8eede6b866d99d4376ab2d0fab6c9026cf04df2b8` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13l_part2-c1200
```

# yolov13 · `yolov13s_part2-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov13s`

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
| Latency (median) | **11.464 ms** (rounds: 11.468, 11.464, 11.461 ms, 50 inferences per round) |
| Equivalent rate | **87.23 FPS** |
| Probe latency | 11.463 ms |
| NPU memory | 63.6 MiB (weights 6.7 MiB, internal 53.2 MiB, I/O 3.7 MiB) |
| Stability | 421 inferences in 5.00 s, 0 failures |
| `yolov13s` (each package once) | **63.029 ms / 15.87 FPS** |
| Model UID | `0x9079026f` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 256 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 256 × 40 × 40 × 1 | INT8 | DWH |
| in 2 | 512 × 20 × 20 × 1 | INT8 | DWH |
| out 0 | 144 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 144 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 144 × 20 × 20 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/yolov13s_part2-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 7,058,176 | `ae89b3c93d849b375557ea1ca16694f63b0cbe0357af39c1fea41bf8be32116b` |
| `yolov13s_part2.ModelGraph.bin` | 1,520 | `df371025d0b72426d34a61dcd400b46b7ac4076772e3fa6410edf551750cd3ed` |
| `yolov13s_part2.ModelGraph.bin.txt` | 26,973 | `5afb2ab79fe131b9d7cc0db49aaf2a0139085a1925e8ed256e6ee064ab45d6cc` |
| `yolov13s_part2.meta` | 9,819 | `658329daab87d87c90893f4c280f752dd311ace8b6f018f8711e437abcb0a50c` |
| `yolov13s_part2.sdag.bin` | 127,232 | `ae199a6abfa6307cb9c6fefad3a95176200d911e21ae673431b5fd78d78f19ce` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13s_part2-c1200
```

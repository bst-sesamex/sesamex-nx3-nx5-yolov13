# yolov13 · `yolov13n_part2-c1200`

NX-5 (C1200) · BSTNNX `8.3.1-de1720ad` · model `yolov13n`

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
| Latency (median) | **8.095 ms** (rounds: 8.095, 8.081, 8.101 ms, 50 inferences per round) |
| Equivalent rate | **123.54 FPS** |
| Probe latency | 8.074 ms |
| NPU memory | 35.0 MiB (weights 2.3 MiB, internal 30.1 MiB, I/O 2.6 MiB) |
| Stability | 602 inferences in 5.00 s, 0 failures |
| `yolov13n` (each package once) | **36.923 ms / 27.08 FPS** |
| Model UID | `0xb56e8158` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 128 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 128 × 40 × 40 × 1 | INT8 | DWH |
| in 2 | 256 × 20 × 20 × 1 | INT8 | DWH |
| out 0 | 144 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 144 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 144 × 20 × 20 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/yolov13n_part2-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 2,372,544 | `e6f952de644c6d0fcf4c5df413d314ac571a40b36b6d45a6bcd0229a1d71c9f4` |
| `yolov13n_part2.ModelGraph.bin` | 1,520 | `df371025d0b72426d34a61dcd400b46b7ac4076772e3fa6410edf551750cd3ed` |
| `yolov13n_part2.ModelGraph.bin.txt` | 26,973 | `5afb2ab79fe131b9d7cc0db49aaf2a0139085a1925e8ed256e6ee064ab45d6cc` |
| `yolov13n_part2.meta` | 9,675 | `0a60a0e10ac876bb93990fdf6cdb9ebf41aefd404fb5d4359a037b3082b9aa2d` |
| `yolov13n_part2.sdag.bin` | 125,184 | `bbbe682087440a5e8244fa517f64bc44f415f4377d9145287547f764ec7ff1a3` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13n_part2-c1200
```

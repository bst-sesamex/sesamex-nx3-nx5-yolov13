# yolov13 · `yolov13n_part2-a1000`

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
| Latency (median) | **15.458 ms** (rounds: 15.458, 15.441, 15.460 ms, 20 inferences per round) |
| Equivalent rate | **64.69 FPS** |
| Probe latency | 15.450 ms |
| NPU memory | 32.5 MiB (weights 2.3 MiB, internal 27.9 MiB, I/O 2.2 MiB) |
| Stability | 318 inferences in 5.02 s, 0 failures |
| `yolov13n` (each package once) | **67.484 ms / 14.82 FPS** |
| Model UID | `0x63f44a36` |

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

Directory `model/a1000/yolov13n_part2-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 2,460,864 | `0e6bffcf9edc1f76513f5ec213f94e6c73e66ed3e122d54154cd4945849685fb` |
| `yolov13n_part2.ModelGraph.bin` | 1,592 | `0e572ded0710fd1059c9c987711466c6bbb1d0e3a0bf7154868f93bd9489de30` |
| `yolov13n_part2.ModelGraph.bin.txt` | 28,153 | `dc61b0e4c25df6d3a0b32fb810d2bc76873ea7b699b1a65cf1eb13b153648961` |
| `yolov13n_part2.meta` | 9,677 | `66c3417fcc994da11c534e2fa6398c5bc0b08eb9a668b9f3228f7dd0b03d42de` |
| `yolov13n_part2.sdag.bin` | 142,592 | `2849f8763884cab516a327a513103c8500f81d938327164a7971d466e3f95491` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13n_part2-a1000
```

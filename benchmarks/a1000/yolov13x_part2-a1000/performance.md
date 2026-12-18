# yolov13 · `yolov13x_part2-a1000`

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
| Latency (median) | **140.584 ms** (rounds: 140.618, 140.584, 140.584 ms, 8 inferences per round) |
| Equivalent rate | **7.11 FPS** |
| Probe latency | 140.539 ms |
| NPU memory | 186.4 MiB (weights 27.6 MiB, internal 150.3 MiB, I/O 8.5 MiB) |
| Stability | 36 inferences in 5.13 s, 0 failures |
| `yolov13x` (each package once) | **486.565 ms / 2.06 FPS** |
| Model UID | `0xda2e0041` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 768 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 768 × 40 × 40 × 1 | INT8 | DWH |
| out 0 | 768 × 20 × 20 × 1 | INT8 | DWH |
| out 1 | 768 × 40 × 40 × 1 | INT16 | DWH |

## Package

Directory `model/a1000/yolov13x_part2-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 28,894,144 | `8c8bce757cc917f20e6cc38ed7e8aac20a0997c5d5ab4896a14f88edbad67a9f` |
| `yolov13x_part2.ModelGraph.bin` | 1,596 | `10099014777de1227a6a7eb3814ca4dcbf6e35f438da7b208c2e7f92f12812d9` |
| `yolov13x_part2.ModelGraph.bin.txt` | 28,628 | `0d8e969047486332c106c0d3fe21d3f12e4a0200bf72dc377d62b6109fae9c60` |
| `yolov13x_part2.meta` | 2,676 | `217f06b905e7f911d9444426a71df22b4ac5c07e5bb5b030c761a543ae52b439` |
| `yolov13x_part2.sdag.bin` | 242,688 | `92489d35e561af4822c0a8322332e38435928e2225f50fce48c4534dcf2c8701` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13x_part2-a1000
```

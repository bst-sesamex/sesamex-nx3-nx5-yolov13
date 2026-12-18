# yolov13 · `yolov13l_part2-a1000`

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
| Latency (median) | **92.551 ms** (rounds: 92.703, 92.546, 92.551 ms, 8 inferences per round) |
| Equivalent rate | **10.80 FPS** |
| Probe latency | 92.531 ms |
| NPU memory | 115.7 MiB (weights 12.3 MiB, internal 97.7 MiB, I/O 5.7 MiB) |
| Stability | 54 inferences in 5.07 s, 0 failures |
| `yolov13l` (each package once) | **321.189 ms / 3.11 FPS** |
| Model UID | `0x21faa5f3` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 512 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 512 × 40 × 40 × 1 | INT8 | DWH |
| out 0 | 512 × 20 × 20 × 1 | INT8 | DWH |
| out 1 | 512 × 40 × 40 × 1 | INT16 | DWH |

## Package

Directory `model/a1000/yolov13l_part2-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 12,852,992 | `ebedfe0cbe003c97c471e33439dbd001932c0936058e059c31c36ed936cfab71` |
| `yolov13l_part2.ModelGraph.bin` | 1,564 | `c3255e58eb35724b49570b683f2f4b05ca03ba3c6d05c6311ddc3aa0f410854a` |
| `yolov13l_part2.ModelGraph.bin.txt` | 28,008 | `22a2b5bb8ad4aa546eaf0f4c2deb78798db3b028029414bbce76c74be6007fda` |
| `yolov13l_part2.meta` | 2,674 | `caf56d52c9a503eb8db74ee2bc1da27f430b2a2cabfca8c93d11e14ba5189b98` |
| `yolov13l_part2.sdag.bin` | 200,192 | `ae4dc2f2c4be9cde00f57723e55149ec75b710112d57fec325a8da04be9a751e` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13l_part2-a1000
```

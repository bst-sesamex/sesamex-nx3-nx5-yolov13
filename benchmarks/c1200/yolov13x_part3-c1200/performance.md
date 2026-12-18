# yolov13 · `yolov13x_part3-c1200`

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
| Latency (median) | **22.496 ms** (rounds: 22.505, 22.483, 22.496 ms, 20 inferences per round) |
| Equivalent rate | **44.45 FPS** |
| Probe latency | 22.429 ms |
| NPU memory | 185.9 MiB (weights 29.9 MiB, internal 147.1 MiB, I/O 8.9 MiB) |
| Stability | 210 inferences in 5.00 s, 0 failures |
| `yolov13x` (each package once) | **263.715 ms / 3.79 FPS** |
| Model UID | `0xcaa617f7` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 768 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 768 × 40 × 40 × 1 | INT8 | DWH |
| in 2 | 768 × 20 × 20 × 1 | INT8 | DWH |
| in 3 | 768 × 40 × 40 × 1 | INT8 | DWH |
| out 0 | 144 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 144 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 144 × 20 × 20 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/yolov13x_part3-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 31,352,448 | `d739f99cfd329c28558041d80e5b6718f340221ac52cc745014478a8745da4e2` |
| `yolov13x_part3.ModelGraph.bin` | 1,400 | `d85ad23711c5710e81ff8bbfbf586e901387daf9aab9dae92d16b637190b345a` |
| `yolov13x_part3.ModelGraph.bin.txt` | 24,926 | `c1db36b9d17a11a56b6cdbbbeb9c6edf80676cee2770663f75cdd9bcd1c6b93f` |
| `yolov13x_part3.meta` | 10,309 | `42dd5b9d9a7220895318dfc8ad8da565f4248c8e700c8625a035cb6fbcca97a4` |
| `yolov13x_part3.sdag.bin` | 118,272 | `aa0eb2d9067cf23c274a6af9c23314701d22437fb4e380e71591d0ae6a9f3eb2` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13x_part3-c1200
```

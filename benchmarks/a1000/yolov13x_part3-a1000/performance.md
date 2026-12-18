# yolov13 · `yolov13x_part3-a1000`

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
| Latency (median) | **36.770 ms** (rounds: 36.757, 36.771, 36.770 ms, 20 inferences per round) |
| Equivalent rate | **27.20 FPS** |
| Probe latency | 36.646 ms |
| NPU memory | 185.2 MiB (weights 29.9 MiB, internal 146.8 MiB, I/O 8.5 MiB) |
| Stability | 128 inferences in 5.02 s, 0 failures |
| `yolov13x` (each package once) | **486.565 ms / 2.06 FPS** |
| Model UID | `0xee7e37a5` |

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

Directory `model/a1000/yolov13x_part3-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 31,352,448 | `ab69a75d7968320188532686f480b1cca3135ae2bab8906d4917adac56a08bf9` |
| `yolov13x_part3.ModelGraph.bin` | 1,400 | `d85ad23711c5710e81ff8bbfbf586e901387daf9aab9dae92d16b637190b345a` |
| `yolov13x_part3.ModelGraph.bin.txt` | 24,926 | `c1db36b9d17a11a56b6cdbbbeb9c6edf80676cee2770663f75cdd9bcd1c6b93f` |
| `yolov13x_part3.meta` | 10,311 | `dc329ecfc9c8fe619add86c87b9440b55f210007be82f5b8441465e723999446` |
| `yolov13x_part3.sdag.bin` | 118,272 | `f80395e80f5822015aa897fc96252a8e4aeb22c611af253b91b5205373a26330` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13x_part3-a1000
```

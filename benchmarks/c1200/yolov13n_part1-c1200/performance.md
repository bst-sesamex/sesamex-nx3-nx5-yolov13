# yolov13 · `yolov13n_part1-c1200`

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
| Latency (median) | **28.828 ms** (rounds: 28.828, 28.801, 28.846 ms, 20 inferences per round) |
| Equivalent rate | **34.69 FPS** |
| Probe latency | 28.735 ms |
| NPU memory | 88.4 MiB (weights 1.8 MiB, internal 84.2 MiB, I/O 2.3 MiB) |
| Stability | 173 inferences in 5.02 s, 0 failures |
| `yolov13n` (each package once) | **36.923 ms / 27.08 FPS** |
| Model UID | `0x4fd316eb` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 128 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 128 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 256 × 20 × 20 × 1 | INT16 | DWH |

## Package

Directory `model/c1200/yolov13n_part1-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 1,888,640 | `6223a6b6bf57e94ed1dabc60bfeeb752ee16a59be7b5c6374b0662980a6c0260` |
| `yolov13n_part1.ModelGraph.bin` | 1,140 | `1c778c7481db9c71e2f160958999cb1361183620e097d2c7ed4d327a2fe5cf17` |
| `yolov13n_part1.ModelGraph.bin.txt` | 20,282 | `2ab571dd1d04bc2586547c6ac5f4f91503c808195fec13b0d12b8ddaabf08a1a` |
| `yolov13n_part1.meta` | 2,679 | `ed69413f76049f1acc5a753ea719566cca06cf45d2674e5202307a98d3952448` |
| `yolov13n_part1.sdag.bin` | 133,632 | `e19ddf52361d7244e61d6a22c89a1d48e6a43689b62be2ed425342c979c82ce7` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13n_part1-c1200
```

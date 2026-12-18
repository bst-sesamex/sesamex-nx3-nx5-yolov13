# yolov13 · `yolov13s_part1-c1200`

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
| Latency (median) | **51.565 ms** (rounds: 51.560, 51.565, 51.573 ms, 20 inferences per round) |
| Equivalent rate | **19.39 FPS** |
| Probe latency | 51.469 ms |
| NPU memory | 166.5 MiB (weights 4.8 MiB, internal 158.2 MiB, I/O 3.5 MiB) |
| Stability | 97 inferences in 5.03 s, 0 failures |
| `yolov13s` (each package once) | **63.029 ms / 15.87 FPS** |
| Model UID | `0x411e1b21` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 256 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 256 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 512 × 20 × 20 × 1 | INT16 | DWH |

## Package

Directory `model/c1200/yolov13s_part1-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 5,053,696 | `4f73a56f9401c87b9f31cfb378042f8429398eb276f82910c2acaa896ebf012f` |
| `yolov13s_part1.ModelGraph.bin` | 1,140 | `1c778c7481db9c71e2f160958999cb1361183620e097d2c7ed4d327a2fe5cf17` |
| `yolov13s_part1.ModelGraph.bin.txt` | 20,282 | `2ab571dd1d04bc2586547c6ac5f4f91503c808195fec13b0d12b8ddaabf08a1a` |
| `yolov13s_part1.meta` | 2,678 | `88dec26dc45c2a14cd8569515f865be8eab7923bc43f856462686ebc0ba3a25e` |
| `yolov13s_part1.sdag.bin` | 176,640 | `61c842a07b5b5835657ecee84143a444d6b5ba5670274affa65282082a471abd` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13s_part1-c1200
```

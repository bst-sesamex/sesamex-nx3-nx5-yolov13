# yolov13 · `yolov13l_part1-c1200`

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
| Latency (median) | **126.113 ms** (rounds: 126.113, 126.183, 126.071 ms, 8 inferences per round) |
| Equivalent rate | **7.93 FPS** |
| Probe latency | 126.300 ms |
| NPU memory | 427.9 MiB (weights 7.6 MiB, internal 415.2 MiB, I/O 5.1 MiB) |
| Stability | 40 inferences in 5.06 s, 0 failures |
| `yolov13l` (each package once) | **186.542 ms / 5.36 FPS** |
| Model UID | `0x57f91975` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 640 × 640 × 3 × 1 | UINT8 | WHD |
| out 0 | 512 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 512 × 40 × 40 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/yolov13l_part1-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 7,998,464 | `9614915c79640081fff1254c4484a3a05f6c4726f836b321b2a90eaeb89b3c48` |
| `yolov13l_part1.ModelGraph.bin` | 1,560 | `d29c229f2996420487b5479df0daec46f0b5ccfb585e264dc310a3d80ae8f338` |
| `yolov13l_part1.ModelGraph.bin.txt` | 27,851 | `081de46abbf3ffadfec91c20311f4d849c64ed5a2448ebd75a679ea796e47de5` |
| `yolov13l_part1.meta` | 2,114 | `86b2b1847a9dd69a70e525925d62aadaac8543c4755027b9189be888403dbcab` |
| `yolov13l_part1.sdag.bin` | 361,216 | `0b48dac5a87e24392e05fe0bc999f159467ef6daf01ed40ae9e491f626507a2f` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13l_part1-c1200
```

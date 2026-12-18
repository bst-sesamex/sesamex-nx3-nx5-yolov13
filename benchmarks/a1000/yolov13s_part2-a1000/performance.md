# yolov13 · `yolov13s_part2-a1000`

NX-3 (A1000) · BSTNNX `8.3.1-de1720ad` · model `yolov13s`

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
| Latency (median) | **28.444 ms** (rounds: 28.355, 28.454, 28.444 ms, 20 inferences per round) |
| Equivalent rate | **35.16 FPS** |
| Probe latency | 28.422 ms |
| NPU memory | 64.4 MiB (weights 7.0 MiB, internal 54.1 MiB, I/O 3.3 MiB) |
| Stability | 172 inferences in 5.00 s, 0 failures |
| `yolov13s` (each package once) | **119.523 ms / 8.37 FPS** |
| Model UID | `0x5a92156f` |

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

Directory `model/a1000/yolov13s_part2-a1000/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 7,333,760 | `b48abd29e403a68f0ac50f43d9fa02264e7624cef0838b6f501be7d7df4cbb02` |
| `yolov13s_part2.ModelGraph.bin` | 1,568 | `5d6d15599d461adb1e33a419756a7c866db826f84e50682e328728ec5bcd2153` |
| `yolov13s_part2.ModelGraph.bin.txt` | 27,878 | `27278c24441a903713c0eb68c8bd775fb7305cc4843e572cdab70eb5134f83a0` |
| `yolov13s_part2.meta` | 9,821 | `8c1fafb41aa412bb1a2952959e60bf9b6a8601c853ee90eac8cbf9319879c221` |
| `yolov13s_part2.sdag.bin` | 145,664 | `2c44a76d4b62b7d7de5b279baf01a7517bc63d8e4b20becb69a295f7646b7127` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/a1000/yolov13s_part2-a1000
```

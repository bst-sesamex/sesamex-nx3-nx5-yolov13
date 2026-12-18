# yolov13 · `yolov13l_part3-c1200`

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
| Latency (median) | **15.409 ms** (rounds: 15.392, 15.409, 15.462 ms, 20 inferences per round) |
| Equivalent rate | **64.90 FPS** |
| Probe latency | 15.454 ms |
| NPU memory | 117.8 MiB (weights 14.5 MiB, internal 96.8 MiB, I/O 6.4 MiB) |
| Stability | 307 inferences in 5.01 s, 0 failures |
| `yolov13l` (each package once) | **186.542 ms / 5.36 FPS** |
| Model UID | `0x0e819b15` |

Equivalent FPS uses the unrounded package latency. A split-model estimate sums the displayed per-package latencies once each, excluding inter-stage work and repeated calls. Stability counts use a separate wall-clock interval. This timing test does not validate output accuracy.

## Inputs and outputs

| Tensor | Shape in metadata order | Type | Layout |
|---|---|---|---|
| in 0 | 512 × 80 × 80 × 1 | INT8 | DWH |
| in 1 | 512 × 40 × 40 × 1 | INT8 | DWH |
| in 2 | 512 × 20 × 20 × 1 | INT8 | DWH |
| in 3 | 512 × 40 × 40 × 1 | INT8 | DWH |
| out 0 | 144 × 80 × 80 × 1 | INT8 | DWH |
| out 1 | 144 × 40 × 40 × 1 | INT8 | DWH |
| out 2 | 144 × 20 × 20 × 1 | INT8 | DWH |

## Package

Directory `model/c1200/yolov13l_part3-c1200/`

| File | Size (bytes) | SHA256 |
|---|---:|---|
| `weights.bin` | 15,252,224 | `4d99116a2df698fc409cfe63afd70920137e1f4ecea3e19aef7d8fcbe4419607` |
| `yolov13l_part3.ModelGraph.bin` | 1,400 | `d85ad23711c5710e81ff8bbfbf586e901387daf9aab9dae92d16b637190b345a` |
| `yolov13l_part3.ModelGraph.bin.txt` | 24,926 | `c1db36b9d17a11a56b6cdbbbeb9c6edf80676cee2770663f75cdd9bcd1c6b93f` |
| `yolov13l_part3.meta` | 10,306 | `79083c541c278e0d31077bc1ccc87b81a054f063141d9111d8e50451df8218ed` |
| `yolov13l_part3.sdag.bin` | 118,016 | `da5998d74646731a8c588a3ae581d161b946f57f8f548f4a3f690d61b07916ac` |

## Reproduce

Run in the repository root on the target board.

```bash
sh tools/bench/build.sh
sh tools/benchmark.sh model/c1200/yolov13l_part3-c1200
```

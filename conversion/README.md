English | [简体中文](./README_cn.md)

# YOLOv13 (Official) Model Conversion & Splitting (C1200 & A1000)

This directory documents opset-13 ONNX export, bit-exact multi-part splitting, and NX-5000-D016-M / NX-3000-D008-M quantization configs for all 4 YOLOv13 models (10 sub-models) under `bsnn_tools 8.3.1`.

## Key Conversion Notes

1. **Custom Modules & Opset-13 Export**: Official `iMoonLab/yolov13` modules (`DSConv`, `A2C2f`, `DSC3k2`, `HyperACE`, `FullPAD_Tunnel`, etc.) are exported with BST's 3-head fused `Detect` outputs (`[1, 144, 80/40/20, 80/40/20]`, `max_rank = 4`) using **`--opset 13`** for compatibility with `ReduceMean` and `ReduceMax` in `bsnn_tool_8.3.1` (Stage 250, `onnxsim 0.4.6`).
2. **DAG & Memory-Safe Splitting**:
   - `yolov13n` / `yolov13s` (322 monolithic DAGs): **2 parts** (`[0..8]` → `feat0,feat1,feat2` → `[9..32]`, `138 + 183` DAGs).
   - `yolov13l` / `yolov13x` (541+ DAGs): **3 parts** (`[0..6]` → `feat0,feat1` → `[7..9]` → `mid0,mid1` → `[10..32]` consuming `feat0,feat1,mid0,mid1`, `189 + 184 + 169` DAGs).
   - All splits are verified bit-exact (`max_diff = 0.00e+00`) in `onnxruntime`.
3. **NX-3000-D008-M Graph & Memory Adaptations**:
   - **`part2` `ReduceMax`/`ReduceMean` → Stride-2 Pool + `DWConv5x5`**: Replaces `[1, 1600, C]` EDP reductions (`MAX_STRIPE_SIZE < 40` on NX-3000-D008-M) directly on `[1, C, 40, 40]` with `MP(2,s2)×3 → MP(3,s2) → MP(2,s2)` and `AP(2,s2)×3 → DWConv(5x5, W=1/25)` (`max_abs_diff = 0.000e+00`).
   - **`part2` `edge_generator/Softmax` 4-Column Split (`s/l/x`)**: Splits `[1, 1600, 8/12]` (`axis=1`) into `2×4` / `3×4` chunks of `[1, 1600, 4]` via `Split(axis=2) → Softmax(axis=1) → Concat(axis=2)` to fit NX-3000-D008-M DSP SRAM (`max_abs_diff = 0.000e+00`).
   - **`yolov13x_part1` CMA Auto-Management**: Sets `memory_auto_management: true` in Stage 500 (`configs/a1000/yolov13x_part1_a1000.yaml`), cutting peak allocation from `0.51 GB` to `0.05 GB`.
4. **Intermediate `.npy` Calibration**: `part2`/`part3` calibrate on 50 float32 `.npy` intermediate tensors dumped from preceding parts.

## Sub-Model Boundaries & YAMLs (10 C1200 + 10 A1000 Configs)

| Sub-Model | DAGs | Boundary Tensors (In → Out) | NX-5000-D016-M YAML | NX-3000-D008-M YAML |
|---|:---:|---|---|---|
| `yolov13n_part1` | 138 | `images → feat0,feat1,feat2` | [`configs/c1200/yolov13n_part1_c1200.yaml`](./configs/c1200/yolov13n_part1_c1200.yaml) | [`configs/a1000/yolov13n_part1_a1000.yaml`](./configs/a1000/yolov13n_part1_a1000.yaml) |
| `yolov13n_part2` | 183 | `feat0,feat1,feat2 → 3 det heads` | [`configs/c1200/yolov13n_part2_c1200.yaml`](./configs/c1200/yolov13n_part2_c1200.yaml) | [`configs/a1000/yolov13n_part2_a1000.yaml`](./configs/a1000/yolov13n_part2_a1000.yaml) |
| `yolov13s_part1` | 138 | `images → feat0,feat1,feat2` | [`configs/c1200/yolov13s_part1_c1200.yaml`](./configs/c1200/yolov13s_part1_c1200.yaml) | [`configs/a1000/yolov13s_part1_a1000.yaml`](./configs/a1000/yolov13s_part1_a1000.yaml) |
| `yolov13s_part2` | 183 | `feat0,feat1,feat2 → 3 det heads` | [`configs/c1200/yolov13s_part2_c1200.yaml`](./configs/c1200/yolov13s_part2_c1200.yaml) | [`configs/a1000/yolov13s_part2_a1000.yaml`](./configs/a1000/yolov13s_part2_a1000.yaml) |
| `yolov13l_part1` | 189 | `images → feat0,feat1` | [`configs/c1200/yolov13l_part1_c1200.yaml`](./configs/c1200/yolov13l_part1_c1200.yaml) | [`configs/a1000/yolov13l_part1_a1000.yaml`](./configs/a1000/yolov13l_part1_a1000.yaml) |
| `yolov13l_part2` | 184 | `feat0,feat1 → mid0,mid1` | [`configs/c1200/yolov13l_part2_c1200.yaml`](./configs/c1200/yolov13l_part2_c1200.yaml) | [`configs/a1000/yolov13l_part2_a1000.yaml`](./configs/a1000/yolov13l_part2_a1000.yaml) |
| `yolov13l_part3` | 169 | `feat0,feat1,mid0,mid1 → 3 det heads` | [`configs/c1200/yolov13l_part3_c1200.yaml`](./configs/c1200/yolov13l_part3_c1200.yaml) | [`configs/a1000/yolov13l_part3_a1000.yaml`](./configs/a1000/yolov13l_part3_a1000.yaml) |
| `yolov13x_part1` | 189 | `images → feat0,feat1` | [`configs/c1200/yolov13x_part1_c1200.yaml`](./configs/c1200/yolov13x_part1_c1200.yaml) | [`configs/a1000/yolov13x_part1_a1000.yaml`](./configs/a1000/yolov13x_part1_a1000.yaml) |
| `yolov13x_part2` | 184 | `feat0,feat1 → mid0,mid1` | [`configs/c1200/yolov13x_part2_c1200.yaml`](./configs/c1200/yolov13x_part2_c1200.yaml) | [`configs/a1000/yolov13x_part2_a1000.yaml`](./configs/a1000/yolov13x_part2_a1000.yaml) |
| `yolov13x_part3` | 169 | `feat0,feat1,mid0,mid1 → 3 det heads` | [`configs/c1200/yolov13x_part3_c1200.yaml`](./configs/c1200/yolov13x_part3_c1200.yaml) | [`configs/a1000/yolov13x_part3_a1000.yaml`](./configs/a1000/yolov13x_part3_a1000.yaml) |

Representative ONNX files (`yolov13n` full + `part1/2` + `part2_a1000`) are archived under `assets/`.

## Example Compilation Commands

```bash
cd conversion

# NX-5000-D016-M
bstnnx_run --config configs/c1200/yolov13n_part1_c1200.yaml
bstnnx_run --config configs/c1200/yolov13n_part2_c1200.yaml

# NX-3000-D008-M
bstnnx_run --config configs/a1000/yolov13n_part1_a1000.yaml
bstnnx_run --config configs/a1000/yolov13n_part2_a1000.yaml
```


### Before compiling

Paths below follow `model_path` relative to `conversion/`. Export any missing graphs as described here and verify the input and output layout. The precompiled packages do not require export. Prepare calibration data separately.

| Configuration | Float graph | ONNX source |
|---|---|---|
| [configs/a1000/yolov13l_part1_a1000.yaml](./configs/a1000/yolov13l_part1_a1000.yaml) | `./assets/yolov13l_part1/yolov13l_part1.onnx` | Export first |
| [configs/a1000/yolov13l_part2_a1000.yaml](./configs/a1000/yolov13l_part2_a1000.yaml) | `./assets/yolov13l_part2/yolov13l_part2_a1000.onnx` | Export first |
| [configs/a1000/yolov13l_part3_a1000.yaml](./configs/a1000/yolov13l_part3_a1000.yaml) | `./assets/yolov13l_part3/yolov13l_part3.onnx` | Export first |
| [configs/a1000/yolov13n_part1_a1000.yaml](./configs/a1000/yolov13n_part1_a1000.yaml) | `./assets/yolov13n_part1/yolov13n_part1.onnx` | Included |
| [configs/a1000/yolov13n_part2_a1000.yaml](./configs/a1000/yolov13n_part2_a1000.yaml) | `./assets/yolov13n_part2/yolov13n_part2_a1000.onnx` | Included |
| [configs/a1000/yolov13s_part1_a1000.yaml](./configs/a1000/yolov13s_part1_a1000.yaml) | `./assets/yolov13s_part1/yolov13s_part1.onnx` | Export first |
| [configs/a1000/yolov13s_part2_a1000.yaml](./configs/a1000/yolov13s_part2_a1000.yaml) | `./assets/yolov13s_part2/yolov13s_part2_a1000.onnx` | Export first |
| [configs/a1000/yolov13x_part1_a1000.yaml](./configs/a1000/yolov13x_part1_a1000.yaml) | `./assets/yolov13x_part1/yolov13x_part1.onnx` | Export first |
| [configs/a1000/yolov13x_part2_a1000.yaml](./configs/a1000/yolov13x_part2_a1000.yaml) | `./assets/yolov13x_part2/yolov13x_part2_a1000.onnx` | Export first |
| [configs/a1000/yolov13x_part3_a1000.yaml](./configs/a1000/yolov13x_part3_a1000.yaml) | `./assets/yolov13x_part3/yolov13x_part3.onnx` | Export first |
| [configs/c1200/yolov13l_part1_c1200.yaml](./configs/c1200/yolov13l_part1_c1200.yaml) | `./assets/yolov13l_part1/yolov13l_part1.onnx` | Export first |
| [configs/c1200/yolov13l_part2_c1200.yaml](./configs/c1200/yolov13l_part2_c1200.yaml) | `./assets/yolov13l_part2/yolov13l_part2.onnx` | Export first |
| [configs/c1200/yolov13l_part3_c1200.yaml](./configs/c1200/yolov13l_part3_c1200.yaml) | `./assets/yolov13l_part3/yolov13l_part3.onnx` | Export first |
| [configs/c1200/yolov13n_part1_c1200.yaml](./configs/c1200/yolov13n_part1_c1200.yaml) | `./assets/yolov13n_part1/yolov13n_part1.onnx` | Included |
| [configs/c1200/yolov13n_part2_c1200.yaml](./configs/c1200/yolov13n_part2_c1200.yaml) | `./assets/yolov13n_part2/yolov13n_part2.onnx` | Included |
| [configs/c1200/yolov13s_part1_c1200.yaml](./configs/c1200/yolov13s_part1_c1200.yaml) | `./assets/yolov13s_part1/yolov13s_part1.onnx` | Export first |
| [configs/c1200/yolov13s_part2_c1200.yaml](./configs/c1200/yolov13s_part2_c1200.yaml) | `./assets/yolov13s_part2/yolov13s_part2.onnx` | Export first |
| [configs/c1200/yolov13x_part1_c1200.yaml](./configs/c1200/yolov13x_part1_c1200.yaml) | `./assets/yolov13x_part1/yolov13x_part1.onnx` | Export first |
| [configs/c1200/yolov13x_part2_c1200.yaml](./configs/c1200/yolov13x_part2_c1200.yaml) | `./assets/yolov13x_part2/yolov13x_part2.onnx` | Export first |
| [configs/c1200/yolov13x_part3_c1200.yaml](./configs/c1200/yolov13x_part3_c1200.yaml) | `./assets/yolov13x_part3/yolov13x_part3.onnx` | Export first |

[English](./README.md) | 简体中文

# YOLOv13 (Official) 模型转换与多段拆分（C1200 & A1000）

本目录记录 YOLOv13 全系列 4 个模型（10 个子模型）在 NX-5000-D016-M 与 NX-3000-D008-M（`bsnn_tools 8.3.1`）上的 ONNX 导出、无损拆分与量化编译配置。

## 关键转换要点

1. **自定义算子与 Opset-13 导出**：集成官方 `iMoonLab/yolov13` 模块（`DSConv`、`A2C2f`、`DSC3k2`、`HyperACE`、`FullPAD_Tunnel` 等）并复用 BST 3 头融合 `Detect` 输出（`[1, 144, 80/40/20, 80/40/20]`，`max_rank = 4`）。使用 **`--opset 13`** 导出，以适配 `bsnn_tool_8.3.1`（Stage 250，`onnxsim 0.4.6`）对 `ReduceMean` 和 `ReduceMax` 的处理。
2. **DAG 与内存安全拆分**：
   - `yolov13n` / `yolov13s`（整图 322 DAG）：拆分为 **2 段**（`[0..8]` → `feat0,feat1,feat2` → `[9..32]`，`138 + 183` DAG）。
   - `yolov13l` / `yolov13x`（整图 541+ DAG）：拆分为 **3 段**（`[0..6]` → `feat0,feat1` → `[7..9]` → `mid0,mid1` → `[10..32]` 接收 `feat0,feat1,mid0,mid1`，`189 + 184 + 169` DAG）。
   - 全部分段拼接在 `onnxruntime` 下验证与整图 **位一致（`max_diff = 0.00e+00`）**。
3. **NX-3000-D008-M 图优化与内存适配**：
   - **`part2` `ReduceMax`/`ReduceMean` 改写为 Stride-2 Pool + `DWConv5x5`**：直接在 `[1, C, 40, 40]` 上以 `MP(2,s2)×3 → MP(3,s2) → MP(2,s2)` 与 `AP(2,s2)×3 → DWConv(5x5, W=1/25)` 替代 `[1, 1600, C]` EDP 规约（适配 NX-3000-D008-M 的 `MAX_STRIPE_SIZE < 40` 条件，`max_abs_diff = 0.000e+00`）。
   - **`part2` `edge_generator/Softmax` 4 列分片（`s/l/x`）**：将 `[1, 1600, 8/12]`（`axis=1`）经 `Split(axis=2) → Softmax(axis=1) → Concat(axis=2)` 拆分为 `2×4` / `3×4` 块 `[1, 1600, 4]` 以适配 NX-3000-D008-M DSP SRAM 上限（`max_abs_diff = 0.000e+00`）。
   - **`yolov13x_part1` CMA 自动内存管理**：在 Stage 500 开启 `memory_auto_management: true`（`configs/a1000/yolov13x_part1_a1000.yaml`），总显存由 `0.51 GB` 降至 `0.05 GB`。
4. **中间层 `.npy` 校准**：`part2`/`part3` 使用前序子模型在 50 张校准图上导出的 float32 `.npy` 中间张量完成量化校准。

## 子模型边界与 YAML 列表（10 份 C1200 + 10 份 A1000）

| 子模型 | DAG 数 | 边界张量（输入 → 输出） | NX-5000-D016-M YAML | NX-3000-D008-M YAML |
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

`assets/` 中归档了代表性 ONNX：`yolov13n`（整图、`part1`/`part2` 及 `part2_a1000`）。

## 编译命令示例

```bash
cd conversion

# NX-5000-D016-M
bstnnx_run --config configs/c1200/yolov13n_part1_c1200.yaml
bstnnx_run --config configs/c1200/yolov13n_part2_c1200.yaml

# NX-3000-D008-M
bstnnx_run --config configs/a1000/yolov13n_part1_a1000.yaml
bstnnx_run --config configs/a1000/yolov13n_part2_a1000.yaml
```


### 编译前检查

下表按 `conversion/` 下的 `model_path` 列出浮点图。未随附的图需按本页导出步骤准备并核对输入输出，使用预编译模型包无需导出。校准数据另行准备。

| 配置 | 浮点图 | ONNX 来源 |
|---|---|---|
| [configs/a1000/yolov13l_part1_a1000.yaml](./configs/a1000/yolov13l_part1_a1000.yaml) | `./assets/yolov13l_part1/yolov13l_part1.onnx` | 需先导出 |
| [configs/a1000/yolov13l_part2_a1000.yaml](./configs/a1000/yolov13l_part2_a1000.yaml) | `./assets/yolov13l_part2/yolov13l_part2_a1000.onnx` | 需先导出 |
| [configs/a1000/yolov13l_part3_a1000.yaml](./configs/a1000/yolov13l_part3_a1000.yaml) | `./assets/yolov13l_part3/yolov13l_part3.onnx` | 需先导出 |
| [configs/a1000/yolov13n_part1_a1000.yaml](./configs/a1000/yolov13n_part1_a1000.yaml) | `./assets/yolov13n_part1/yolov13n_part1.onnx` | 随附 |
| [configs/a1000/yolov13n_part2_a1000.yaml](./configs/a1000/yolov13n_part2_a1000.yaml) | `./assets/yolov13n_part2/yolov13n_part2_a1000.onnx` | 随附 |
| [configs/a1000/yolov13s_part1_a1000.yaml](./configs/a1000/yolov13s_part1_a1000.yaml) | `./assets/yolov13s_part1/yolov13s_part1.onnx` | 需先导出 |
| [configs/a1000/yolov13s_part2_a1000.yaml](./configs/a1000/yolov13s_part2_a1000.yaml) | `./assets/yolov13s_part2/yolov13s_part2_a1000.onnx` | 需先导出 |
| [configs/a1000/yolov13x_part1_a1000.yaml](./configs/a1000/yolov13x_part1_a1000.yaml) | `./assets/yolov13x_part1/yolov13x_part1.onnx` | 需先导出 |
| [configs/a1000/yolov13x_part2_a1000.yaml](./configs/a1000/yolov13x_part2_a1000.yaml) | `./assets/yolov13x_part2/yolov13x_part2_a1000.onnx` | 需先导出 |
| [configs/a1000/yolov13x_part3_a1000.yaml](./configs/a1000/yolov13x_part3_a1000.yaml) | `./assets/yolov13x_part3/yolov13x_part3.onnx` | 需先导出 |
| [configs/c1200/yolov13l_part1_c1200.yaml](./configs/c1200/yolov13l_part1_c1200.yaml) | `./assets/yolov13l_part1/yolov13l_part1.onnx` | 需先导出 |
| [configs/c1200/yolov13l_part2_c1200.yaml](./configs/c1200/yolov13l_part2_c1200.yaml) | `./assets/yolov13l_part2/yolov13l_part2.onnx` | 需先导出 |
| [configs/c1200/yolov13l_part3_c1200.yaml](./configs/c1200/yolov13l_part3_c1200.yaml) | `./assets/yolov13l_part3/yolov13l_part3.onnx` | 需先导出 |
| [configs/c1200/yolov13n_part1_c1200.yaml](./configs/c1200/yolov13n_part1_c1200.yaml) | `./assets/yolov13n_part1/yolov13n_part1.onnx` | 随附 |
| [configs/c1200/yolov13n_part2_c1200.yaml](./configs/c1200/yolov13n_part2_c1200.yaml) | `./assets/yolov13n_part2/yolov13n_part2.onnx` | 随附 |
| [configs/c1200/yolov13s_part1_c1200.yaml](./configs/c1200/yolov13s_part1_c1200.yaml) | `./assets/yolov13s_part1/yolov13s_part1.onnx` | 需先导出 |
| [configs/c1200/yolov13s_part2_c1200.yaml](./configs/c1200/yolov13s_part2_c1200.yaml) | `./assets/yolov13s_part2/yolov13s_part2.onnx` | 需先导出 |
| [configs/c1200/yolov13x_part1_c1200.yaml](./configs/c1200/yolov13x_part1_c1200.yaml) | `./assets/yolov13x_part1/yolov13x_part1.onnx` | 需先导出 |
| [configs/c1200/yolov13x_part2_c1200.yaml](./configs/c1200/yolov13x_part2_c1200.yaml) | `./assets/yolov13x_part2/yolov13x_part2.onnx` | 需先导出 |
| [configs/c1200/yolov13x_part3_c1200.yaml](./configs/c1200/yolov13x_part3_c1200.yaml) | `./assets/yolov13x_part3/yolov13x_part3.onnx` | 需先导出 |

[English](./README.md) | 简体中文

# YOLOv13 (Official) C++ 交叉编译与多段拼接部署（C1200 & A1000）

主机编译请使用目标平台配套的 SDK 容器。以下各平台示例独立执行。在新终端中从仓库根目录开始，按目标平台加载一个 SDK 环境。

## SDK 交叉编译

```bash
(cd runtime/cpp && source /opt/bstos/c1200-jammy-arm64-sdk/environment-setup-sdk && bash build.sh c1200)
(cd runtime/cpp && source /opt/bstos/a1000b-jammy-arm64-sdk/environment-setup-sdk && bash build.sh a1000)
```

编译产物输出至 `../prebuild/yolov13_official-c1200` 与 `../prebuild/yolov13_official-a1000`。

## 板端运行

在 NX-5000-D016-M 或 NX-3000-D008-M 板端进入 `runtime/cpp` 目录：

```bash
# 运行默认 2-part 目标检测（yolov13n，自动识别平台）
./run_demo.sh

# 或显式指定平台
./run_demo.sh c1200
./run_demo.sh a1000
```

通过 `-m` 传入逗号分隔的 2 段（`n/s`）或 3 段（`l/x`）子模型目录：

```bash
# 2-part 检测示例（yolov13s，NX-5000-D016-M）
../prebuild/yolov13_official-c1200 \
  -i ../../test_data/bus.jpg \
  -m ../../model/c1200/yolov13s_part1-c1200,../../model/c1200/yolov13s_part2-c1200 \
  -t det -w 3 -n 10 \
  -o ./output/bus_yolov13s_c1200.jpg

# 3-part 检测示例（yolov13l，NX-3000-D008-M，自动处理 feat0/feat1 跳连路由）
../prebuild/yolov13_official-a1000 \
  -i ../../test_data/bus.jpg \
  -m ../../model/a1000/yolov13l_part1-a1000,../../model/a1000/yolov13l_part2-a1000,../../model/a1000/yolov13l_part3-a1000 \
  -t det -w 3 -n 10 \
  -o ./output/bus_yolov13l_a1000.jpg
```

## 命令行参数

| 参数 | 说明 |
|---|---|
| `-i <image>` | 输入图像路径 |
| `-m <p1,p2[,p3]>` | 逗号分隔的子模型目录列表（自动按张量名路由并重量化） |
| `-t det` | 任务类型（默认 `det`） |
| `-o <output>` | 结果图保存路径 |
| `-w <warmup>` / `-n <runs>` | 预热与计时迭代次数 |
| `-q` | 静默模式（仅输出耗时统计） |

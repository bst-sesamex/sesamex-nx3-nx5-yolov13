English | [简体中文](./README_cn.md)

# YOLOv13 (Official) C++ Cross-Compilation & Multi-Part Deployment (C1200 & A1000)

Use the SDK container supplied for the target platform. Run platform examples separately, starting in a fresh shell at the repository root and loading only the target SDK environment.

## SDK Cross-Compilation

```bash
(cd runtime/cpp && source /opt/bstos/c1200-jammy-arm64-sdk/environment-setup-sdk && bash build.sh c1200)
(cd runtime/cpp && source /opt/bstos/a1000b-jammy-arm64-sdk/environment-setup-sdk && bash build.sh a1000)
```

Output binaries: `../prebuild/yolov13_official-c1200` and `../prebuild/yolov13_official-a1000`.

## On-Board Execution

Enter `runtime/cpp` on NX-5000-D016-M or NX-3000-D008-M:

```bash
# Run default 2-part detection (yolov13n, auto-detects platform)
./run_demo.sh

# Or specify platform explicitly
./run_demo.sh c1200
./run_demo.sh a1000
```

Pass comma-separated 2-part (`n/s`) or 3-part (`l/x`) sub-model directories via `-m`:

```bash
# 2-part detection (yolov13s, NX-5000-D016-M)
../prebuild/yolov13_official-c1200 \
  -i ../../test_data/bus.jpg \
  -m ../../model/c1200/yolov13s_part1-c1200,../../model/c1200/yolov13s_part2-c1200 \
  -t det -w 3 -n 10 \
  -o ./output/bus_yolov13s_c1200.jpg

# 3-part detection (yolov13l, NX-3000-D008-M, with automatic feat0/feat1 skip routing)
../prebuild/yolov13_official-a1000 \
  -i ../../test_data/bus.jpg \
  -m ../../model/a1000/yolov13l_part1-a1000,../../model/a1000/yolov13l_part2-a1000,../../model/a1000/yolov13l_part3-a1000 \
  -t det -w 3 -n 10 \
  -o ./output/bus_yolov13l_a1000.jpg
```

## CLI Options

| Flag | Description |
|---|---|
| `-i <image>` | Input image path |
| `-m <p1,p2[,p3]>` | Comma-separated sub-model package directories |
| `-t det` | Task mode (default: `det`) |
| `-o <output>` | Output image path |
| `-w <warmup>` / `-n <runs>` | Warmup and timed iteration counts |
| `-q` | Quiet benchmark mode |

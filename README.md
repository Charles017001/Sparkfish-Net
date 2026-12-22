

<h1 align="center">Sparkfish-Net</h1>

<p align="center">
NNUE evaluation network archive for the <strong>SparkFish</strong> UCI chess engine.
</p>

## Overview

This repository hosts the compiled NNUE network releases for **SparkFish**.
> **Note:** Starting with **SparkFish 4.0**, the default NNUE network is embedded directly inside the engine executable. You only need to download files from this repository if you are running **SparkFish 3.x**, building from source, or testing/swapping specific network checkpoints.

## Release & Compatibility Matrix

All network binaries are distributed under [Releases](https://github.com/Charles017001/Sparkfish-Net/releases). Networks are **not** cross-compatible across different architectures—match the file to your engine version:

| Release | Name | Date (UTC) | Asset Filename | Size (Bytes) | Architecture | Target Engine |
| :--- | :--- | :--- | :--- | ---: | :--- | :--- |
| `v9` | LiteFish-net-V7 | 2026-12-21 | `LiteFish-net-v6-threats.bin` | 72,910,912 | `(768 x 16hm PSQ + 23,296 Slider Threats = 35,584) -> 1024 (SCReLU) x 2 -> 1 x 8 | SparkFish 4.1 |
| `v8` | LiteFish-net-V2 | 2026-12-14 | `LiteFishnet-121426.bin` | 25,200,704 | `(768x16hm) -> 1024x2 (SCReLU) -> 1x8` (Bullet 1.0) | SparkFish 4.1 Beta |
| `v7` | 20261206 | 2026-12-06 | `SparkfishV4.nnue` | 69,278,980 | `K32H3` (`L1=1024, L2=16, L3=32, L4=1`) | SparkFish 4.0 / 4.1-dev (K32H3) |
| `v6` | 20261123 | 2026-11-23 | `SparkfishV4.nnue` | 69,278,980 | `K32H3` (`L1=1024`) | SparkFish 4.1-dev (K32H3) |
| `v5` | 20261117 | 2026-11-16 | `SparkfishV4.nnue` | 69,278,980 | `K32H3` | SparkFish 4.0 |
| `v4` | 20261113 | 2026-11-13 | `custom_1024x2.nnue` | 46,210,308 | `1024^ HalfKAv2` | SparkFish 3.2 / 3.2.1 |
| `v3` | 20261112 | 2026-11-11 | `custom_1024x2.nnue` | 46,210,308 | `1024^ HalfKAv2` | SparkFish 3.2 / 3.2.1 |
| `v2` | 20261110 | 2026-11-10 | `custom_512x2.nnue` | 23,107,844 | `Lite HalfKAv2` | SparkFish 3.0 / 3.1 |
| `v1` | 20261106 | 2026-11-10 | `custom_512x2.nnue` | 23,107,844 | `Lite HalfKAv2` | SparkFish 3.0 / 3.1 |


1. Download the matching network file for your SparkFish version from [Releases](https://github.com/Charles017001/Sparkfish-Net/releases).
2. Place the network file in your SparkFish directory (or specify its full path via the UCI `EvalFile` option if loading externally):
   ```text
   setoption name EvalFile value /path/to/LiteFishnet-121426.bin

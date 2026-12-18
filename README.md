# Zynq-7020 双目立体视觉测距与云台跟踪系统

基于 Zynq-7020 的双目立体视觉工程：双路 OV5640 采集 → 灰度化 → **Census 立体匹配（代价计算 + 代价聚合 + WTA + 左右一致性检查）** → 8 位视差图 → 伪彩显示与深度 / 高度数据输出；PL 侧另扩展二值化 + 边界提取的坐标解算通路，驱动**双轴舵机云台跟踪**并通过 UART 上报坐标。

## 系统构成

| 环节 | 实现 |
|---|---|
| 图像采集 | 双路 OV5640（DVP 接口，EMIO SCCB 配置），IP：`ov5640_capture_data` |
| 立体匹配 | `stereo_v3`：Census 变换 → Census 代价 → 代价聚合 → WTA → LRC；`MAX_DISP=64`，左右路各 22 周期延迟对齐 |
| 输出 | 8 位深度图 + 24 位 RGB 伪彩深度图（`disp2rgb`）；视差 → 距离 / 高度映射查找表（`map1_data.h`、`map2_data.h`） |
| 云台跟踪 | `servo_drive_ip`（33.333 MHz）：二值化 → 边界提取 → 坐标解算 → 双轴舵机 PWM + UART 坐标上报 |
| 显示链路 | AXI VDMA ×4 + VTC ×2 + `v_axi4s_vid_out`，800×480 LCD 输出 |
| PS 程序 | Cortex-A9 裸机：OV5640 初始化、VDMA 帧缓存管理、LCD ID 读取（AXI GPIO）、时钟配置 |

## 目录结构

```text
vivado/                            Vivado 工程（system.bd、pin.xdc）与自研 IP 源码
  ip/stereo_v3/src/                census_create / census_cost / aggr / wta / lrc / rgb2gray / sync / top
  ip/disp2rgb/                     8 位视差 → 24 位 RGB 伪彩
  ip/servo_drive_ip/               binarization / Boundary_extraction / cor / drive / uart / uart_set_xy / top
  ip/ov5640_cap_data/              OV5640 DVP 数据采集
  ip/rgb2lcd、ip/rgb2ycbcr/        颜色空间转换
vitis/                             Vitis 平台与 PS 应用（main.c、display_ctrl、vdma_api、ov5640_init、emio_sccb_cfg、clk_wiz、xy_gpio）
hls/                               HLS 预留目录
other/                             实测输出（distance.BMP / height.BMP / distance.TXT / hight.TXT）
```

## 技术栈

Zynq-7020（PS7 + PL）、Verilog HDL、Vivado Block Design、Vitis 裸机 C、AXI VDMA / VTC / AXI4-Stream、OV5640 DVP + SCCB、Census 立体匹配、二值化与边界提取、舵机 PWM、UART

## 说明
算法本身效果并不完美，主要问题在于双路摄像头数据同步采集触发以及匹配的问题。
仓库完整保留了 Vivado / Vitis 的工程目录与构建产物（`.runs`、`.cache`、`.gen`、`.Xil`、`.ip_user_files` 等）以及历史编译日志，因此体积较大。**只需要源码时**，直接取以下两处即可：

- `vivado/eternal_water_v10.srcs/`（Block Design、约束与 IP）
- `vitis/eternal_water_v10/src/`（PS 端应用代码）

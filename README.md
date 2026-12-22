# NRadio C8-660 (nradio_c8-660) OpenWrt 25.12 在线编译

本项目只维护 **NRadio C8-660 单系统（MT7981B / SPI-NAND 512MB）** 的 OpenWrt 25.12 在线编译。

## 设备信息

| 项目 | 值 |
|---|---|
| 型号 | NRadio C8-660（单系统，SPI-NAND，512MB 内存） |
| SoC | MediaTek MT7981 (Filogic 820)，ARM64 Cortex-A53 |
| 存储 | SPI-NAND (nmbm)：`BL2` / `u-boot-env` / `factory` / `bdinfo` / `FIP` / `ubi`(0x580000) |
| 5G 模块 | 移远 Quectel RM500U / RM520N 系列（USB） |
| 目标 | OpenWrt 官方 `mediatek/filogic`，默认 `v25.12.6` |

## 仓库文件

- `.github/workflows/openwrt-25.12-builder.yml` — 在线编译工作流（OpenWrt 官方源码 @ `v25.12.6`）
- `config/25.12.6-nradio_c8-660.config` — OpenWrt 25.12.6 `.config`（`DEVICE_nradio_c8-660=y`）
- `target/linux/mediatek/dts/mt7981b-nradio-c8-660.dts` — 板级 DTS（SPI-NAND 单系统）
- `target/linux/mediatek/image/nradio_c8-660.mk` — 设备定义（编译时追加到 `filogic.mk`）

## 使用方法

1. 打开 Actions → **OpenWrt 25.12 Builder (nradio_c8-660)** → Run workflow
   - `repo`: 默认 `https://github.com/openwrt/openwrt.git`
   - `ref`: 默认 `v25.12.6`
   - `release`: 是否发布 Release（默认 true）
2. 等待编译完成后，在 Artifacts 或 Release 下载：
   - `openwrt-mediatek-filogic-nradio_c8-660-squashfs-factory.bin` — 原厂 U-Boot/恢复模式刷写
   - `openwrt-mediatek-filogic-nradio_c8-660-squashfs-sysupgrade.bin` — OpenWrt 系统升级
   - `openwrt-mediatek-filogic-nradio_c8-660-initramfs-kernel.bin` — RAM 试机

## 注意事项

- 设备定义为 `KERNEL_IN_UBI=1`，升级只写 `ubi` 分区，不改动 BL2/FIP 引导层。
- DTS 不含 `/memory` 节点，512MB 内存由原厂 U-Boot 启动时注入；请保留原厂 U-Boot。
- DTS 的 `compatible` 为 `"nradio,c8-660","mediatek,mt7981"`，与原厂固件的 `nradio,wt9103` 不同；从原厂系统直刷请走 U-Boot/恢复模式刷 `factory.bin`（或先刷 `initramfs-kernel.bin`）。
- 新固件 Wi-Fi 走上游 mt76（`mediatek,mt7981-wmac` + `factory` 分区 eeprom nvmem），与原厂 `mtwifi-cfg` 驱动行为不同；`factory` 分区不可损。

## License

[MIT](LICENSE) © fhtx110

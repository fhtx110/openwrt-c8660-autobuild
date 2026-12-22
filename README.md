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


## 功能集（对齐在用固件）

当前 `config/25.12.6-nradio_c8-660.config` 已按现网在用固件（OpenWrt 25.12.6 r33311，231 个包）对齐，出包包含：

- LuCI Web 管理（`luci`、`luci-mod-*`、`luci-app-firewall`、`luci-app-package-manager`、`luci-theme-bootstrap`、`uhttpd` + `uhttpd-mod-ubus`）
- QModem 5G 模组栈（feeds: `qmodem` = https://github.com/FUjr/QModem.git）：`qmodem`、`qmodem-seal`、`qmodem-settings`、`qmodem-smsd`、`luci-app-qmodem-next`、`modem_scan`、`quectel-CM-5G-M`、`sms-forwarder-next`、`sms-tool_q`、`tom_modem`、`ubus-at-daemon`、`kmod-qmi_wwan_f/q/s`
- momo + sing-box 透明代理（feeds: `momo` = https://github.com/nikkinikki-org/OpenWrt-momo.git）：`momo`、`luci-app-momo`、`sing-box`、`kmod-tun`、`kmod-nft-tproxy` 等
- Airoha EN8811H 2.5G PHY 驱动与固件（`kmod-phy-airoha-en8811h`、`airoha-en8811h-firmware`）
- USB/模组驱动：`kmod-usb-net-cdc-mbim/cdc-ncm/huawei-cdc-ncm/rndis`、`kmod-usb-serial-qualcomm`、`kmod-usb-acm`、`kmod-usb-ehci`、`kmod-usb2`、`kmod-rtc-pcf8563`
- 工具：`coreutils`、`curl`、`jq`、`htop`、`nano`、`ip-full`、`iw`、`xxd`、`usbutils`、`ubi-utils`、`uboot-envtools` 等

工作流会在 `include/feeds.mk` 的 `FeedSourcesAppendAPK` 里用 `$(filter-out qmodem momo, $(FEEDS_AVAILABLE))` 剔除 qmodem/momo 的 distfeeds 条目（第三方 feed 无官方仓库 URL，保留会 404），并强制保留 qmodem/momo 插件本体（已锁 commit）。

工作流会在 `feeds.conf.default` 中写死全部 7 个 feed 的 `^<commit>` 锁定（官方 packages/luci/routing/telephony/video 对齐官方 25.12.6 在线包索引快照：packages `3f99037d1a0bccb30adcf0e134bacd91b73c8f0d`、luci `53873665469e2444ba9fd73d7c460238a60c3cc6`、routing `bfe1c696846e6c5bf69df97d155f639879cf9729`、telephony `c58ec5a6703966dcccb53d0919698c8aba3a9ef5`、video `094bf58da6682f895255a35a84349a79dab4bf95`；第三方 qmodem `cf4185da37e4b4c55d91508b359baaccb0ed8a86`、momo `201584dde933e9b1b094bca313719466cd1a3910`）后再 `feeds update/install`。旧的 `kmod-usb-net-qmi-wwan` / `uqmi` / `wwan` 已移除（由 qmodem feed 的 `kmod-qmi_wwan_f/q/s` + `quectel-CM-5G-M` 取代）。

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

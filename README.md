# GG-DTB

**国光（GG）A588 / RK3588 系列固件的设备树全集**：原版 `.dtb` 二进制 + 反编译 `.dts` 源码，按固件所属系统分类。

> 数据来源：5 个官方整机固件镜像，直接离线解析，未改动任何字节。

## 总览

| # | 目录 | 系统 | 发布 | 平台 | dtb | dts |
|---|---|---|---|---|---|---|
| 1 | [`01_Android12_20251219`](01_Android12_20251219) | Android 12 | 2025-12-19 | RK3588 | 11 | 11 |
| 2 | [`02_Debian12_20251112`](02_Debian12_20251112) | Debian 12 (Xfce 桌面) | 2025-11-12 | RK3588 | 10 | 10 |
| 3 | [`03_Ubuntu2204_RT_20251223`](03_Ubuntu2204_RT_20251223) | Ubuntu 22.04 (GNOME + RT 内核) | 2025-12-23 | RK3588 | 7 | 7 |
| 4 | [`04_Ubuntu2404_QT6_20250925`](04_Ubuntu2404_QT6_20250925) | Ubuntu 24.04 (QT6 + LVDS 1920x1080) | 2025-09-25 | RK3588 | 159 | 159 |
| 5 | [`05_fnOS_Armbian_20260903`](05_fnOS_Armbian_20260903) | fnOS / Armbian (整盘 eMMC 镜像) | 2026-09-03 | RK3588 / RK3568 / RK3566 / 其它 | 450 | 450 |
| | | | | **合计** | **637** | **637** |

## 各固件说明

### Android 12 — 2025-12-19

- 源镜像：`GB-RK3588-12-20251219.103329-nf658bf75-ALL-A-CM-D-G-Q-EN-MOB-b.img`
- 说明：安卓直播机固件，含 6 个 ADC 硬件选型变体（A/D/G/Q/EN/MOB）
- 容器：RKFW
- 设备树：11 个（DTS 反编译成功 11 个）

主要设备树：

- `uboot_FIT-header.dtb` — (无 model)
- `rk-kernel.dtb` — Rockchip RK3588 EVB1 LP4 V10 Board ztl-A588
- `ztl-rk3588EN-evb1-lp4-EN__saradc_ch2=1495__saradc_ch5=30.dtb` — Rockchip RK3588 EVB1 LP4 V10 Board ztl-EN588
- `ztl-rk3588-evb1-game-G588__saradc_ch2=259__saradc_ch5=372.dtb` — Rockchip RK3588 EVB1 LP4 V10 Board ztl-G588
- `ztl-rk3588-evb1-lp4-6xhdmi__saradc_ch2=89__saradc_ch5=30.dtb` — Rockchip RK3588 EVB1 LP4 V10 Board ztl-d588
- `ztl-rk3588-evb1-lp4-mxm-pcie__saradc_ch2=4095__saradc_ch5=375.dtb` — Rockchip RK3588 EVB1 LP4 V10 Board ztl-mxm
- `ztl-rk3588MOBA-evb1-lp4__saradc_ch2=4090__saradc_ch5=4090.dtb` — Rockchip RK3588 EVB1 LP4 V10 Board ztl-MOB588-A
- `ztl-rk3588Q-evb1-lp4-Q588__saradc_ch2=1850__saradc_ch5=30.dtb` — Rockchip RK3588 EVB1 LP4 V10 Board ztl-Q588

### Debian 12 (Xfce 桌面) — 2025-11-12

- 源镜像：`GB-RK3588-debian12-20251112-141314-xfce-v01-ALL-A-CM.img`
- 说明：标准 Debian 12 根文件系统 + Xfce
- 容器：RKFW
- 设备树：10 个（DTS 反编译成功 10 个）

主要设备树：

- `uboot_FIT-header.dtb` — (无 model)
- `rk-kernel.dtb` — ztl, A588
- `ztl-rk3588-cm.dtb` — ztl, CM588
- `ztl-rk3588s-a.dtb` — ztl, A588S
- `ztl-rk3588s-b.dtb` — ztl, B588S
- `ztl-rk3588s-ai.dtb` — ztl, AI588S

### Ubuntu 22.04 (GNOME + RT 内核) — 2025-12-23

- 源镜像：`GB-RK3588-ubuntu22.04-20251223-101344-gnome-rt-kernel-v01-ALL-A-CM.img`
- 说明：实时内核（PREEMPT_RT）版本
- 容器：RKFW
- 设备树：7 个（DTS 反编译成功 7 个）

主要设备树：

- `uboot_FIT-header.dtb` — (无 model)
- `rk-kernel.dtb` — ztl, A588
- `ztl-rk3588-cm.dtb` — ztl, CM588
- `ztl-rk3588s-a.dtb` — ztl, A588S
- `ztl-rk3588s-b.dtb` — ztl, B588S
- `ztl-rk3588s-ai.dtb` — ztl, AI588S

### Ubuntu 24.04 (QT6 + LVDS 1920x1080) — 2025-09-25

- 源镜像：`GB_A588_Ubuntu2404_20250925-113444_QT6_lvds1920x1080_v0.2.img`
- 说明：QT6 图形栈，LVDS 屏 1920x1080
- 容器：RKFW
- 设备树：159 个（DTS 反编译成功 159 个）

主要设备树：

- `uboot_FIT-header.dtb` — (无 model)
- `rk-kernel.dtb` — ztl, A588
- `recovery_FIT-header.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-cam0-ov8858-3264x2448-15fps-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-cam1-imx415-1080p-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-cam1-ov8858-1632x1224-30fps-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-cam4-ov8858-3264x2448-15fps-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-cam5-ov8858-3264x2448-15fps-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-dsi0-1024x600-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-dsi0-1080p-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-dsi1-1080p-overlay_overlay.dtb` — (无 model)
- `rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-edp-overlay_overlay.dtb` — (无 model)

### fnOS / Armbian (整盘 eMMC 镜像) — 2026-09-03

- 源镜像：`GB-FNNAS-A588-EMMC-20260903-120645.img`
- 说明：整盘 eMMC 镜像，BOOT 分区内含 Armbian 全板型 dtb 库
- 容器：GPT
- 设备树：450 个（DTS 反编译成功 450 个）

主要设备树：

- `BOOT_dtb_rockchip_rk3568-ztl-a568.dtb` — ztl, A568
- `BOOT_dtb_rockchip_rk3566-ztl-a566b.dtb` — ztl, A566
- `BOOT_dtb_rockchip_rk3588-ztl-a588.dtb` — ztl, A588
- `BOOT_dtb_rockchip_rk3588-ztl-en588.dtb` — ztl, EN588

## 目录结构

```
GG-DTB/
├── README.md            ← 本文件
├── manifest.csv         ← 全量清单（系统/文件/大小/model/sha256/来源）
├── 01_Android12_20251219/
│   ├── README.md
│   ├── dtb/             ← 原版二进制
│   └── dts/             ← 反编译源码
├── 02_Debian12_20251112/
│   ├── README.md
│   ├── dtb/             ← 原版二进制
│   └── dts/             ← 反编译源码
├── 03_Ubuntu2204_RT_20251223/
│   ├── README.md
│   ├── dtb/             ← 原版二进制
│   └── dts/             ← 反编译源码
├── 04_Ubuntu2404_QT6_20250925/
│   ├── README.md
│   ├── dtb/             ← 原版二进制
│   └── dts/             ← 反编译源码
├── 05_fnOS_Armbian_20260903/
│   ├── README.md
│   ├── dtb/             ← 原版二进制
│   └── dts/             ← 反编译源码
```

## 提取方法

固件是 Rockchip 的 **RKFW 打包格式**（U-Boot 前 102 字节头 + Loader + `RKAF` 容器），整盘镜像则是标准 **GPT**。设备树分布在三处：

1. **`boot` 分区的 second 区** —— Rockchip 资源镜像 `RSCE`，索引项 `ENTR` 步长 `0x200`，设备树按索引顺序紧随其后。板级 dtb、`rk-kernel.dtb` 都在这里。
2. **`uboot` / `recovery` 分区** —— U-Boot **FIT** 镜像，`type="flat_dt"` 的 image 是控制设备树。
3. **`rootfs` / `BOOT` 分区（ext4）** —— 文件系统里的 `.dtb` / `.dtbo` 文件，如 Armbian 的 `/dtb/rockchip/` 全板型库、Ubuntu 的 `/usr/lib/linux-image-*/rockchip/` 叠加层。
4. **全镜像逐字节补扫** —— 对分区数据做 FDT 结构校验扫描，收进 U-Boot / FIT 内嵌的小 overlay、以及文件系统里未被目录引用的残留块；这类文件在清单中标记为「内嵌 / 残留块」。

> ext4 遍历按目录项的 inode 号直接取节点（`volume.inodes[n]`），不使用路径解析，以避免大目录的 htree 查找失败；分区长度按 ext4 超级块校正（`总块数 × 块大小`），因为 RKAF 分区表里的长度字段会被截断。

反编译使用自实现的 FDT 解析器（本机无 `dtc`），输出格式与 `dtc -I dtb -O dts` 一致：空属性 `prop;`、字符串列表、`<0x00 0x02>` 单元、`[00 11 22]` 字节流、tab 缩进、`/memreserve/`。

## 命名约定

- `boot:second(RSCE)@0x1200` —— 来自 `boot` 分区 second 区、偏移 `0x1200`。
- `uboot:FIT image 'fdt'` —— 来自 `uboot` 分区 FIT 内的 `fdt` 节点。
- `BOOT:/dtb/rockchip/xxx.dtb` —— 来自 `BOOT` 分区的 ext4 文件路径。
- 文件名里的 `__` 对应原厂 RSCE 条目名中的 `#_`（如 `G588#_saradc_ch2=259`）。

## 使用方法

```bash
# 反编译校验（dts -> dtb，应与原文件一致）
dtc -I dts -O dtb -o check.dtb 01_Android12_20251219/dts/rk-kernel.dts
cmp check.dtb 01_Android12_20251219/dtb/rk-kernel.dtb

# 查看某块板子的设备树
grep -n 'model' 02_Debian12_20251112/dts/*.dts
```

## 免责声明

本仓库内容全部来自厂商公开发布的固件镜像，仅用于设备树结构分析、二次开发与维修参考。刷机有风险，回写前请务必备份原分区。

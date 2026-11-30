# Ubuntu 24.04 (QT6 + LVDS 1920x1080)

- **源镜像**：`GB_A588_Ubuntu2404_20250925-113444_QT6_lvds1920x1080_v0.2.img`
- **发布日期**：2025-09-25
- **平台**：RK3588
- **说明**：QT6 图形栈，LVDS 屏 1920x1080
- **设备树**：159 个（dtb 原版 + dts 反编译）

| 类型 | 数量 |
|---|---|
| 设备树叠加层 | 147 |
| 板级设备树 | 6 |
| 内嵌 / 残留块 | 3 |
| FIT 容器头 | 2 |
| 内核设备树 | 1 |

## 关键设备树（RK3588 相关）

> 其余 5 个为固件自带的全板型 dtb / overlay 库（含 RK3328、RK3399、RK3566、RK3568、RK3576 等其它板型），完整清单见 [`_全量清单.md`](_全量清单.md)。

| 文件 | 大小 | 节点 | model | 来源 |
|---|---|---|---|---|
| [`rk-kernel.dtb`](dts/rk-kernel.dts) | 267.1 KB | 1517 | ztl, A588 | boot:second(RSCE)@0x800 |
| [`uboot_FIT-header.dtb`](dts/uboot_FIT-header.dts) | 2.5 KB | 16 | — | uboot:FIT header |
| [`recovery_FIT-header.dtb`](dts/recovery_FIT-header.dts) | 2.0 KB | 12 | — | recovery:FIT header |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588-lubancat-5-v2.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588-lubancat-5-v2.dts) | 300.6 KB | 1751 | Embedfire LubanCat-5 V2 | rootfs:/usr/lib/linux-image-6.1.84/rockchip/rk3588-lubancat-5-v2.dtb |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588-lubancat-5.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588-lubancat-5.dts) | 300.6 KB | 1751 | Embedfire LubanCat-5 | rootfs:/usr/lib/linux-image-6.1.84/rockchip/rk3588-lubancat-5.dtb |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588-lubancat-5io.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588-lubancat-5io.dts) | 300.0 KB | 1752 | Embedfire LubanCat-5IO | rootfs:/usr/lib/linux-image-6.1.84/rockchip/rk3588-lubancat-5io.dtb |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588s-lubancat-4.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_rk3588s-lubancat-4.dts) | 253.2 KB | 1469 | Embedfire LubanCat-4 | rootfs:/usr/lib/linux-image-6.1.84/rockchip/rk3588s-lubancat-4.dtb |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi1-vp3-800x1280-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi1-vp3-800x1280-overlay_overlay.dts) | 6.0 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5io-dsi1-vp3-800x1280-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi1-vp3-800x1280-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi1-vp3-800x1280-overlay_overlay.dts) | 6.0 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5-v2-dsi1-vp3-800x1280-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi0-vp2-800x1280-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi0-vp2-800x1280-overlay_overlay.dts) | 6.0 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5-v2-dsi0-vp2-800x1280-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi0-vp2-1080p-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi0-vp2-1080p-overlay_overlay.dts) | 5.5 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5io-dsi0-vp2-1080p-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi1-vp3-1080p-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi1-vp3-1080p-overlay_overlay.dts) | 5.5 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5io-dsi1-vp3-1080p-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi1-vp3-1080p-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi1-vp3-1080p-overlay_overlay.dts) | 5.5 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5-v2-dsi1-vp3-1080p-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi0-vp2-1080p-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi0-vp2-1080p-overlay_overlay.dts) | 5.5 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5-v2-dsi0-vp2-1080p-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi0-vp2-1024x600-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi0-vp2-1024x600-overlay_overlay.dts) | 5.2 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5io-dsi0-vp2-1024x600-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi1-vp3-1024x600-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi1-vp3-1024x600-overlay_overlay.dts) | 5.2 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5io-dsi1-vp3-1024x600-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi1-vp3-1024x600-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi1-vp3-1024x600-overlay_overlay.dts) | 5.2 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5-v2-dsi1-vp3-1024x600-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi0-vp2-1024x600-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5-v2-dsi0-vp2-1024x600-overlay_overlay.dts) | 5.2 KB | 38 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5-v2-dsi0-vp2-1024x600-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi0-vp2-800x1280-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588-lubancat-5io-dsi0-vp2-800x1280-overlay_overlay.dts) | 4.5 KB | 33 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588-lubancat-5io-dsi0-vp2-800x1280-overlay.dtbo |
| [`rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588s-lubancat-4-v1-dsi0-800x1280-overlay_overlay.dtb`](dts/rootfs_usr_lib_linux-image-6.1.84_rockchip_overlay_rk3588s-lubancat-4-v1-dsi0-800x1280-overlay_overlay.dts) | 4.5 KB | 33 | — | rootfs:/usr/lib/linux-image-6.1.84/rockchip/overlay/rk3588s-lubancat-4-v1-dsi0-800x1280-overlay.dtbo |

---

每个 `.dtb` 都在 `dtb/`，同名反编译源码在 `dts/`。回编译：

```bash
dtc -I dts -O dtb -o out.dtb dts/uboot_FIT-header.dts
```

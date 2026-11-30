# Debian 12 (Xfce 桌面)

- **源镜像**：`GB-RK3588-debian12-20251112-141314-xfce-v01-ALL-A-CM.img`
- **发布日期**：2025-11-12
- **平台**：RK3588
- **说明**：标准 Debian 12 根文件系统 + Xfce
- **设备树**：10 个（dtb 原版 + dts 反编译）

| 类型 | 数量 |
|---|---|
| 板级设备树 | 5 |
| 内嵌 / 残留块 | 3 |
| FIT 容器头 | 1 |
| 内核设备树 | 1 |

## 文件清单

| 文件 | 大小 | 节点 | model | 来源 |
|---|---|---|---|---|
| [`uboot_FIT-header.dtb`](dts/uboot_FIT-header.dts) | 2.5 KB | 19 | — | uboot:FIT header |
| [`uboot_fdt.dtb`](dts/uboot_fdt.dts) | 8.7 KB | 52 | Rockchip RK3588 Evaluation Board | uboot:FIT image 'fdt' |
| [`rk-kernel.dtb`](dts/rk-kernel.dts) | 286.2 KB | 1605 | ztl, A588 | boot:second(RSCE)@0x1200 |
| [`ztl-rk3588-cm.dtb`](dts/ztl-rk3588-cm.dts) | 300.1 KB | 1681 | ztl, CM588 | boot:second(RSCE)@0x90600 |
| [`ztl-rk3588s-a.dtb`](dts/ztl-rk3588s-a.dts) | 259.3 KB | 1441 | ztl, A588S | boot:second(RSCE)@0xdb800 |
| [`ztl-rk3588s-b.dtb`](dts/ztl-rk3588s-b.dts) | 260.2 KB | 1451 | ztl, B588S | boot:second(RSCE)@0x11c600 |
| [`ztl-rk3588s-ai.dtb`](dts/ztl-rk3588s-ai.dts) | 260.3 KB | 1451 | ztl, AI588S | boot:second(RSCE)@0x15d800 |
| [`rootfs_raw_0x0ff4f5226.dtb`](dts/rootfs_raw_0x0ff4f5226.dts) | 45.5 KB | 209 | Rockchip RK3399pro-npu EVB V10 multi cam Board | rootfs:raw@0xff4f5226 |
| [`rootfs_raw_0x0ff838f0e.dtb`](dts/rootfs_raw_0x0ff838f0e.dts) | 1.3 KB | 7 | Rockchip RK3399PRO NPU | rootfs:raw@0xff838f0e |
| [`rootfs_raw_0x10353ba26.dtb`](dts/rootfs_raw_0x10353ba26.dts) | 41.9 KB | 183 | Rockchip RK3399pro-npu EVB V10 Board | rootfs:raw@0x10353ba26 |

---

每个 `.dtb` 都在 `dtb/`，同名反编译源码在 `dts/`。回编译：

```bash
dtc -I dts -O dtb -o out.dtb dts/uboot_FIT-header.dts
```

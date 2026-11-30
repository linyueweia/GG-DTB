# Ubuntu 22.04 (GNOME + RT 内核)

- **源镜像**：`GB-RK3588-ubuntu22.04-20251223-101344-gnome-rt-kernel-v01-ALL-A-CM.img`
- **发布日期**：2025-12-23
- **平台**：RK3588
- **说明**：实时内核（PREEMPT_RT）版本
- **设备树**：7 个（dtb 原版 + dts 反编译）

| 类型 | 数量 |
|---|---|
| 板级设备树 | 5 |
| FIT 容器头 | 1 |
| 内核设备树 | 1 |

## 文件清单

| 文件 | 大小 | 节点 | model | 来源 |
|---|---|---|---|---|
| [`uboot_FIT-header.dtb`](dts/uboot_FIT-header.dts) | 2.5 KB | 19 | — | uboot:FIT header |
| [`uboot_fdt.dtb`](dts/uboot_fdt.dts) | 8.7 KB | 52 | Rockchip RK3588 Evaluation Board | uboot:FIT image 'fdt' |
| [`rk-kernel.dtb`](dts/rk-kernel.dts) | 301.1 KB | 1691 | ztl, A588 | boot:second(RSCE)@0x1200 |
| [`ztl-rk3588-cm.dtb`](dts/ztl-rk3588-cm.dts) | 301.7 KB | 1694 | ztl, CM588 | boot:second(RSCE)@0x97e00 |
| [`ztl-rk3588s-a.dtb`](dts/ztl-rk3588s-a.dts) | 259.6 KB | 1446 | ztl, A588S | boot:second(RSCE)@0xe3600 |
| [`ztl-rk3588s-b.dtb`](dts/ztl-rk3588s-b.dts) | 260.2 KB | 1451 | ztl, B588S | boot:second(RSCE)@0x124600 |
| [`ztl-rk3588s-ai.dtb`](dts/ztl-rk3588s-ai.dts) | 260.7 KB | 1458 | ztl, AI588S | boot:second(RSCE)@0x165800 |

---

每个 `.dtb` 都在 `dtb/`，同名反编译源码在 `dts/`。回编译：

```bash
dtc -I dts -O dtb -o out.dtb dts/uboot_FIT-header.dts
```

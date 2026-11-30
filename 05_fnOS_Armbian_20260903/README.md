# fnOS / Armbian (整盘 eMMC 镜像)

- **源镜像**：`GB-FNNAS-A588-EMMC-20260903-120645.img`
- **发布日期**：2026-09-03
- **平台**：RK3588 / RK3568 / RK3566 / 其它
- **说明**：整盘 eMMC 镜像，BOOT 分区内含 Armbian 全板型 dtb 库
- **设备树**：450 个（dtb 原版 + dts 反编译）

| 类型 | 数量 |
|---|---|
| 板级设备树 | 355 |
| 设备树叠加层 | 72 |
| 内嵌 / 残留块 | 23 |

## 关键设备树（A588 / ztl 系列相关）

> 其余 446 个为固件自带的全板型 dtb / overlay 库（含 RK3328、RK3399、RK3566、RK3568、RK3576 等其它板型），完整清单见 [`_全量清单.md`](_全量清单.md)。

| 文件 | 大小 | 节点 | model | 来源 |
|---|---|---|---|---|
| [`BOOT_dtb_rockchip_rk3588-ztl-a588.dtb`](dts/BOOT_dtb_rockchip_rk3588-ztl-a588.dts) | 308.6 KB | 1734 | ztl, A588 | BOOT:/dtb/rockchip/rk3588-ztl-a588.dtb |
| [`BOOT_dtb_rockchip_rk3588-ztl-en588.dtb`](dts/BOOT_dtb_rockchip_rk3588-ztl-en588.dts) | 301.6 KB | 1671 | ztl, EN588 | BOOT:/dtb/rockchip/rk3588-ztl-en588.dtb |
| [`BOOT_dtb_rockchip_rk3568-ztl-a568.dtb`](dts/BOOT_dtb_rockchip_rk3568-ztl-a568.dts) | 183.4 KB | 1085 | ztl, A568 | BOOT:/dtb/rockchip/rk3568-ztl-a568.dtb |
| [`BOOT_dtb_rockchip_rk3566-ztl-a566b.dtb`](dts/BOOT_dtb_rockchip_rk3566-ztl-a566b.dts) | 177.3 KB | 1069 | ztl, A566 | BOOT:/dtb/rockchip/rk3566-ztl-a566b.dtb |

---

每个 `.dtb` 都在 `dtb/`，同名反编译源码在 `dts/`。回编译：

```bash
dtc -I dts -O dtb -o out.dtb dts/BOOT_dtb_rockchip_rk3568-ztl-a568.dts
```

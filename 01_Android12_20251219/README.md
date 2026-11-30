# Android 12

- **源镜像**：`GB-RK3588-12-20251219.103329-nf658bf75-ALL-A-CM-D-G-Q-EN-MOB-b.img`
- **发布日期**：2025-12-19
- **平台**：RK3588
- **说明**：安卓直播机固件，含 6 个 ADC 硬件选型变体（A/D/G/Q/EN/MOB）
- **设备树**：11 个（dtb 原版 + dts 反编译）

| 类型 | 数量 |
|---|---|
| 板级设备树 | 7 |
| FIT 容器头 | 1 |
| 内核设备树 | 1 |
| 其它 | 1 |
| 内嵌 / 残留块 | 1 |

## 文件清单

| 文件 | 大小 | 节点 | model | 来源 |
|---|---|---|---|---|
| [`uboot_FIT-header.dtb`](dts/uboot_FIT-header.dts) | 2.5 KB | 16 | — | uboot:FIT header |
| [`uboot_fdt.dtb`](dts/uboot_fdt.dts) | 8.0 KB | 48 | Rockchip RK3588 Evaluation Board | uboot:FIT image 'fdt' |
| [`rk-kernel.dtb`](dts/rk-kernel.dts) | 285.8 KB | 1609 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-A588 | boot:second(RSCE)@0x1800 |
| [`ztl-rk3588EN-evb1-lp4-EN__saradc_ch2=1495__saradc_ch5=30.dtb`](dts/ztl-rk3588EN-evb1-lp4-EN__saradc_ch2=1495__saradc_ch5=30.dts) | 275.1 KB | 1549 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-EN588 | boot:second(RSCE)@0x49000 |
| [`ztl-rk3588-evb1-game-G588__saradc_ch2=259__saradc_ch5=372.dtb`](dts/ztl-rk3588-evb1-game-G588__saradc_ch2=259__saradc_ch5=372.dts) | 280.6 KB | 1564 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-G588 | boot:second(RSCE)@0x8de00 |
| [`ztl-rk3588-evb1-lp4-6xhdmi__saradc_ch2=89__saradc_ch5=30.dtb`](dts/ztl-rk3588-evb1-lp4-6xhdmi__saradc_ch2=89__saradc_ch5=30.dts) | 281.7 KB | 1563 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-d588 | boot:second(RSCE)@0xd4200 |
| [`ztl-rk3588-evb1-lp4-mxm-pcie__saradc_ch2=4095__saradc_ch5=375.dtb`](dts/ztl-rk3588-evb1-lp4-mxm-pcie__saradc_ch2=4095__saradc_ch5=375.dts) | 285.4 KB | 1605 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-mxm | boot:second(RSCE)@0x11aa00 |
| [`ztl-rk3588MOBA-evb1-lp4__saradc_ch2=4090__saradc_ch5=4090.dtb`](dts/ztl-rk3588MOBA-evb1-lp4__saradc_ch2=4090__saradc_ch5=4090.dts) | 290.1 KB | 1638 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-MOB588-A | boot:second(RSCE)@0x162000 |
| [`ztl-rk3588Q-evb1-lp4-Q588__saradc_ch2=1850__saradc_ch5=30.dtb`](dts/ztl-rk3588Q-evb1-lp4-Q588__saradc_ch2=1850__saradc_ch5=30.dts) | 274.4 KB | 1545 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-Q588 | boot:second(RSCE)@0x1aaa00 |
| [`boot_tail_868059.dtb`](dts/boot_tail_868059.dts) | 285.3 KB | 1605 | Rockchip RK3588 EVB1 LP4 V10 Board ztl-mxm | boot:tail@0x27bc6db |
| [`dtbo_raw_0x0004fd266.dtb`](dts/dtbo_raw_0x0004fd266.dts) | 379 B | 3 | — | dtbo:raw@0x4fd266 |

---

每个 `.dtb` 都在 `dtb/`，同名反编译源码在 `dts/`。回编译：

```bash
dtc -I dts -O dtb -o out.dtb dts/uboot_FIT-header.dts
```

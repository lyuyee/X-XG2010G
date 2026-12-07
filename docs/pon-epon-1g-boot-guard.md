# epon-1g 冷启动挂死：排查记录

## 现象

`/etc/config/pon` 的 `mode` 设为 `epon-1g` 后重启，`pon0` 一 up 就静默挂死：
无 panic、无 Oops、串口打印被从字符串中间截断，只能断电。GPON、XG-PON、
10G-EPON 均正常。

## 已排除的假设

| 假设 | 结论 | 依据 |
|---|---|---|
| SCU 基址弄错 | 排除 | 正确窗口是 `scuclk@1fb00000`：`WAN_CONF=9`、`SSTR=0xD09`（HSGMII），与 GPON 完全一致 |
| `PHYSET10` 清 `GPON_MODE`、`XPON_SETTING=0x14F` 致命 | 排除 | 在运行中的 PHY 上原样写入，不挂 |
| TXPLL `0x00fed555` 把 VCO 推出合法频段 | 排除 | 三个 PLL 寄存器回放后系统正常 |
| 前端 EN7572 I2C 超时占满 workqueue | 排除 | 该打印与 GPON 一字不差，挂点不在 I2C |
| VLAN 子接口首次加入 bridge 与 `start_work` 并发 | 排除 | 关闭 `IPTV.auto` 后，`ifup WAN` 单独拉起 `pon0` 依然瞬间挂死 |
| PCS/PMA 侧的 `first_plug` 校准序列 | 本轮未走到 | 见下，挂死发生在更前面 |

**方法学提醒**：早先那批 `devmem` 探针（读 `0x124`/`0x130`/`0x138`/`0x5e0`/
`0x5f0`）全是在「GPON 已跑过数千秒」的热态 PHY 上做的，读 `0x5f0` 有值且
写入正常。热态通过不能推出冷态安全——这条读数恰恰掩盖了真正的故障点。

## 定论（2026-12-07，靠 `EP1G:` 打点拿到）

串口日志最后一行是：

```
[   41.981474] EP1G: mask_irqs: epon int_enable3 done
```

其后零输出，直到 BL21。`mask_irqs` 里紧随其后的语句正是：

```c
if (airoha_xpon_epon_is_1g(xpon))
	airoha_pon_phy_write(xpon, AIROHA_GEPON_INT_ENABLE, 0);   /* 0x1faf05f0 */
```

即 **CPU 停在这条 MMIO 写上**，而且是在 `first_plug` 之前、`config_rx` 之前。
机制：`0x1faf` 的 `0x5xx` 子块在 PHY 冷态（刚出复位、PLL 未起、1G 档从未
建立）没有时钟，APB 不回 `PREADY`，posted write 把互连拖死，连 printk 都
发不出去。对比之下：

| 地址 | 冷态是否可访问 | 说明 |
|---|---|---|
| `0x1faf_1024`（0x1000 页，XEPON PCS） | 可 | GPON/XG-PON 冷启动一直在写 |
| `0x1faf_0124 / 0138`（0x1xx 页，GEPON PHYSET） | 可 | 冷启动三条写都通过 |
| `0x1faf_05f0`（0x5xx 页，1G GEPON 中断） | **不可** | 冷态写即挂死 |

因此 GPON 冷启动没事：它的 `mask_irqs` 走 `else` 分支，只碰 `0x1faf1024`。

## 处置

1. **去掉冷态那条写**（补丁 `patches/feeds/pon_drivers/airoha-xpon/src/0002-epon-1g-cold-bringup.patch`）：
   - `mask_irqs`：只有 `pcs_profile_valid && pcs_profile == EPON_1G`（即 1G 档
     已经起来、PLL 已供时钟）时才写 `0x5f0`；冷启动首次进入时跳过。此时本来
     也没有 1G 中断需要屏蔽——`phy_irq` 线程同样要求 `pcs_profile_valid` 才分发。
   - `start_1g_rx`：删掉开头那条冗余的 `0x5f0` 写。中断在 `config_rx` 之后
     由 `INT_CLEAR` + `INT_ENABLE` 统一配置。
2. **保留并细化面包屑**：`airoha-xpon` 侧前缀 `EP1G:`（`prepare_frontend_locked`
   各步、`mask_irqs`、`start_1g_rx`、`config_rx` 前后）；内核 PCS 侧由
   `patches-6.18/609-pcs-an7581-pon-stage-breadcrumbs.patch` 在 608 搭出来的
   `first_plug` / `plug_in` 里插了 15 条 `PON: stage ...`，用于确认修掉 `0x5f0`
   之后挂点是否继续下移到 PMA 校准内部。
3. 已移除早期那版 `S16pon-mode-guard`（连续 4 次失败回退 `xgpon`）。它不是
   修复，只是掩盖，且无条件回退会把正常的 `epon-1g` 配置也改掉。
4. `procd` 看门狗补丁（`package/system/procd/patches/001-*`）让 watchdog 在
   驱动回报的 28s 上限内真正 arm：挂死后 24s 自动复位，而不是等拔电。

## 下次启动的判定树

- 停在 `EP1G: mask_irqs: gepon int_enable(0x5f0) skipped (phy not up)` 之后
  → 已越过原挂点，往下看。
- 停在 `EP1G: 1g_rx: config_rx enter` 之后无返回，且最后一条 `PON: stage ...`
  是某一步 → 挂点在该步内部的寄存器访问，直接按该步定位。
- 停在 `EP1G: 1g_rx: physet10 ...` / `xpon_setting ...` 附近 → 0x1xx 页也不可
  访问，说明整个 `0x1faf` 在冷态都没上电，需要先补 PHY 上电/时钟序列。
- 跑完 `PON PMA sequence finished` 且 `line configured: mode=3` → 修复成立。

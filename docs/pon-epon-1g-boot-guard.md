# epon-1g 冷启动挂死：排查记录

## 现象

`/etc/config/pon` 的 `mode` 设为 `epon-1g` 后重启，`pon0` 一 up 就静默挂死：
无 panic、无 Oops、串口打印被从字符串中间截断，只能断电。GPON、XG-PON、
10G-EPON 均正常。

## 已排除的假设

| 假设 | 结论 | 依据 |
|---|---|---|
| 1G GEPON 子块（`0x1faf0xxx`）未上电，写即挂总线 | 排除 | `devmem` 读 `0x124`/`0x130`/`0x138`/`0x5e0`/`0x5f0` 均有值且写入正常 |
| SCU 基址弄错 | 排除 | 正确窗口是 `scuclk@1fb00000`：`WAN_CONF=9`、`SSTR=0xD09`（HSGMII），与 GPON 完全一致 |
| `PHYSET10` 清 `GPON_MODE`、`XPON_SETTING=0x14F` 致命 | 排除 | 在运行中的 PHY 上原样写入，不挂 |
| TXPLL `0x00fed555` 把 VCO 推出合法频段 | 排除 | 三个 PLL 寄存器回放后系统正常 |
| 前端 EN7572 I2C 超时占满 workqueue | 排除 | 该打印与 GPON 一字不差，挂点不在 I2C |
| VLAN 子接口首次加入 bridge 与 `start_work` 并发 | 排除 | 关闭 `IPTV.auto` 后，`ifup WAN` 单独拉起 `pon0` 依然瞬间挂死 |

**方法学提醒**：以上 `devmem` 探针全部是在「GPON 已跑过数千秒」的热态 PHY
上做的，而故障发生在冷态首次 bring-up。热态通过不能推出冷态安全。

## 当前结论

同一个 `airoha_pcs_pon_config_rx(EPON_1G)`：

- **冷首次**（`pon0` 从未 up）：零输出即挂，连 `PrCal` 都到不了；
- **热切换**（GPON 先跑一段再切）：完整跑完，`PrCal attempt=1 lock=1`、
  `PMA sequence finished`、`line configured: mode=3`。

即：**EPON_1G 的配置序列依赖 PMA/PHY 已被 GPON 预热**。这与 608 补丁里把该
档标注为 `reserved`、无任何 line mode 选用是一致的。

## 处置

- 已移除早期那版 `S16pon-mode-guard`（连续 4 次失败回退 `xgpon`）。它不是
  修复，只是掩盖，且无条件回退会把正常的 `epon-1g` 配置也改掉。
- 改为在 `airoha-xpon` 冷启动路径插入面包屑（补丁
  `patches/feeds/pon_drivers/airoha-xpon/src/0002-trace-epon-1g-cold-bringup.patch`），
  前缀 `EP1G:`，用于定位冷态下第一条挂死的 MMIO 写：
  `prepare_frontend_locked` 各步、`mask_irqs` 每条写、`start_1g_rx` 三条写、
  `config_rx` 前后。

## 待定

面包屑跑完后：

- 若停在 `config_rx enter` 之后无返回 → 挂点在 PCS 侧，需要给
  `608-net-pcs-airoha-add-AN7581-PON-line-modes.patch` 的 `first_plug` 再加点；
- 若停在三条写之一 → 按该写定位对应的时钟/门控位，在写之前先释放。

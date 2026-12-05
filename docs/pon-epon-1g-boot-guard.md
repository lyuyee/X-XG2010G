# EPON 1G 冷启动重启循环与引导守卫

状态：已加引导守卫（可自愈），根因待在硬件上确认。

## 现象

- PON 线路上把制式切成 **EPON 1G（`epon-1g`）**，正常重启一次不报错；
- 之后**断电（冷启动）**，设备卡在引导阶段被反复复位，串口之外的任何手段都
  等不到系统起来，只能进 U-Boot 重新刷机；
- GPON（`gpon`）、XG-PON（`xgpon`）、XGS-PON（`xgspon`）、10G-EPON
  （`epon-10g-1g`）都没有这个问题。

## 已经排除的方向

- **配置持久化**：`/etc/config/pon` 是 overlay 上的普通 uci 文件，`ponctl mode
  set` 走 netlink 到驱动（`airoha-xpon-ctl`），不写 flash、不写 pon_data 分区，
  冷启动读到的是同一个值，不存在「断电把配置写坏」。
- **用户态时序**：`/etc/init.d/pon`（S18）在系统挂载 overlay 之后才执行
  `ponctl --device pon0 mode set epon-1g`，`ponctl` 只做一次 netlink 请求，
  自身不阻塞。也就是说 EPON 制式是在用户态才被应用的，冷启动与热重启
  在这一步之前的路径完全相同。
- **驱动补丁的初始化表**：本仓库 `patches/feeds/pon_drivers` 里已经把原厂
  349 条 MAC 初始化表删掉（2026-11-18 实测会破坏 OAM 通道），EPON 启动序列
  现在只保留三条 TRX/TX_FETCH 覆盖寄存器 + SCU 复位序列，不存在「冷启动
  多跑一段可疑初始化表」的可能。

## 当前判断

剩下的差异在**冷启动时前端（BOSA）与 SerDes 的就绪时序**：1.25G/1.25G 的
EPON 制式要在 MAC 起来的同时把 SerDes 拉到 1G 速率并读前端 I2C（光环回、
DDM）。冷启动时模块供电晚于 MAC 初始化，I2C 总线可能被从设备拉住（SDA 长期
为低），单次传输要等满 1000 ms 超时；`link_work` 的轮询周期只有 250 ms，
`AIROHA_XPON_I2C_BACKOFF_MAX_MS` 的指数退避虽然在，但**首次失败前就已经
卡在超时里**，workqueue 被占满后系统喂不了硬件 watchdog，于是复位 → 重新
进入同一条路径 → 无限重启。热重启时模块一直有电，所以复现不了。

这条判断与仓库里已有的注释一致：

> 单次 I2C 传输超时是 1000ms，而链路轮询周期只有 250ms —— 总线被从设备拉死
> （SDA 长期为低）后，固定 2s 重试会让 link_work 反复卡在超时里，workqueue
> 被占满，系统最终响应不了 watchdog。

## 已落地的处置：`/etc/rc.d/S16pon-mode-guard`

既然卡住的是内核线程、用户态来不及介入，固件层能做的是**让设备自愈**：

1. 每次引导先给 `/etc/pon-mode-guard.attempts` 加一；
2. 引导扫描结束后等 150 秒，没被复位就把计数清零 —— 这次算成功；
3. 连续 **4 次**没走完引导，判定上一次改出来的制式起不来，把
   `/etc/config/pon` 的 `mode` 回退成另一个保守制式（默认 `xgpon`，
   已经是 xgpon 时退到 `gpon`），并写 `/etc/pon-mode-guard.log` 与 syslog；
4. 回退后设备能正常开机，不再需要进 U-Boot 重刷，故障制式记录在
   `/etc/pon-mode-guard.reverted` 里，便于复现与继续排查。

脚本放在 `etc/rc.d/S16…` 而不是 `etc/init.d/` + 软链接：既要保证排在 S18 的
`pon.init` 之前，也因为本仓库从 Windows 导出、git 里没有可执行位，只有 rc.d
里这份会被 rcS 直接执行。

## 下一步（需要硬件）

要真正修掉根因，需要一次 EPON 1G 冷启动的串口日志：

- 在 `ponctl mode set epon-1g` 前后打开 `dmesg -w`，看是哪个内核线程先卡住；
- 如果是 I2C 传输超时，把首次失败前的探测改成「先测 SDA 电平再发事务」，
  或把 1G 制式的 SerDes 拉起放到模块上电确认之后（驱动侧改动）。

在拿到这份日志之前，任何对 `airoha-xpon` 启动序列的改动都是猜测，可能把
当前正常的 XG-PON 路径一起弄坏，因此本轮只做守卫、不动驱动。

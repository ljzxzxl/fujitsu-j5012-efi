# SimpleBCM 方案说明

本方案（原 `simplebcm` 分支）实现**不依赖 OCLP-Mod root patch** 的博通无线栈，现已是 `main` 分支上的正式引导配置，可直接写入 EFI 分区使用。

**状态：2026-11-28 正式启用，已通过 fast-forward 合并到 `main`（合并点 `c3f4122`）并推送。** 1TB 主系统盘先回滚 OCLP-Mod root patch，再把 EFI 的 `EFI/` 换成本仓库 `BOOT/` + `OC/`（旧 OCLP 目录改名 `EFI-OCLP` 留作回滚备份），重启后实机验证通过：

- EFI 上 140 个引导文件与 `c3f4122` 逐字节一致，系统卷 `Sealed: Yes`；
- `cn.laobamac.SimpleBCM 1.2.0` 加载，配合原生 `IO80211Family 1200.13.1` + `IOSkywalkFamily 1.0`；旧的 `IO80211FamilyLegacy` / `AirPort.BrcmNIC` / `AMFIPass` 全部消失；
- 固件为内嵌的 `AirPortDriverBrcmNIC-1772.1`；5G ch48 / 80 MHz / 802.11ac / 867 Mbps，蓝牙控制器与 AWDL 均正常，AuxKC 一次重建成功；**当时记的「AirDrop 正常」只是看到 `AirDrop Supported` 静态标志，2026-12-05 实机复测已证伪**，Auto Unlock 等 BLE 功能同样未单独验证；
- `csr-active-config=ff0f0000` 与 `Authenticated Root: disabled` 是本分支为注入第三方 kext 有意保留的配置，**不是 root patch 残留**。

历史验证基线：2026-11-16 在 500GB 备用盘全新安装 macOS 26.7.3 完成实机验证，最终 EFI 与分支逐字节一致。完整过程、已证伪的路径与本机特定结论见 [`docs/SimpleBCM-Validation.md`](SimpleBCM-Validation.md)。

> 下文第 4、6 节以及「前提：必须在干净、未打过 root patch 的系统上验证」等表述，是 2026-11-16 备用盘验证阶段的历史记录；当时 1TB 主系统卷为 `Sealed: Broken`，该前提已于 11-28 回滚补丁后消除。当前状态以本节与项目笔记为准。

> **2026-12-05/06 状态更正**：AirDrop 在 macOS 26.7.3 + SimpleBCM 下**不可用**。已用 `wdutil` 排除 WiFi / AWDL / SimpleBCM（AWDL Master 6/149、awdl0 双向收发正常），断点在 Tahoe `bluetoothd` 的 LE 广播子系统（广播更新全部被 `Stack is not started` 丢弃）；`-btlfxboardid` 恢复蓝牙扫描但不解决广播，上游 issue #18 判为 Bluetooth-side problems。因此下文第 4、6 节里所有「AirDrop 双向」作为验收项或「正常」结论均为历史记录，不再成立；`-sbcmawdlcc` 现已加入 boot-args 且实机 `AWDLCoexistenceStatus=Active`，但 `Selections=0` 从未选出共存信道，对 AirDrop 无收益。另：SimpleHDA 1.0.2 曾恢复板载 ALC897 音频，12-06 已整体移除，当前仅 HDMI/DP 输出。详见 `README.md` 的「不工作 / 存在缺陷」一节。

---

## 1. 为什么本机可行

- 本机无线卡：Dell DW1820A / BCM4350，PCI ID `14e4:43a3`，蓝牙 `0a5c:6412`（USB HS14）。
- SimpleBCM v1.2.0 RELEASE 的二进制内嵌 `AirPort_BrcmNIC` 驱动，固件标识 `AirPortDriverBrcmNIC-1772.1`（与本机当前固件版本一致），其 `IONameMatch` 恰为 `pci14e4,43a0` / `pci14e4,43a3` / `pci14e4,43ba`。**`43a3` 在内建匹配表内，是一等公民**；相反 `43b1`（DW1560 / BCM94352Z）不在表内，需要靠 `AirPortBrcmNIC_Injector` 才能匹配，这也是不建议换卡的原因之一。
- SimpleBCM 使用系统原生 `IOSkywalkFamily` / `IO80211Family`，通过 OpenCore 注入，不改写密封系统卷。支持 Sonoma 14 / Sequoia 15 / Tahoe 26，不限制小版本（`MinKernel=23.0.0`、`MaxKernel=25.99.99`）。
- **前提：必须在干净、未打过 root patch 的系统上启用。** 这是 2026-11-16 备用盘验证阶段的约束（当时 1TB 主系统卷为 `Sealed: Broken`）；用户已于 2026-11-28 回滚补丁至 `Sealed: Yes` 并正式切换，前提已消除。今后若重新打过 root patch，仍需先 revert 再启用本方案。

## 2. 版本与完整性

| 项目 | 值 |
| --- | --- |
| 版本 | `SimpleBCM` v1.2.0 RELEASE（2026-11-04，正式版） |
| 包 SHA256 | `3814c059ed46501d26c09f4a5d605ad3d91528fdb0e2c41bb9b191233ba2d1aa...` |
| 二进制 SHA256 | `08ecab974903a33b6376bb2236c4a47f2e67341ca94d21122530499e150ac929`（与官方 `Extra/manifest.json` 一致） |
| 项目地址 | https://github.com/laobamac/SimpleBCM |

选择 v1.2.0 而非 v1.2.1-alpha 的原因：issue #7 的「Mac → iPhone 隔空投送失败」在 1.2.0 修复并实测稳定；1.2.1-alpha 虽新增 CN 地区 ch36–48 的 80 MHz 功率记录修复（对应本机历史上 `brcmfx-country=CN` 导致 5G 消失的问题），但属预发布，且 issue #12 记录了 DW1560 上 AirDrop 单向失败。本机继续保留 `brcmfx-country=US`，用不上 CN 修复。**2026-11-16 实机补充：v1.2.1-alpha 已在本机 26.7.3 实测，CLM 补丁正常安装但 5G 仍不可见，确认无效，不要再作为备选项。**

## 3. 相对旧 `main`（`254edc6`）的改动（`OC/config.plist`）

采用文本级最小编辑，保持原 XML 排版，与旧 `main` 的 diff 只有 24 行新增 / 6 行删除；合并后这些改动已在 `main` 上生效。

**禁用（保留条目与文件，便于回退）**

| 位置 | 条目 |
| --- | --- |
| Kernel → Add | `IOSkywalkFamily.kext` |
| Kernel → Add | `IO80211FamilyLegacy.kext` |
| Kernel → Add | `IO80211FamilyLegacy.kext/Contents/PlugIns/AirPortBrcmNIC.kext` |
| Kernel → Add | `AMFIPass.kext` |
| Kernel → Block | `com.apple.iokit.IOSkywalkFamily` / `Exclude` |

**删除**：`boot-args` 中的 `-amfipassbeta`。

**保留（关键，勿删）**：`Lilu.kext`、`AirportBrcmFixup.kext`、`AirPortBrcmNIC_Injector.kext`、`BlueToolFixup.kext`、`BrcmFirmwareData.kext`、`BrcmPatchRAM3.kext`、`brcmfx-country=US`、`-lilubetaall`。

- SimpleBCM **只替换 WiFi 栈，不含任何蓝牙实现**（二进制内蓝牙字符串命中数为 0），蓝牙三件套必须保留，否则 AirDrop / Handoff 全部失效。
- `brcmfx-country=US` 必须保留：小米路由器 Mesh 锁定 5G ch44 / 80 MHz，Broadcom CN 规则表在 36–48 段缺少 80 MHz 功率记录，设成 CN 会让 5G 彻底消失。
- `AirPortBrcm4360_Injector.kext` 条目保留但 `MaxKernel=19.99.99`，在 Tahoe 下不会加载，无影响。

**新增**：`SimpleBCM.kext` 条目（`Arch=x86_64`、`MinKernel=23.0.0`、`MaxKernel=25.99.99`、`ExecutablePath=Contents/MacOS/SimpleBCM`）。

**加载顺序**（官方 `Extra/config.AirportBrcmFixup.fragment.plist` 要求）：

```
Lilu → AirportBrcmFixup → SimpleBCM → [AirPortBrcm4360_Injector，Tahoe 不加载] → AirPortBrcmNIC_Injector
```

改动后 `Kernel → Add` 共 30 项，其中 26 项启用。

## 4. 使用方法（推荐 U 盘 + 空磁盘）

本机有两块同名 EFI 分区（GPT DiskUUID 分别为 `637D2720-8B4A-4AE8-8FC2-B5E1D7FDF527`（500GB 盘）与 `64C93832-DA29-4BB5-BED2-E7C41E14A1F5`（1TB 盘）），磁盘编号每次重启会互换，历史上出现过「固件从另一份镜像 EFI 引导，改 config 不生效」的问题。因此**不要把验证版 EFI 写入任何内置盘的 EFI 分区**：

1. 准备一个 U 盘，抹为 GPT / FAT32，把本分支仓库内的 `BOOT` 与 `OC` 复制到 U 盘 EFI 分区根目录（`EFI/BOOT`、`EFI/OC`）。
2. BIOS 启动菜单选择 U 盘引导 OpenCore，选择 macOS 安装器。
3. 目标盘选 500GB 空盘（当前 APFS 容器内只有一个近乎空的 `970EVO` 卷）；安装过程多次重启时持续用 U 盘引导。安装阶段走有线 `en0`，不依赖 WiFi。
4. 全新安装完成、进入桌面后，即可开始验证。1TB 主系统与原 EFI 全程不动，拔掉 U 盘或在 BIOS 选回原引导即完成回退。

## 5. 验证清单

```bash
system_profiler SPAirPortDataType        # Card Type / 固件 / 36-165 信道 / Country Code US / AirDrop Supported / Auto Unlock Supported
ifconfig awdl0                           # UP + RUNNING + active
networksetup -listpreferredwirelessnetworks en1   # 把 MiWiFi_5G 提到首位，确认 ch44 / 80 MHz / 867 Mbps
system_profiler SPBluetoothDataType      # 蓝牙控制器 On、设备可配对
csrutil status                           # 对比主系统
diskutil apfs list | grep -i sealed      # 应为 Sealed: Yes
kmutil showloaded --list-only | grep -iE 'skywalk|80211|SimpleBCM'   # 不应有降版注入
ioreg -l -w0 | grep -i cn.laobamac.SimpleBCM
```

功能测试：AirDrop 双向（Mac → iPhone、iPhone → Mac）、Handoff、通用剪贴板、Apple Watch 解锁、隔空播放；重启与睡眠唤醒后 WiFi 自动重连；系统更新应显示增量 delta 包而非完整安装包。顺带复核 `alcid=98` 音频输入、USB 14 端口、显卡 Metal。

SimpleBCM 包内 `Extra/bcmprobe --scan` 可在本机直接运行作只读诊断，DEBUG 包的 `Extra/collect.py` 可生成完整诊断包反馈给作者。

## 6. 已知风险

- **必须严格按官方配置片段改，不能只替换 kext**：项目 issue #11 的内核 panic 就是沿用旧 config 导致的；issue #4 的「WiFi 开关打不开 / 0x52 EPWROFF」多因加载顺序错误或 SSDT 屏蔽了网卡。
- **`43a3` 的实机验证**：上游仓库 issue 中检索 `43a3` / `DW1820A` / `BCM4350` 为 0 条公开报告，`Extra/Validation.json` 写有 `hardwareValidation: not-run-by-build`；但 2026-11-16 已在本机 500GB 盘完成全新安装实机验证（见 `docs/SimpleBCM-Validation.md`），EFI 可引导、SimpleBCM 栈可加载并注册原生 Skywalk 适配器。
- **项目较新**：2026-10-25 建库、11-04 正式版；issue 里有内核 panic、WiFi 自动关闭、单向 AirDrop 等已关闭记录。ABI 按 Darwin 主版本 23/24/25 选择载荷，macOS 27 需等作者适配。
- **Tahoe 特有的速率 / 5G 可见性问题（实机更正）**：issue #10 报告 26.7.2 + `43ba` 只协商 40 MHz / 324 Mbps。**本机已证伪的路径**：v1.2.1-alpha、`brcmfx-country=#a`、关闭蓝牙、官方 Clean Native Setup（后者还导致无法引导）。5G 可见性应优先从路由器侧调整信道，不要按第 2 节旧建议切 alpha 或加 `-sbcmawdlcc` / `-sbcmdma` 盲目试参，详见 `docs/SimpleBCM-Validation.md`。
- **不要照搬官方 Clean Native Setup**：移除 `AirPortBrcmNIC_Injector` 后本机无法引导，`AirportBrcmFixup` 栈与 `brcmfx-country=US` 必须保留。
- **启用前必须先撤销 OCLP-Mod root patch**（历史约束，2026-11-28 已完成）：残留的降版 Skywalk 会与本方案冲突。不要在有补丁痕迹的系统卷上直接换 EFI。

## 7. 后续阶段

**已完成（2026-11-28）**：本方案已合并到 `main`（fast-forward，`c3f4122`）并推送，1TB 主系统盘正式启用，重启实机验证通过；README 的无线方案与 `alcid` 状态已同步，`docs/SimpleBCM.md` 状态已更新。

仍可单独评估的优化（避免与无线改动混在一起导致问题难以定位）：

1. `csr-active-config` 从 `ff0f0000` 收回 `00000000`，恢复完整 SIP —— 注意本方案仍需注入第三方 kext，改动前必须先验证 AuxKC 能否正常加载，不要盲目改；
2. `Kernel → Quirks → DisableIoMapper` 从 `true` 改回 `false`，恢复 AppleVTD / IOMMU；
3. 清理仓库中已禁用的旧 kext 文件（当前有意保留以便回退）；
4. 在根目录 README 补充各 EFI 分区的回滚方法说明。

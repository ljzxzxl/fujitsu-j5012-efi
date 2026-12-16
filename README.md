<h1 align="center">富士通 CELSIUS J5012 黑苹果引导 (macOS 15/26)</h1>

<p align="center">
  <strong>基于 Intel 13代 Core i5-13500 + 双 AMD 独显的完美“白苹果级”黑苹果工作站</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-Tahoe%2026-red.svg" alt="macOS 26">
  <img src="https://img.shields.io/badge/macOS-Sequoia%2015-orange.svg" alt="macOS 15">
  <img src="https://img.shields.io/badge/macOS-Ventura%2013-blue.svg" alt="macOS 13">
  <img src="https://img.shields.io/badge/OpenCore-1.0.x-green.svg" alt="OpenCore Version">
  <img src="https://img.shields.io/badge/Fujitsu-Celsius%20J5012-orange.svg" alt="Celsius">
  <img src="https://img.shields.io/badge/SMBIOS-MacPro7,1-success.svg" alt="SMBIOS">
</p>

<p align="center">
  <a href="README.md">🇨🇳 中文</a> | <a href="README_en.md">🇺🇸 English</a>
</p>

---

## � 项目简介

本项目提供富士通 CELSIUS J5012 工作站运行 macOS 的完整 OpenCore 引导配置（当前底层使用的核心引导版本为 **OpenCore v1.0.x**）。
针对这台**5盘位、双显卡、多网卡**的极客级硬件堆料，我们进行了最底层的驱动重构与优化。目前已完美支持最新的 **macOS 26 (Tahoe)** 和 **macOS 15 (Sequoia)**，同时向下兼容 macOS 13 (Ventura)。系统运行极度稳定，不仅实现了双显卡满血渲染，还攻克了 13代主板在原生 macOS 15+ 上的 SATA 死锁难题。

## �💻 硬件配置 (Hardware Specifications)

| 硬件组件 | 详细型号信息 | 状态 / 备注 |
| :--- | :--- | :--- |
| **处理器 (CPU)** | 13th Gen Intel Core i5-13500 (14核 6P+8E) | ✅ XCPM 睿频完美，已屏蔽无解的 UHD 770 核显 |
| **内存 (RAM)** | 64 GB DDR4 3200 MHz | ✅ 正常识别并全速运行 |
| **主显卡 (GPU 1)** | AMD Radeon RX 5700 XT (8GB) | ✅ Oculink 外接，主机侧链路 **Gen4 x4**（卡内 switch 下游 x16），Metal 3 支持，硬件编解码全开 |
| **副显卡 (GPU 2)** | AMD Radeon RX 550 (4GB) 蓝宝石 | ✅ 机箱内置 Slot-1，走 CPU PEG1 口 **Gen3 x8**，Metal 2 支持，双卡共存无冲突 |
| **有线网络** | Intel I219-V + 扩展 Intel 82576 NS | ✅ 双千兆/多网口原生驱动 |
| **无线/蓝牙** | 博通 BCM43xx (DW1820A / 类似型号) | ✅ WiFi 5G 与蓝牙控制器工作正常（SimpleBCM 1.2.1，**免 OCLP root patch**）；❌ **AirDrop 不可用**，见「不工作 / 存在缺陷」一节 |
| **固态 (NVMe)** | Samsung 970 EVO Plus 1TB & 500GB | ✅ x4 满速，双盘双系统；`NVMeFix.kext` 1.1.4 已启用并加载（NVMe 电源管理） |
| **固态/光驱 (SATA)**| 512GB SSD + 860 EVO 250G + HL-DT-ST 光驱 | ✅ **原生 SATA 通道满血复活**，无 PCI/USB 死锁 |
| **声卡 / 音量** | 板载 ALC897 + AMD HDMI/DP 数字输出 | ✅ **板载输入/输出已恢复**（`SimpleHDA.kext` 1.0.3 内存注入原版 AppleHDA，`layout-id=7`）：内建麦克风 / 内建线路输入 / 内建扬声器均可用；HDMI/DP 输出由 `DisplayAudio.kext` v0.0.10 提供原生音量/静音控件，仍为默认输出 |
| **外接屏亮度** | DDC/CI (VCP `0x10`) | ✅ `DisplayBrightness.kext` v0.0.45：4K 主屏可用原生亮度滑块；副卡 1600×900 改装屏不回应 DDC/CI，驱动自动跳过 |

> **💡 双显卡特别说明：** 本机的两张独立显卡中，一张为机箱内置，另一张则是通过主板 PCIe 槽转接 Oculink 接口接入的外接显卡坞（eGPU）实现的，双卡在 macOS 下完美协同工作。

## 🌟 功能兼容性与核心优化

本 EFI 绝非简单的“拼凑版”，在底层驱动和逻辑上进行了“去黑苹果化”的深度调优：

### 工作正常 (Working Perfectly)
- ✅ **双显卡协同架构**：主卡(RX5700XT)负责高负载渲染，副卡(RX550)负责多屏亮机，各自拥有独立的音频通道标签 (`onboard-1` & `onboard-2`)。
- ✅ **HDMI/DP 原生音量控制**：`DisplayAudio.kext` v0.0.10（Lilu 插件）为没有硬件音量的数字输出注册左/右声道音量与静音控件，系统音量滑块、音量键、控制中心均可调；只衰减 Mac 发出的音频流，不改动显示器硬件音量。其驱动 profile 与 `AppleGFXHDA` 二进制绑定，macOS 升级后需重新确认；`-daoff` 可临时禁用。
- ✅ **板载 ALC897 音频（2026-12-16 恢复）**：macOS 26 (Tahoe) 已移除 `/S/L/E/AppleHDA.kext`，AppleALC 无补丁对象。`SimpleHDA.kext` 1.0.3（`cn.laobamac.SimpleHDA`，`MinKernel=25.0.0`）经 Lilu 内存注入原版 AppleHDA，实测 `SimpleHDABackend=native`、`EnginesPublished=4`，**内建麦克风 / 内建线路输入 / 内建扬声器全部可用**。走 SimpleHDA 自带 `HDAConfigDefault`（`layout-id=7` / `alc-layout-id=0x62`），**不是 `alcid=98` 生效**；AppleALC 1.9.9 保留给旧系统。增删该 kext 会触发 AuxKC 重建，需重启（可能二次）才生效。
- ✅ **外接显示器原生亮度控制**：`DisplayBrightness.kext` v0.0.45（Lilu 插件）通过 DDC/CI 的 VCP `0x10` 发布系统原生 `brightness` 参数，亮度滑块可真实写入显示器硬件并回读校验。RX 5700 XT 上的 4K 通用驱动板已实机验证（16 → 40 → 16 可逆写入、`verified-readback`）；RX 550 上的 1600×900 DP 改装板始终不回应 DDC/CI（`kIOReturnIOError`），驱动不会给它发布控件，也不影响另一台屏。排查时先确认驱动板 OSD 里的 DDC/CI 开关；`-dbgetonly` 只读探测、`-dboff` 单启动禁用。
- ✅ **无核显完美硬件解码**：机型绑定 `MacPro7,1`，成功将所有视频硬件解码/编码任务（UVD/VCE）强制分配给 AMD 独立显卡，彻底解决核显无解导致的视频软件闪退问题。
- ✅ **SATA 接口满血复活 (macOS 15/26)**：解锁了 `CtlnaAHCIPort` 的内核版本限制，并安全移除了对 `AppleAHCIPort` 的 Block 拦截，完美挂载双 SATA 固态及光驱。
- ✅ **Intel vPro 技术完美兼容**：黑苹果系统的运行与本机支持的 Intel vPro 硬件级管理技术完全不冲突，vPro 的远程管理、KVM 等功能均可正常使用。
- ✅ **电源策略**：系统休眠已全面禁用（`sleep` / `disksleep` / `hibernatemode` / `standby` / `powernap` / `proximitywake` / `womp` 均为 0），仅保留 `displaysleep 10` 让显示器 10 分钟后关闭；`tcpkeepalive` 保持系统默认的 1。目的是规避长时间睡眠死机，不再依赖休眠稳定性。
- ℹ️ **启动卡码 / 显示器无输出的真因（2026-12-06 定位）**：`Kernel->Quirks->SetApfsTrimTimeout=-1` 作为历史优化项保留，但实机日志（`*gpuRestart`、`WindowServer_*_userspace_watchdog_timeout.spin`、`shutdown_stall`、`Kernel-*.panic`）证明，卡码与黑屏源于 RX 5700 XT (Navi10) 反复 `GPU Reset`（`AMDRadeonX6000` / SDMA0）→ framebuffer 全 `IOFB0Hz=Yes`、0 EDID → WindowServer 看门狗死机 → 关机 stall → SMC watchdog panic；**与 NVMe 初始化、EFI/kext、线缆、显示器电源均无关，换 SN850X 也解决不了**。正确处置是关机后显卡坞/整机彻底断电 15–30 秒再冷启，不要用热 `reboot`。
- ✅ **苹果生态**：iCloud、App Store、随航等正常；隔空投送 (AirDrop) 除外，见下节。

### 不工作 / 存在缺陷 (Not Working / Flaws)
- ⚠️ **长时间睡眠死机 (Sleep Death，已规避)**：历史上长时间休眠必然睡死（唤醒黑屏或直接重启）。现已通过 `pmset` 把系统/磁盘休眠全部关掉（见上节），仅保留显示器休眠；**不要重新启用系统休眠**。这是规避而非修复，根因未根治。
- ❌ Intel UHD Graphics 770 核显（自 Intel 11代起，macOS 彻底失去对核显的支持，必须搭配免驱独显）。
- ❌ **隔空投送 (AirDrop)**：macOS 26.7.3 (Tahoe) 下 `bluetoothd` 的 LE 广播子系统拒绝广播更新（`Stack is not started`），iPhone 搜不到本机、Mac → iPhone 传输也失败。已排除 WiFi / AWDL / SimpleBCM（`wdutil` 显示 AWDL 双向收发正常）；`-btlfxboardid` 让蓝牙 Transport 从 UART 变为 USB、恢复扫描，但不解决广播问题。Handoff / 通用剪贴板等 BLE 相关功能未单独验证。上游 SimpleBCM issue #18 判为 Bluetooth-side problems，当前无已验证的纯软件完修方案：要么回退 OCLP-Mod（会破坏密封卷、导致系统升级失效），要么换用支持多重 BLE 广播的原装无线网卡。

## 📸 屏幕截图 (Screenshots)

![Image 1](images/jietu-1782827213067.jpg)
![Image 2](images/jietu-1782827259060.jpg)
![Image 3](images/jietu-1782827282059.jpg)
![Image 4](images/jietu-1782827289975.jpg)
![Image 5](images/jietu-1782827298817.jpg)
![Image 6](images/jietu-1782827309112.jpg)
![Image 7](images/jietu-1782827316836.jpg)
![Image 8](images/jietu-1782827327129.jpg)
![Image 9](images/jietu-1782827340046.jpg)
![Image 10](images/jietu-1782827355515.jpg)
![Image 11](images/jietu-1782827380829.jpg)

## ⚙️ 富士通 BIOS 设置指南 (BIOS Settings)

> **💡 说明：** 富士通作为品牌整机，其 BIOS 开放给用户修改的选项极少。以下仅为您在有限的选项中能修改的**参考建议**。如果您的 BIOS 中找不到某些选项，保持默认即可。

在使用此 EFI 引导之前，请务必开机按 **F2** 进入 BIOS 进行如下配置：

**必须关闭 (Disable / Disabled)：**
- Security -> **Secure Boot** (安全启动)
- Security -> **Intel SGX**
- Advanced -> System Agent (SA) Configuration -> **VT-d** (如果未启用 DisableIoMapper)
- Boot -> **Legacy Boot** (必须纯 UEFI)
- Fast Boot / CSM

**必须开启 (Enable / Enabled)：**
- Advanced -> CPU Configuration -> **Intel Virtualization Technology (VT-x)**
- Advanced -> Devices -> **USB Configuration (所有端口)**
- Advanced -> Devices -> **XHCI Hand-off**
- OS type: Windows 8.1/10 UEFI Mode
- SATA Mode: **AHCI** (极度重要)
- Above 4G decoding (大于4G地址空间解码)

## ⚠️ 故障排除与注意事项 (Troubleshooting & Notes)

1. **安全设置与冷启动：** 
   当前 `main` 使用 SimpleBCM 从 EFI 注入第三方驱动，**系统卷未打 root patch、仍保持 `Sealed: Yes`**。为让这些 kext 正常加载，config 保留了降低安全等级的设置：`csr-active-config=ff0f0000`（关闭 SIP / Authenticated Root）、`SecureBootModel=Disabled`，以及 boot-args 中的 `-applekeystore=disabled`、`-lilubetaall`。这些是 EFI 注入方案自身的配置，**不是 OCLP 补丁残留**。若开机卡码或显示器全无输出，先查 `/Library/Logs/DiagnosticReports/*gpuRestart` 有没有新的 `GPU Reset` 报告；有就直接关机、显卡坞与整机彻底断电 15–30 秒再冷启，**不要用热 `reboot`，也不要为此改 EFI 或清 NVRAM**（详见下节第 3 条）。
2. **隔空投送 (AirDrop) 搜不到：**
   这是当前配置的**已知限制**，不是设置问题，详见上节「不工作 / 存在缺陷」。故障在 Tahoe `bluetoothd` 的 LE 广播子系统，与「仅限联系人 / 所有人」开关和 `sharingd` 哈希池无关；重置 `AirDropRandomHashUUIDKey` 或 `killall sharingd` 均已实测无效，**也不要为此回滚 WiFi kext**（`brcmfx-country=US` 必须保留，改成 CN 会导致 5G 消失）。可用的判据：`wdutil info` 看 AWDL 状态（当前双向收发正常），`system_profiler SPBluetoothDataType` 应显示 `Transport: USB`（依赖 boot-args 中的 `-btlfxboardid`）。
3. **NVRAM 重置（一般不需要）：**
   `config.plist` 的 `NVRAM->Delete` 已包含 `boot-args`、`csr-active-config` 等变量且 `WriteFlash=True`，OpenCore 每次启动都会先删再按 config 写回。因此**修改 boot-args 或 config.plist 后只需重启**，再用 `sysctl -n kern.bootargs` 验证即可，不必在 OC 菜单手动执行 `Reset NVRAM`。该操作只在排查「不干净关机后残留的异常 NVRAM 变量」时偶尔使用；清完 OC 仍会按 config 重新写回，不会丢失引导配置。
4. **三星 NVMe 固态硬盘：**
   当前使用两根三星 970 EVO Plus。`NVMeFix.kext` 1.1.3 已在 `Kernel->Add[30]` 启用（`kmutil showloaded` 可见 `org.acidanthera.NVMeFix (1.1.3)`），用于 NVMe 电源管理，**无需再添加**。两盘 SMART 正常、无 NVMe I/O 错误；启动卡码与 NVMe 无关，换 SN850X 不能解决（真因见上节）。

## 🔄 更新日志 (Changelog)

### v2.0 (2026年6月30日)
- **SATA 修复**: 解锁原生 SATA 驱动限制，在 macOS 26 (Tahoe) 下完美识别双 SATA 固态及光驱。
- **冷启动优化**: 将 APFS Trim 超时 (`SetApfsTrimTimeout`) 强制设为 `-1`，优化冷启动速度与稳定性。
- **架构升级**: 确认 RX 5700 XT + RX 550 双显卡混合渲染阵列稳定运行。

### v1.x (2026年6月28日及之前)
- **系统适配**: macOS 26 (Tahoe) / macOS 15 (Sequoia) 初步适配支持。
- **网络修复**: 加入 `IOSkywalkFamily` 与 `AMFIPass` 组合，复活博通网卡。
- **基础框架**: 基于 OpenCore 提供 Ventura 13.x 到最新版 macOS 的兼容方案。

## 👏 致谢 (Credits)

- [Acidanthera](https://github.com/acidanthera) 团队提供卓越的 OpenCore 引导器与各类核心 Kexts。
- 黑苹果社区（Dortania 等）提供的详尽安装指南与排错思路。

---

*免责声明：本项目仅用于技术研究和学习目的。因硬件体质差异，任何人直接套用本配置所导致的数据丢失或硬件损坏，请自行承担后果。请确保您的 macOS 使用符合 Apple 的许可协议。*
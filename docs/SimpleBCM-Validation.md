# SimpleBCM 实机验证记录（500GB 盘全新安装）

记录日期：2026-11-16。本文档来源为验证盘 EFI 分区上留下的调试日志
（`EFI/.workbuddy/memory/2026-11-16.md`）与 2026-11-16 23:34 的分区逐字节比对结果。

## 1. 结论摘要

- 验证环境：500GB Samsung SSD 970 EVO Plus 上的 `970EVO` 卷，**全新安装** macOS
  26.7.3 (25G342)；无线卡 DW1820A / BCM4350 `14e4:43a3`。
- **最终生效的 EFI 与本分支 `f4c6cd3` 逐字节完全一致**：`BOOT/` + `OC/` 共
  140 个文件，无新增、无缺失、无内容差异，包含 `OC/config.plist`（42959 B）
  与 `SimpleBCM.kext/Contents/MacOS/SimpleBCM`。
- 调试期间在 EFI 上试过的所有变体都已还原，最终回到分支基线。用户确认
  WiFi 相关问题已解决；**解决点不在 EFI 文件内**，因此没有配置变更需要同步。
- 本分支仍**不合并 `main`**；`main` 保持已验证可用的 OCLP-Mod 方案。

## 2. 两份 EFI 的识别（本机长期坑）

两块 EFI 分区**卷名同为 `EFI`，`VolumeUUID` 也同为 `0E239BC6-F960-3107-89CF-1C97F78BB46B`**；
磁盘编号每次重启会互换（本次 `disk1s1` 是 500GB 盘，上次记录里是 `disk0s1`）。
**只能用 GPT DiskUUID 或父盘容量定位，不能用 disk 编号或卷名。**

| GPT DiskUUID | 物理盘 | 用途 | 无线方案 |
| --- | --- | --- | --- |
| `637D2720-8B4A-4AE8-8FC2-B5E1D7FDF527` | 500.1 GB 970 EVO Plus | 验证盘，本次对比对象 | SimpleBCM |
| `64C93832-DA29-4BB5-BED2-E7C41E14A1F5` | 1000.2 GB 970 EVO Plus | 主系统盘 | OCLP-Mod 现代无线 |

**引导源判据（可复用）**：`nvram boot-args` 含 `-amfipassbeta`，且 `kextstat`
有 AMFIPass / IO80211FamilyLegacy / `com.apple.driver.AirPort.BrcmNIC`、无
SimpleBCM ⇒ 由 1TB 盘 EFI 引导（OCLP-Mod）；反之由 500GB 盘 EFI 引导（SimpleBCM）。
2026-11-16 23:34 复核时，运行中的是从 1TB 盘 EFI 引导的 OCLP-Mod 方案，
系统卷仍在 500GB 盘 —— 两者可以不同源。

顺带确认：1TB 盘 EFI 的 `config.plist` 与 `main` 分支结构 `IDENTICAL`、字节不同，
这是仓库坚持「基于原 XML 排版做文本级最小编辑」导致的已知排版差异，不是配置变更。

## 3. 调试过程与已被证伪的路径

| 尝试 | 实测结果 | 结论 |
| --- | --- | --- |
| `brcmfx-country=US` → `#a`（worldwide） | 系统显示 `Country Code=#a`、`Locale=Unknown`、Supported Channels 覆盖 36–165；CoreWLAN 主动扫描 7 个 AP 仍全为 2.4GHz，`IO80211Band=2.4 GHz` | 国家码路线证伪；Fixup 只改 IO80211 显示属性，改不动固件 country/CLM |
| 升级 `SimpleBCM` v1.2.1-alpha（含 CN 修订 24/29/37/40/204/206/245/280 在 ch36/40/44/48 的 80MHz 功率记录修复） | IORegistry 确认 `RadioPolicyStatus=CN80Center42`、`RadioPolicyRuleCount=8`、`RadioPolicyVersion=1.2.1`，CLM 补丁确实生效；但 5G 仍 0 个 | **CLM 功率表假设证伪**；本机 26.7.3 换 alpha 无效，不要作为备选方案 |
| 关闭蓝牙（BTC 共存假设） | 用户手动关蓝牙后主动扫描 `scanCount 12`、`5G=0` | 共存假设证伪 |
| Tahoe 多网络扫描 ABI 假设 | 上游修复 `2458daa "Fix Tahoe multi-network scan request ABI conversion"` 是 `70043e7`（v1.2.1-alpha）的祖先，当前版本已包含 | 证伪；且 main 分支最新仍是 `70043e7`，没有更新的可升级版本 |
| 官方 Clean Native Setup：移除 `AirportBrcmFixup` + 两个 Injector + `brcmfx-country` | **重启后 500GB 盘 EFI 无法引导**，需借 1TB 盘 EFI 进系统 | **本机 `AirPortBrcmNIC_Injector` 是必需件，官方 Clean Setup 不适用**；现场另存 `config.plist.bak-20261116-2245-CLEAN-FAILED` 后已还原 |
| 仅在 EFI 层切回 OCLP-Mod 配置 | 被用户纠正后立即撤销 | 500GB 盘系统卷**未打 root patch**，纯 EFI 切换无法复刻 1TB 盘的系统卷补丁 / kernel collection；切方案必须同时考虑系统卷状态 |

运行时观察（更正「驱动压根不扫描」的早期判断）：SimpleBCM 节点
`Status=StartedAwaitingHardware`、`DriverAvailabilityEvents=0`、
`DriverAvailabilityReplays` 持续增长、`CommandErrors` 持续增长，但
`ScanDoneEvents=41` / `ScanRecords=719` / `DroppedEvents=0` /
`EmbeddedModulesStarted=Yes` / `NativeABIValidated=Yes` ——
扫描请求与结果都在流转，只是结果里没有 5G 记录。

## 4. 最终有效配置（= 本分支基线）

- `SimpleBCM.kext` **v1.2.0 RELEASE**，二进制 SHA256
  `08ecab974903a33b6376bb2236c4a47f2e67341ca94d21122530499e150ac929`（与官方 manifest 一致）
- `boot-args` 保留 `brcmfx-country=US` 与 `-lilubetaall`，**无** `-amfipassbeta`
- `Kernel → Add` 30 项 / 启用 26 项：`IOSkywalkFamily`、`IO80211FamilyLegacy`、
  其 `AirPortBrcmNIC` 插件、`AMFIPass` 四项禁用；`AirportBrcmFixup` 与两个
  Injector 全部启用；`SimpleBCM` 启用（顺序 Lilu → Fixup → SimpleBCM → Injector）
- `Kernel → Block` 两条（`IOSkywalkFamily`、`IOAHCISerialATAPI`）均禁用
- 蓝牙三件套 `BrcmPatchRAM3` / `BrcmFirmwareData` / `BlueToolFixup` 保留
- `plutil -lint` 通过；启用项引用文件 `MISSING: NONE`

## 5. 由本次验证得出的项目修订

1. `docs/SimpleBCM.md` 中「Tahoe 速率问题可切 v1.2.1-alpha / `-sbcmawdlcc`」
   的建议**不适用于本机**：alpha 已实测无效，已在对应文档更正。
2. 「Clean Native Setup 移除 Fixup 栈」在本机会导致无法引导；
   `AirPortBrcmNIC_Injector` 必须保留，`brcmfx-country=US` 必须保留。
3. 5G 可见性问题不能靠 EFI 侧国家码或驱动版本解决。本机小米路由器
   Redmi AX6/AX3000 处于 Mesh 模式，5G 锁定 ch44 / 80MHz 且不允许选
   DFS / 149–165；应优先从路由器侧调整信道。
4. 官方 README 中「Fixup 与 Injector 均为可选件」的表述**不适用于本机**，
   不要照搬 Clean Native Setup。

## 6. EFI 分区上的运行时产物（未纳入仓库，也不应纳入）

- `EFI/SimpleBCM-v1.2.0-BACKUP/`、`EFI/SimpleBCM-v1.2.1-alpha-BACKUP/`：两版 kext 回退素材
- `EFI/OC/config.plist.bak-20261116-*`：5 份调试备份（US / `#a` / alpha / Clean-FAILED / fixup）
- `EFI/.workbuddy/memory/2026-11-16.md`：调试日志（本文档来源）
- 分区根目录 `opencore-*.txt`（**UTC 命名**）、`._*`（FAT32 AppleDouble）、
  `.Trashes` / `.fseventsd` / `.Spotlight-V100`

这些都不参与引导。仓库只保留可引导的 `BOOT/` + `OC/` 与文档。

## 7. 回退

- 回到本次验证基线：EFI 侧 `cp -p OC/config.plist.bak-20261116-2157 OC/config.plist`，
  并把 `Kexts/SimpleBCM.kext` 换成 `EFI/SimpleBCM-v1.2.0-BACKUP/`；
  这与本分支 `f4c6cd3` 完全等价。
- 回到 OCLP-Mod 方案：BIOS 选 1TB 盘引导（其系统卷已打 root patch），
  或直接把 `main` 分支 EFI 写到验证盘。**注意系统卷补丁必须与方案配套**。

<h1 align="center">Fujitsu CELSIUS J5012 Hackintosh (macOS 15/26)</h1>

<p align="center">
  <strong>A Perfect "Mac-like" Hackintosh Workstation based on Intel 13th Gen Core i5-13500 + Dual AMD GPUs</strong>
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

## 📖 Project Introduction

This project provides a complete OpenCore boot configuration for running macOS on the Fujitsu CELSIUS J5012 workstation (the underlying bootloader currently used is **OpenCore v1.0.x**).
Targeting this **5-bay, dual-GPU, multi-NIC** geek-level hardware beast, we have completely refactored and optimized the low-level drivers. It currently fully supports the latest **macOS 26 (Tahoe)** and **macOS 15 (Sequoia)**, while remaining backward compatible with macOS 13 (Ventura). The system runs extremely stably, not only achieving full-blooded dual-GPU rendering but also solving the SATA deadlock issue on 13th-gen motherboards running native macOS 15+.

## 💻 Hardware Specifications

| Component | Detailed Model Info | Status / Notes |
| :--- | :--- | :--- |
| **Processor (CPU)** | 13th Gen Intel Core i5-13500 (14 Cores 6P+8E) | ✅ XCPM Turbo Boost works perfectly, unsupported UHD 770 iGPU disabled |
| **Memory (RAM)** | 64 GB DDR4 3200 MHz | ✅ Recognized normally and running at full speed |
| **Main GPU (GPU 1)** | AMD Radeon RX 5700 XT (8GB) | ✅ External via Oculink, host-side link **Gen4 x4** (x16 downstream of the card's internal switch), Metal 3 supported, full hardware encoding/decoding |
| **Secondary GPU (GPU 2)** | AMD Radeon RX 550 (4GB) Sapphire | ✅ Internal Slot-1 on the CPU PEG1 port, **Gen3 x8**, Metal 2 supported, dual GPUs coexist without conflicts |
| **Wired Network** | Intel I219-V + Expansion Intel 82576 NS | ✅ Dual Gigabit/Multi-port native drivers |
| **Wireless/Bluetooth** | Broadcom BCM43xx (DW1820A / Similar Models) | ✅ Wi-Fi 5 GHz and the Bluetooth controller work (SimpleBCM 1.2.1, **no OCLP root patch**); ❌ **AirDrop does not work** — see "Not Working / Flaws" |
| **Storage (NVMe)** | Samsung 970 EVO Plus 1TB & 500GB | ✅ Full x4 speed, dual drives/OS; `NVMeFix.kext` 1.1.4 is enabled and loaded (NVMe power management) |
| **Storage/Optical (SATA)**| 512GB SSD + 860 EVO 250G + HL-DT-ST DVD Drive | ✅ **Native SATA ports fully working**, no PCI/USB deadlocks |
| **Audio / Volume** | Onboard ALC897 + AMD HDMI/DP digital output | ✅ **Onboard input/output restored** (`SimpleHDA.kext` 1.0.3 injects the original AppleHDA into memory, `layout-id=7`): built-in microphone / line-in / built-in speakers all available; HDMI/DP output keeps native volume/mute controls via `DisplayAudio.kext` v0.0.10 and remains the default output |
| **External Display Brightness** | DDC/CI (VCP `0x10`) | ✅ `DisplayBrightness.kext` v0.0.45: native brightness slider on the 4K main display; the 1600x900 modded panel on the secondary card never answers DDC/CI and is skipped |

> **💡 Dual-GPU Special Note:** In this machine's dual-GPU architecture, one graphics card is installed internally in the chassis, while the other is an external GPU (eGPU) connected via a motherboard PCIe-to-Oculink adapter. Both cards work together perfectly under macOS.

## 🌟 Compatibility & Core Optimizations

This EFI is not a simple "patchwork"; deep "de-Hackintoshing" tuning has been applied to underlying drivers and logic:

### Working Perfectly
- ✅ **Dual-GPU Collaborative Architecture**: The primary card (RX 5700 XT) handles heavy rendering, while the secondary card (RX 550) handles multi-monitor display, each with independent audio channel labels (`onboard-1` & `onboard-2`).
- ✅ **Native Volume Control for HDMI/DP**: `DisplayAudio.kext` v0.0.10 (a Lilu plug-in) registers left/right volume and mute controls for digital outputs that have no hardware volume. The system volume slider, volume keys and Control Center all work; it attenuates the audio stream sent by the Mac and does not change the monitor's hardware volume. Its driver profile is tied to the `AppleGFXHDA` binary, so re-verify after a macOS update; `-daoff` disables it for one boot.
- ✅ **Onboard ALC897 audio (restored 2026-12-16)**: macOS 26 (Tahoe) no longer ships `/S/L/E/AppleHDA.kext`, so AppleALC has no patch target. `SimpleHDA.kext` 1.0.3 (`cn.laobamac.SimpleHDA`, `MinKernel=25.0.0`) injects the original AppleHDA into memory via Lilu; verified `SimpleHDABackend=native`, `EnginesPublished=4`, with **built-in microphone / line-in / built-in speakers all available**. It uses SimpleHDA's own `HDAConfigDefault` (`layout-id=7` / `alc-layout-id=0x62`) — **`alcid=98` is not what takes effect**; AppleALC 1.9.9 is kept for older systems. Adding/removing this kext triggers an AuxKC rebuild, so a reboot (sometimes two) is required.
- ✅ **Native Brightness Control for External Displays**: `DisplayBrightness.kext` v0.0.45 (a Lilu plug-in) publishes a native `brightness` parameter via DDC/CI VCP `0x10`, so the slider can actually write to the monitor hardware with read-back verification. Verified on the 4K generic driver board attached to the RX 5700 XT (reversible 16 → 40 → 16 writes, `verified-readback`); the 1600x900 DP-modded panel on the RX 550 never answers DDC/CI (`kIOReturnIOError`), so no control is published for it and the other display is unaffected. Check the DDC/CI switch in the panel OSD first; `-dbgetonly` runs a read-only probe and `-dboff` disables the driver for one boot.
- ✅ **Perfect Hardware Decoding without iGPU**: SMBIOS bound to `MacPro7,1`, successfully forcing all video hardware decoding/encoding tasks (UVD/VCE) to the AMD dedicated GPUs, completely solving software crashes caused by unsupported iGPUs.
- ✅ **SATA Interface Revived (macOS 15/26)**: Unlocked the kernel version limitation of `CtlnaAHCIPort` and safely removed the block interception on `AppleAHCIPort`, perfectly mounting dual SATA SSDs and the optical drive.
- ✅ **Intel vPro Technology Perfect Compatibility**: Running the Hackintosh system does not conflict with the native Intel vPro hardware-level management technology. Features like remote management and KVM via vPro work perfectly.
- ✅ **Power Management**: System sleep is fully disabled (`sleep` / `disksleep` / `hibernatemode` / `standby` / `powernap` / `proximitywake` / `womp` all 0); only `displaysleep 10` is kept so the monitors turn off after 10 minutes. `tcpkeepalive` stays at its default of 1. This avoids long-term sleep death rather than relying on sleep stability.
- ℹ️ **Root cause of boot hangs / no display output (identified 2026-12-06)**: `Kernel->Quirks->SetApfsTrimTimeout=-1` is kept as a historical tweak, but on-machine logs (`*gpuRestart`, `WindowServer_*_userspace_watchdog_timeout.spin`, `shutdown_stall`, `Kernel-*.panic`) show that hangs and black screens come from repeated `GPU Reset` on the RX 5700 XT (Navi10) (`AMDRadeonX6000` / SDMA0) → all framebuffers stuck at `IOFB0Hz=Yes` with 0 EDID → WindowServer watchdog hang → shutdown stall → SMC watchdog panic. **It is unrelated to NVMe init, EFI/kexts, cables or monitor power; swapping in an SN850X will not fix it.** The working remedy is to shut down, fully power off the eGPU enclosure / machine for 15–30 s, then cold boot — do not use a warm `reboot`.
- ✅ **Apple Ecosystem**: iCloud, App Store, Sidecar, etc. work normally; AirDrop is the exception, see next section.

### Not Working / Flaws
- ⚠️ **Long-term Sleep Death (worked around)**: Long sleep sessions historically ended in sleep death (black screen on wake or a direct reboot). System and disk sleep have now been disabled via `pmset` (see above), with only display sleep kept; **do not re-enable system sleep**. This is a workaround, not a fix — the underlying cause remains.
- ❌ Intel UHD Graphics 770 (Since Intel 11th Gen, macOS completely dropped support for iGPUs; a natively supported dGPU is mandatory).
- ❌ **AirDrop**: On macOS 26.7.3 (Tahoe), `bluetoothd`'s LE advertising subsystem drops every advertising update (`Stack is not started`), so an iPhone cannot discover this Mac and Mac → iPhone transfers fail. Wi-Fi / AWDL / SimpleBCM have been ruled out (`wdutil` shows bidirectional AWDL traffic). `-btlfxboardid` switches the Bluetooth transport from UART to USB and restores scanning, but does not fix advertising. Handoff / Universal Clipboard and other BLE-dependent features were not separately verified. Upstream SimpleBCM issue #18 classifies this as a Bluetooth-side problem; there is no verified software-only fix — either revert to OCLP-Mod (breaks the sealed system volume and system updates) or replace the card with an original controller that supports multiple BLE advertising sets.

## 📸 Screenshots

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

## ⚙️ Fujitsu BIOS Settings

> **💡 Note:** As a pre-built OEM machine, Fujitsu's BIOS offers very few user-modifiable options. The following are only **recommendations** for the limited options you can change. If you cannot find certain options in your BIOS, simply keep them at default.

Before booting with this EFI, please press **F2** at startup to enter the BIOS and configure the following:

**Must be Disabled:**
- Security -> **Secure Boot**
- Security -> **Intel SGX**
- Advanced -> System Agent (SA) Configuration -> **VT-d** (if DisableIoMapper is not enabled)
- Boot -> **Legacy Boot** (Must be pure UEFI)
- Fast Boot / CSM

**Must be Enabled:**
- Advanced -> CPU Configuration -> **Intel Virtualization Technology (VT-x)**
- Advanced -> Devices -> **USB Configuration (All ports)**
- Advanced -> Devices -> **XHCI Hand-off**
- OS type: Windows 8.1/10 UEFI Mode
- SATA Mode: **AHCI** (Extremely important)
- Above 4G decoding

## ⚠️ Troubleshooting & Notes

1. **Security Settings & Cold Boot:** 
   The current `main` config uses SimpleBCM to inject third-party kexts from the EFI. **No root patch is applied to the system volume — it remains `Sealed: Yes`.** To let those kexts load, the config keeps a reduced security posture: `csr-active-config=ff0f0000` (SIP / Authenticated Root disabled), `SecureBootModel=Disabled`, plus `-applekeystore=disabled` and `-lilubetaall` in boot-args. These are EFI-injection settings, **not OCLP patch leftovers**. If the machine hangs at boot or no display is enumerated, first check `/Library/Logs/DiagnosticReports/*gpuRestart` for fresh `GPU Reset` reports; if present, shut down and fully power off the eGPU enclosure / machine for 15–30 s before a cold boot. **Avoid a warm `reboot`, and do not change the EFI or clear NVRAM for this** (see item 3 below).
2. **AirDrop Not Found:**
   This is a **known limitation** of the current setup, not a settings problem — see "Not Working / Flaws" above. The failure is in Tahoe's `bluetoothd` LE advertising subsystem; it is unrelated to the "Contacts Only / Everyone" switch and to the `sharingd` hash pool. Resetting `AirDropRandomHashUUIDKey` or running `killall sharingd` was verified ineffective, and **do not roll back the Wi-Fi kexts for this** (`brcmfx-country=US` must stay; CN makes 5 GHz disappear). Useful checks: `wdutil info` for AWDL (currently healthy in both directions), and `system_profiler SPBluetoothDataType`, which should report `Transport: USB` (requires `-btlfxboardid` in boot-args).
3. **NVRAM Reset (usually unnecessary):**
   `NVRAM->Delete` in `config.plist` already covers `boot-args`, `csr-active-config` and other variables, with `WriteFlash=True`, so OpenCore deletes and rewrites them from the config at every boot. **After changing boot-args or config.plist, a reboot is enough** — verify with `sysctl -n kern.bootargs`; there is no need to run `Reset NVRAM` from the OC menu. Keep that only for the rare case of stale NVRAM variables after an unclean shutdown; OpenCore will still rewrite the config values afterwards, so the boot configuration is not lost.
4. **Samsung NVMe SSDs:**
   Two Samsung 970 EVO Plus drives are used. `NVMeFix.kext` 1.1.3 is already enabled at `Kernel->Add[30]` (visible as `org.acidanthera.NVMeFix (1.1.3)` in `kmutil showloaded`) for NVMe power management, so **there is nothing to add**. Both drives have clean SMART data and no NVMe I/O errors; boot hangs are unrelated to NVMe, and an SN850X will not fix them (see the root cause above).

## 🔄 Changelog

### v2.0 (June 30, 2026)
- **SATA Fix**: Unlocked native SATA driver limitations, perfectly recognizing dual SATA SSDs and the optical drive in macOS 26 (Tahoe).
- **Cold Boot Optimization**: Forced APFS Trim timeout (`SetApfsTrimTimeout`) to `-1`, optimizing cold boot speed and stability.
- **Architecture Upgrade**: Confirmed stable operation of the RX 5700 XT + RX 550 dual-GPU hybrid rendering array.

### v1.x (June 28, 2026 and earlier)
- **System Adaptation**: Initial support and adaptation for macOS 26 (Tahoe) / macOS 15 (Sequoia).
- **Network Fix**: Combined `IOSkywalkFamily` and `AMFIPass` to revive the Broadcom network card.
- **Foundation**: Provided a compatibility solution based on OpenCore from Ventura 13.x up to the latest macOS.

## 👏 Credits

- [Acidanthera](https://github.com/acidanthera) team for the outstanding OpenCore bootloader and various core Kexts.
- Hackintosh communities (Dortania, etc.) for their detailed installation guides and troubleshooting ideas.

---

*Disclaimer: This project is for technical research and educational purposes only. Due to variations in hardware qualities, any data loss or hardware damage caused by directly applying this configuration is at your own risk. Please ensure your use of macOS complies with Apple's licensing agreements.*
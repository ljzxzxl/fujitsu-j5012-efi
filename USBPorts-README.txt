USB port map for macOS 26 (Tahoe) - verified 2026-11-14
======================================================
Active  : OC/Kexts/USBPorts.kext (14 ports: HS01-06, HS11-14, SS02-05;
          port numbers 1-6 / 11-14 / 18-21, port-count 21) based on
          fujitsu-celsius-j5012-efi/EFI_15/OC/Kexts/USBPorts.kext
        + OC/Kexts/XHCI-unsupported.kext (8086:7ae0 -> AppleUSBXHCISPT)
        + OC/ACPI/SSDT-USBX.aml (2100 mA); SSDT-USB-Reset disabled
        XhciPortLimit = False (the quirk no longer works on Tahoe).

Tahoe  : added usb-port-number / usb-port-type alongside the legacy
        port / UsbConnector keys; IOClass + CFBundleIdentifier changed
        to AppleUSBHostMergeProperties (legacy keys kept for older macOS).
        The 15-port limit applies to ENABLED ports, not to the numeric
        port numbers - 18-21 work fine with port-count 21.

Removed: USBToolBox.kext, UTBMap.kext, USBInjectAll.kext and their
        Kernel -> Add entries. The old 25-port UTBMap was truncated to
        HS01-15 on Tahoe and lost all USB3 ports. Bundles and the old
        config are backed up locally in
        .workbuddy/efi-backup/removed-usb-kexts-20261114-205842/.

VERIFIED (reboot 2026-11-14 20:22, macOS 26.7.3)
  10 x AppleUSB20XHCIPort + 4 x AppleUSB30XHCIPort
  system_profiler SPUSBHostDataType -> "USB 3.2 Bus"
  Ugreen storage on SS04 at 5 Gb/s, Bluetooth on HS14, no USB errors.
  All 14 port properties match the EFI_15 source one by one.

ROLLBACK
  OC/config.plist.bak-20261114-201003-usb (pre-change config, USBInjectAll on)
  + restore the three kext bundles from the local backup folder above.

CHECK
  system_profiler SPUSBHostDataType    (old SPUSBDataType is empty on macOS 26)
  ioreg -r -c AppleUSB30XHCIPort -w0 | grep -c '+-o '   -> 4
  ioreg -r -c AppleUSB20XHCIPort -w0 | grep -c '+-o '   -> 10

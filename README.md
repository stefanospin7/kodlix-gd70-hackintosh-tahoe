# Kodlix GD70 Hackintosh · macOS Tahoe

Test results and OpenCore 1.0.8 configuration for running **macOS Tahoe 26.7.2 (25G332)** on a Kodlix GD70. The installer and desktop booted successfully, and the machine later booted from its internal NVMe without the installer USB. An experimental WhateverXe build provides accelerated 4K DisplayPort output. GPU hangs and wake failures observed during earlier tests make this an experimental setup.

## Hardware and results

| Component | Hardware and observed result |
| --- | --- |
| Mini PC | Kodlix GD70, Shenzhen Meigao AHBTB board, AMI 1.03 firmware |
| CPU | Intel Core i7-12650H, 6 P-cores, 4 E-cores and 16 threads. HybridPM brought the tested macOS workload to 94% of the Linux single-thread result and 96% of the 16-thread result. See the [CPU tuning notes](docs/cpu-tuning.md). |
| Storage | Booted Tahoe from the internal 1 TB Kingston NVMe using its EFI system partition |
| USB | Intel XHCI `8086:51ED`. Keyboard and mouse worked after updating the USB map. Physical USB 2 and SuperSpeed port coverage is still incomplete. |
| Graphics | Intel UHD Alder Lake-P GT1 `8086:46A3` rev. 0C. Metal 2 and a successful compute test with WhateverXe 0.8.7 and Graphics 0.4.6. A later compute test hung, and macOS logged a GPU reset. |
| Displays | HDMI worked at 1080p/60 with monitor-specific EDID overrides. Samsung LU28R55 reached 4K/30, with poor image quality reported. A patched WhateverXe 0.8.7 enabled DisplayPort at 3840 × 2160 / 60 Hz with Metal 2 and a successful GPU compute test. Display wake worked once after more than two minutes off. Long-term stability and system sleep remain under investigation. |
| Ethernet | Intel I226-V `8086:125C` rev. 04. AppleIGC 1.8.1 appeared in a wake panic and was disabled for follow-up testing. |
| Wi-Fi | MediaTek MT7921 `14c3:7961`. AirportMtkWlan 2.4.2 provided the active default route over Wi-Fi. |
| Bluetooth | TP-Link UB500 `2357:0604` with RTLBluetoothFirmware and BlueToolFixup. Firmware upload and an active Bluetooth connection were verified. The internal MT7921 Bluetooth was intermittent and its patcher appeared in a panic. |
| Sleep and wake | HDMI sometimes failed to regain signal after display-only sleep. Wake failures also occurred with AppleIGC disabled. Display-only wake over DisplayPort succeeded after more than two minutes. A subsequent system-sleep test reached a logged wake but the screen stayed black and required a manual reboot. Automatic system sleep remains disabled. |
| Audio | Realtek ALC269 headphone output, Behringer UMC404HD, and Behringer UMC22 worked together with SimpleHDA 1.0.3 in generic HDA mode. See the [audio setup notes](docs/audio-tahoe.md). |

See the [test notes](docs/test-notes.md) for graphics settings, the USB boot investigation, and recovery steps.

## Installer EFI

The [EFI directory](EFI/) contains the original installer configuration. It provides the baseline for reproducing the installer boot. The later desktop experiments are documented in the test notes. The [experimental DisplayPort driver](Experimental/WhateverXe.kext) and its [source patch](whateverxe-combo-dp.patch) are separate from this installer EFI.

1. Prepare a USB drive with the full Tahoe installer. Verify the USB's EFI system partition and copy the `EFI` directory to it.
2. To reproduce the first successful installer test, copy `EFI/OC/config-senza-ethernet.plist` over `EFI/OC/config.plist` **on the USB**. The repository's default `config.plist` enables AppleIGC 1.8.1 with `e1000=0`. Use the no-Ethernet variant as the baseline given the wake panic.
3. Boot the USB in UEFI mode with firmware Secure Boot disabled, select **Install macOS Tahoe** in OpenCore, and check USB keyboard and mouse in macOS Utilities. Verify the target disk by model and capacity before making installation changes.
4. Keep the known-good USB for recovery. Once the installed system reaches the desktop, back up the internal NVMe's EFI system partition before copying the working OpenCore EFI there. Preserve any existing bootloaders. Shut down, remove the USB, and verify that the internal NVMe boots independently.

The configuration uses `MacBookPro16,2` and placeholder SMBIOS identifiers. Generate your own identifiers locally before signing in to Apple services and keep them out of Git. Verify the original repository files with `shasum -a 256 -c SHA256SUMS`.

## Credits

The starting point was the [HP Victus 15-fa0xxx installer EFI at commit d8dd5d59](https://github.com/TrDiTu/Hackintosh-victus-15-fa0xxx-i7-12650H/tree/d8dd5d59f6eefdc461e4fce7b63cfe5737ae2d86/EFI). The [Victus source manifest](https://github.com/TrDiTu/Hackintosh-victus-15-fa0xxx-i7-12650H/blob/d8dd5d59f6eefdc461e4fce7b63cfe5737ae2d86/docs/SOURCES.md) identifies the original component releases. The installer profile also uses [WhateverGreen 1.7.1](https://github.com/acidanthera/WhateverGreen/releases/tag/1.7.1) and optionally [AppleIGC 1.8.1](https://github.com/dr0pmead/AppleIGC/releases/tag/v1.8.1). Third-party components retain their upstream licensing terms.

# Kodlix GD70 test notes

## From installer to internal boot

Early GD70-specific OpenCore profiles repeatedly ended their logs at `EXITBS:START`. Trials with different USB media, `SetupVirtualMap`, `ForceExitBootServices` and CPU SSDT changes did not produce an installer boot. A later variant reached `CoreAnalyticsHub start completed`. These last printed lines identify where logging stopped. The root cause was never isolated.

One experiment removed four unresolved TXHC scopes from the firmware `xh_adlLP` SSDT and retained the XHCI scopes. Another added the plist-only `XHCI-ADL-Injector.kext` for `8086:51ED`. The first path through macOS Utilities came from the full HP Victus installer profile. Its USB map missed several GD70 USB 2 ports. Enabling `HS01–HS12` and retaining `SS01–SS02` in `UTBMap.kext` restored keyboard and mouse. The provisional map has yet to be verified connector by connector. Linux identified the MediaTek Bluetooth device on HS06.

After installation, the verified USB EFI was copied to the Kingston NVMe's EFI system partition, and the machine subsequently booted from the NVMe. For further tests, use a second USB with a copy of the known-good EFI and select the installed Tahoe volume. This allows OpenCore changes to be tested without reinstalling macOS.

## Graphics acceleration

The installer EFI initially reached the desktop with 7 MB reported for graphics and zero usable Metal devices. The first successful GPU compute test used the following combination on Tahoe 26.7.2 (25G332).

- [Lilu 1.7.2](https://github.com/acidanthera/Lilu/releases/tag/1.7.2), [WhateverXe 0.8.7](https://github.com/b00t0x/WhateverXe/releases/tag/0.8.7), and AMFIAnchor 0.1.2 with its injector, loaded according to the WhateverXe instructions. WhateverGreen was disabled in the experimental EFI.
- [WhateverXe Graphics 0.4.6](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6) installed on the Tahoe volume. Loading just the kext still yielded zero Metal devices.
- The driver reported 60 MiB of DVMT preallocation. The test EFI set `framebuffer-patch-enable` to Data `01000000` and `framebuffer-stolenmem` to Data `0000C003` under `DeviceProperties → Add → PciRoot(0x0)/Pci(0x2,0x0)`, and included `-allow3d -disablegfxfirmware -igfxdvmt`. Follow the release instructions for your build and measure DVMT before applying these board-specific values. [Upstream installation instructions](https://github.com/b00t0x/WhateverXe#installation) · [DVMT documentation](https://github.com/b00t0x/WhateverXe#dvmt)

macOS then reported Metal 2 and 1536 MB of dynamic graphics memory, and a compute test verified the GPU output. A later run hung in GPU completion, and there was also a GPU reset report. Check an actual workload when evaluating stability, even if `system_profiler SPDisplaysDataType` still reports Metal 2.

Keep the recovery USB and prepare a system rollback before installing the Graphics package. It changes files under `/Library`. Reverting only the EFI leaves those files installed. Use the upstream rollback procedure for the specific Graphics package or restore a system backup.

## HDMI color and wake

- An ARZOPA external monitor showed abnormal colors over HDMI. A display-specific EDID override advertising 1080p/60, RGB and SDR restored normal colors after a restart.
- The Samsung LU28R55 exposed 3840 × 2160 at 30 Hz over HDMI and showed poor image quality. A 4K RGB/SDR override did not resolve it. The working fallback was a model-specific 1080p/60 RGB/SDR override. The subsequent DisplayPort test reported a 4K/60 mode.
- HDMI resumed after roughly 3 seconds of display-only sleep. After roughly 79 seconds it stayed at “No signal,” even though macOS logged the display waking and the machine had not entered system sleep. A later DisplayPort display-only sleep test woke successfully after 2 minutes and 21 seconds. The monitor image returned and macOS still reported Metal 2. A subsequent manual system-sleep test entered sleep and recorded a wake, but the display stayed black and the machine was manually restarted. The logs do not establish which component caused the failure.
- Automatic display sleep and system sleep were disabled during diagnosis. System sleep was temporarily enabled for the separate test above and disabled again afterward.

On December 4, an experimental WhateverXe build brought the Samsung LU28R55 up over DisplayPort at 3840 × 2160 and 60 Hz. macOS reported Metal 2 and 1536 MB dynamic VRAM. A small Metal compute kernel completed and returned the expected values. This result is one successful boot and compute test. Sustained workloads and system sleep need further testing.

## Experimental DisplayPort driver

With upstream WhateverXe 0.8.7, booting with only DisplayPort produced firmware video but no Metal device. The GD70 VBT describes the fixed external DisplayPort on Combo B, while that release does not admit external Combo DisplayPort on this graphics family. Our opt-in patch admits the board's VBT and GPU identity, and routes Combo lane-mask and PHY-gating calls through the corresponding native handlers. The first experimental build initialized Metal but failed to present the display after login. The corrected build displayed the desktop and passed the compute test.

The [patched kext](../Experimental/WhateverXe.kext) is the binary tested on this GD70. Its executable SHA-256 is `405e8cfa3b6229be4b198175c6beb3e3a0b24d1163d9afbfa0b0af5c8645c368`. The [source patch](../whateverxe-combo-dp.patch) applies to [WhateverXe 0.8.7 commit 9092eb48c4865df1136d5f472339ae5c8c735e5c](https://github.com/b00t0x/WhateverXe/tree/9092eb48c4865df1136d5f472339ae5c8c735e5c). The build used Lilu 1.7.2 development files, MacKernelSDK commit `3f750085caa17ec3a7880f11c11bf4f48cd6a164`, Xcode 26.6 and `python3 tools/build.py --release`. The included modifications are opt-in and experimental.

To reproduce the test, start with a working Tahoe installation and a verified recovery EFI. Back up the entire working EFI, then replace `EFI/OC/Kexts/WhateverXe.kext` in a test EFI with the experimental kext and append `-wex-kodlix-combodp` to the existing OpenCore `boot-args`. Keep Lilu, AMFIAnchor and its injector, the separately installed WhateverXe Graphics package, and the existing compatible graphics settings. Verify the plist with the matching OpenCore `ocvalidate`, then boot with only the DisplayPort display connected. The repository's installer EFI predates these desktop graphics changes.

The original EFI and boot arguments restore the earlier configuration. The patch also includes CPU tests for the VBT route, opt-in selection and Combo port delegation. Seven targeted tests passed. These checks do not establish full driver correctness or cover all sleep and display modes. [Upstream WhateverXe license](../Experimental/WhateverXe-LICENSE.txt)


## Networking and Bluetooth

The [AirportMtkWlan 2.4.2](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.2) Wi-Fi driver provided working connectivity on the stock MediaTek MT7921. Wi-Fi was the default interface when AppleIGC 1.8.1 was disabled to investigate a wake panic. A later hang still occurred without AppleIGC.

The Bluetooth device intermittently disappeared from the internal USB bus. A full power-off restored enumeration and the firmware version became visible again. A later kernel panic listed `AirportMtkBtPatcher 2.4.2` in the backtrace. For a Wi-Fi-only test, use the upstream Wi-Fi-only package or disable the Bluetooth-specific MediaTek kext entries in a test EFI. Keep the two changes independently reversible so wake, wireless and GPU failures can be diagnosed separately.

## External Bluetooth adapter

The internal MediaTek Bluetooth controller intermittently disappeared from USB, and a panic included AirportMtkBtPatcher 2.4.2. A TP-Link UB500 with USB ID `2357:0604` was subsequently tested with [RTLBluetoothFirmware v1.0.0](https://github.com/bennetzakaria/RTLBluetoothFirmware/releases/tag/v1.0.0) and [BlueToolFixup 2.7.2](https://github.com/acidanthera/BrcmPatchRAM/releases/tag/2.7.2). The kext reports version 1.2.0. macOS reported the USB controller as `THIRD_PARTY_DONGLE`, with firmware loaded and a Magic Trackpad connected. Further pairing and long-term stability remain to be tested.

In the working configuration, Lilu loads before BlueToolFixup and RTLBluetoothFirmware. AirportMtkBtFw and AirportMtkBtPatcher are disabled, while AirportMtkWlan stays enabled for Wi-Fi. The Bluetooth dongle is connected to a mapped USB 2 port.

The `MacBookPro16,2` SMBIOS initially selected UART and Bluetooth repeatedly restarted. Keeping `bt-transport-override=0` in OpenCore boot arguments selected USB. Following the BlueToolFixup NVRAM guidance, `bluetoothExternalDongleFailed` is set to Data `00` and `bluetoothInternalControllerInfo` to 14 zero bytes under the Apple boot GUID, with the old values cleared via OpenCore NVRAM Delete before Add. The MediaTek-specific `bt_pcie_srs=1` argument was removed. Back up your EFI before changing Bluetooth configuration. [BlueToolFixup NVRAM guidance](https://github.com/acidanthera/BrcmPatchRAM#bluetoolfixupkext)

## Analog audio

On Tahoe 26.7.2 the built-in HDA controller is Intel `8086:51c8`. macOS did not initially show an audio device. [VoodooHDA 3.7.1 alpha](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/v3.7.1-alpha) was injected through OpenCore. After reboot, macOS identified a Realtek ALC269 headphone output and the user confirmed playback through the physical jack. The system also lists digital and analog microphone inputs, but recording has not been tested.

The tested release is `VoodooHDA-v3.7.1-RELEASE-alpha-d9e642d.zip`, SHA-256 `1182eb3039268a36525d6eb64d906f0e03cba50a6246d2b0557aaf20fb5b0fa4`. Its bundle is `VoodooHDA_BL.kext` and its executable is `Contents/MacOS/VoodooHDA_BL`. It matches the GD70 audio controller through the firmware's `HDAS` compatible name. The OpenCore Kernel Add entry is enabled for `x86_64` with `MinKernel=25.0.0`. The current EFI has no enabled AppleALC or other VoodooHDA entry.

This is an alpha driver and the codec revision has not been independently confirmed. Keep a working EFI backup for recovery and verify the headphone jack, microphone and audio quality on your own hardware. The repository's installer EFI predates this audio configuration. [VoodooHDA project](https://github.com/CloverHackyColor/VoodooHDA)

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
- The Samsung LU28R55 exposed 3840 × 2160 at 30 Hz over HDMI and showed poor image quality. A 4K RGB/SDR override did not resolve it. The working fallback was a model-specific 1080p/60 RGB/SDR override. Test DisplayPort with the HDMI override temporarily removed so the display can advertise its normal modes.
- HDMI resumed after roughly 3 seconds of display-only sleep. After roughly 79 seconds it stayed at “No signal,” even though macOS logged the display waking and the machine had not entered system sleep. DisplayPort wake behavior is still unverified.
- During diagnosis, both automatic display sleep and system sleep were disabled. This avoided triggering those paths during normal use and did not establish reliable wake behavior.

On December 4, the monitor was connected over DisplayPort and macOS reported 3840 × 2160. CoreGraphics did not supply a refresh rate for the active mode. WhateverXe 0.8.7 was loaded, but the system reported 31 MB of VRAM and Metal enumerated zero devices. This confirms 4K video output for that session. DisplayPort refresh rate, hardware acceleration and wake still need validation.

## Networking and Bluetooth

The [AirportMtkWlan 2.4.2](https://github.com/Arxusion/AirportMtkWlan/releases/tag/v2.4.2) Wi-Fi driver provided working connectivity on the stock MediaTek MT7921. Wi-Fi was the default interface when AppleIGC 1.8.1 was disabled to investigate a wake panic. A later hang still occurred without AppleIGC.

The Bluetooth device intermittently disappeared from the internal USB bus. A full power-off restored enumeration and the firmware version became visible again. A later kernel panic listed `AirportMtkBtPatcher 2.4.2` in the backtrace. For a Wi-Fi-only test, use the upstream Wi-Fi-only package or disable the Bluetooth-specific MediaTek kext entries in a test EFI. Keep the two changes independently reversible so wake, wireless and GPU failures can be diagnosed separately.

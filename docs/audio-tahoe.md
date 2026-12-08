# Built-in headphones and USB audio on macOS Tahoe

Tested on a Kodlix GD70 with macOS Tahoe 26.7.2 (25G332), OpenCore 1.0.8, and Lilu 1.7.2. The Realtek ALC269 headphone jack and two Behringer interfaces worked in the same boot.

| Device | Observed in macOS |
| --- | --- |
| Realtek ALC269 | Built-in headphone output, two channels |
| Behringer UMC404HD | `UMC404HD 192k`, four inputs and four outputs |
| Behringer UMC22 | `USB Audio CODEC`, two inputs and two outputs |

The earlier VoodooHDA 3.7.1 bootloader build (`VoodooHDA_BL.kext`) drove the headphone jack, but it contains its own copy of `IOAudioFamily`. The two interfaces appeared on the USB bus while the system audio driver failed to load due to the duplicate `IOAudioControl` class. With VoodooHDA disabled, both USB interfaces appeared in Core Audio. SimpleHDA's generic HDA backend brought the headphone jack back alongside them. [Related VoodooHDA report](https://github.com/CloverHackyColor/VoodooHDA/issues/29)

## OpenCore changes

1. Back up your working EFI and test with a USB copy. Use the existing OpenCore configuration that boots your installed Tahoe system.
2. Download [SimpleHDA 1.0.3 RELEASE](https://github.com/laobamac/SimpleHDA/releases/tag/v1.0.3). Copy `SimpleHDA.kext` to `EFI/OC/Kexts` and add the supplied `Kernel → Add` entry after Lilu. Disable the previous `VoodooHDA_BL.kext` entry.
3. Enable `Kernel → Quirks → DisableLinkeditJettison` if it is currently off. Append `-shdavd` to the existing OpenCore `boot-args` to select SimpleHDA's generic HDA backend. This setup uses neither a separate AppleALC kext nor the optional SimpleHDA HAL installer.
4. Validate the EFI with the matching `ocvalidate`, then boot the installed Tahoe system via the USB. Check all three outputs in Audio MIDI Setup. Select the Realtek headphone output under **System Settings → Sound → Output** when you want to use the jack.

Both Behringer interfaces use macOS's built-in USB audio driver. The existing USB port map was sufficient for the ports used in this test. [Behringer quick start guide](https://mediadl.musictribe.com/media/PLM/data/docs/UMC/UMC404_UMC204_UMC202_UMC22_UM2_QSG_WW.pdf#page=32)

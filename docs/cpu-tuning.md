# CPU tuning on the Kodlix GD70

The i7-12650H exposed all 10 physical cores and 16 logical CPUs with OpenCore 1.0.8, Lilu 1.7.2, and CpuTopologyRebuild 2.0.2 with `ctrsmt=off`. The tested desktop profile used macOS Tahoe 26.7.2 (25G332), the `MacBookPro16,2` SMBIOS, and the existing `SSDT-PLUG-ALT` with XCPM active.

## Results

The test ran the same x86-64 machine-code loop on the same GD70 under macOS and Linux, for 18 seconds each at 1 and 16 workers. Results are millions of iterations per second. These are short CPU measurements. Linux ran from a minimal live environment, while macOS booted to the desktop with Codex and Chrome closed.

| Profile | 1 worker | 16 workers |
| --- | ---: | ---: |
| macOS, slowest recorded original-profile run | 409.61 | 4,365.03 |
| macOS, iMac20,1 frequency vectors | 449.06 | 5,661.15 |
| macOS, iMac20,1 frequency vectors and `ctrsmt=off` | 470.73 | 6,092.04 |
| macOS, same profile plus HybridPM 0.1.7 | **735.09** | **8,163.05** |
| Linux live environment | 780.29 | 8,530.87 |

Adding HybridPM improved the two measured results by 56.2% and 34.0%, respectively. The resulting scores were 5.8% and 4.3% below the earlier Linux run. The operating environments differed, so the comparison does not isolate the cost of the desktop or scheduler.

With HybridPM, `hpmstat` recorded a busy P-core reaching 4.69 GHz during the single-thread test. Under 16-worker load, the median clocks across busy logical CPUs were 3.26 GHz on P-cores and 2.58 GHz on E-cores. The workers used 99.6% of the available CPU time during that run. Median package power under 16-worker load was 42.6 W in `hpmstat`. In `powermetrics`, the comparable before/after package medians were 42.25 W and 42.47 W. The peak reported CPU temperature was 57 °C, with nominal thermal pressure. HybridPM reported 45 W for both PL1 and PL2.

## Stock CPU sensor

The benchmark above ran with an experimental `SMCProcessor` build that enabled VirtualSMC temperature readings on Alder Lake-H. Intermittent slowdowns were later reported. We restored the stock SMCProcessor 1.3.8 executable on the internal EFI as a troubleshooting step. HybridPM, the CPUFriend profile, and `ctrsmt=off` stayed enabled in the OpenCore configuration. The effect of the rollback on the intermittent slowdowns and benchmark results is still unverified.

Use stock SMCProcessor when reproducing this setup. If you previously installed the experimental sensor build, back up your EFI and restore the stock executable from the matching VirtualSMC release in `EFI/OC/Kexts/SMCProcessor.kext/Contents/MacOS/SMCProcessor`. After reboot, use `kmutil showloaded | grep SMCProcessor` to check the loaded build and `sysctl debug.hybridpm.enabled` to confirm that HybridPM still reports `1`.

## BIOS power limits

These runs were recorded on December 5, 2026, using Geekbench 7.1.0 AVX2 on macOS Tahoe 26.7.2. The GD70 used its 90 W power adapter (19 V, 4.73 A). OpenCore 1.0.8, HybridPM 0.1.7, and the CPUFriend iMac20,1 frequency vectors were held constant. The sweep changed BIOS power limits with the existing EFI and CPU frequency settings. Percentage changes are relative to the [45 W / 45 W run](https://browser.geekbench.com/v7/cpu/1030301).

| PL1 | PL2 | Single-core | Multi-core | Single-core change | Multi-core change |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 45 W | 45 W | 2,085 | 8,645 | — | — |
| 50 W | 55 W | 1,953 | 9,365 | -6.33% | +8.33% |
| 55 W | 60 W | 1,978 | 9,500 | -5.13% | +9.89% |
| 55 W | 60 W | 1,978 | 9,496 | -5.13% | +9.84% |
| 60 W | 75 W | 1,989 | 9,541 | -4.60% | +10.36% |

The selected **55 W PL1 / 60 W PL2** profile averaged **1,978 single-core and 9,498 multi-core** over two runs. Multi-core was **9.87% higher** than at 45 W / 45 W and reached **99.55%** of the best observed result. The 60 W / 75 W run was 43 points faster in multi-core, a 0.45% gain over the selected profile. We kept 55 W / 60 W for the larger power budget remaining for the rest of the system.

### Selected BIOS settings

Open **Advanced → Power & Performance** in the GD70 BIOS. The four power fields below show their displayed values in milliwatts. The TCC activation offset was kept at its original value.

| BIOS setting | Original | Selected |
| --- | ---: | ---: |
| Platform PL1 Power | `45000` | `55000` |
| Platform PL2 Power | `45000` | `60000` |
| Power Limit 1 | `45000` | `55000` |
| Power Limit 2 | `45000` | `60000` |
| TCC Activation Offset | `9` | `9` |

The selected profile scored 5.13% lower in single-core than the one baseline run. Repeat both profiles under the same conditions to determine whether that difference is reproducible. Sustained temperatures, system power draw, and long-duration stability at 55 W / 60 W remain unverified.

## Reproduce the OpenCore changes

Apply these changes to a working **desktop** EFI on a test USB first. Keep a bootable backup and validate the edited plist with the `ocvalidate` from your OpenCore release.

1. Keep `ProvideCurrentCpuInfo` enabled, keep CpuTopologyRebuild 2.0.2 enabled after Lilu, and append `ctrsmt=off` to the existing Apple `boot-args`. Keep the working `SSDT-PLUG-ALT` and SMBIOS.
2. Add [HybridPM 0.1.7](https://github.com/yusufklncc/intel-gpu-macos-driver/releases/tag/v0.1.7) from the release's `-efi.zip`. Copy only `HybridPM.kext` to `EFI/OC/Kexts` and add it immediately after Lilu in `Kernel → Add`. Use `Arch=x86_64`, `Enabled=true`, `ExecutablePath=Contents/MacOS/HybridPM`, `PlistPath=Contents/Info.plist`, `MinKernel=25.6.0` and `MaxKernel=25.99.99`, matching the tested entry. The executable SHA-256 is `d12e2f092c08c38316d50b1b3ab5702af8498e3f2a69aef54003dacb09e2d9e4`.
3. Add [CPUFriend 1.3.0](https://github.com/acidanthera/CPUFriend/releases/tag/1.3.0) after Lilu and add the generated `CPUFriendDataProvider.kext` after CPUFriend. Use `Arch=x86_64` and `MinKernel=25.0.0` for both. The executable path is `Contents/MacOS/CPUFriend` for CPUFriend and empty for the data provider.
4. After boot, allow 30 seconds for initialization and run `sysctl debug.hybridpm.enabled debug.hybridpm.route debug.hybridpm.why hw.physicalcpu hw.logicalcpu`. The tested output reported `enabled=1`, `route=1`, model `0x9A`, 10 physical cores, and 16 logical CPUs. [HybridPM documentation](https://github.com/yusufklncc/intel-gpu-macos-driver/blob/v0.1.7/kernel/HybridPM/README.md) explains the status fields.

HybridPM found its target XCPM routine on build 25G332. Recheck its status after macOS updates. This configuration used HybridPM defaults, with autonomous clock requests, EPP 0, and energy-efficient turbo disabled by the plugin. OpenCore's `AppleXcpmForceBoost` remained disabled.

### Generate the CPUFriend data provider

Run this in a working directory on Tahoe to generate the profile from the local system resources. It keeps the MacBookPro16,2 profile and replaces each of its frequency vectors with the iMac20,1 vector. The SMBIOS itself stays `MacBookPro16,2`.

```bash
python3 - <<'PY'
from pathlib import Path
import plistlib

resources = (
    Path("/System/Library/Extensions/IOPlatformPluginFamily.kext")
    / "Contents/PlugIns/X86PlatformPlugin.kext/Contents/Resources"
)
base = plistlib.loads((resources / "Mac-5F9802EFE386AA28.plist").read_bytes())
donor = plistlib.loads((resources / "Mac-CFF7D910A743CAAF.plist").read_bytes())
profile = base["IOPlatformPowerProfile"]
vector, = donor["IOPlatformPowerProfile"]["FrequencyVectors"]
profile["FrequencyVectors"] = [vector] * len(profile["FrequencyVectors"])
Path("GD70-iMac20,1.plist").write_bytes(plistlib.dumps(base))
PY
```

Generate the kext with CPUFriend's [ResourceConverter](https://github.com/acidanthera/CPUFriend/blob/1.3.0/Tools/ResourceConverter.sh). Run `bash /path/to/ResourceConverter.sh --kext "$PWD/GD70-iMac20,1.plist"` in the same directory.

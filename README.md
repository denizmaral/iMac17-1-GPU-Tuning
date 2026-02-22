# iMac17,1 GPU Performance Tuning for macOS Sequoia (OCLP)

Performance fix for the **AMD Radeon R9 M390** (Pitcairn/GCN 1) in the **Late 2015 iMac 27"** running macOS Sequoia via [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher).

## The Problem

The iMac17,1 R9 M390 reports **Device ID `0x6819`**, which is a **Pitcairn (GCN 1)** die — not Tonga (GCN 3) as the "R9 M390" marketing name suggests. Apple rebadged a Pitcairn variant (HD 7850 / R9 270 1024SP class) for this iMac.

OCLP v2.4.1 successfully restores GPU acceleration on Sequoia by patching in Monterey 12.5 kexts. However, it **does not inject any DeviceProperties for the GPU**, leaving critical performance settings at their defaults:

- **All power gates enabled** — the GPU aggressively downclocks during active workloads
- **No workload policy set** — the GPU runs in balanced/default mode instead of full 3D performance
- **No DRM properties** — missing `shikigva`, `unfairgva` for hardware video decode/DRM
- **Image persistence / UI stuttering** — caused by power gating interrupting the display pipeline

## The Fix

Add DeviceProperties to your OpenCore `config.plist` for the GPU at `PciRoot(0x0)/Pci(0x1,0x0)/Pci(0x0,0x0)`.

### GPU Device Properties

```xml
<key>PciRoot(0x0)/Pci(0x1,0x0)/Pci(0x0,0x0)</key>
<dict>
    <key>CAIL,CAIL_DisableDrmdmaPowerGating</key>
    <integer>1</integer>
    <key>CAIL,CAIL_DisableGfxCGPowerGating</key>
    <integer>1</integer>
    <key>CAIL,CAIL_DisableUVDPowerGating</key>
    <integer>1</integer>
    <key>CAIL,CAIL_DisableVCEPowerGating</key>
    <integer>1</integer>
    <key>CAIL,CAIL_DisableDynamicGfxMGPowerGating</key>
    <integer>1</integer>
    <key>CAIL,CAIL_DisableGmcPowerGating</key>
    <integer>1</integer>
    <key>CAIL,CAIL_DisableSAMUPowerGating</key>
    <integer>1</integer>
    <key>PP,PP_WorkLoadPolicyMask</key>
    <integer>2</integer>
    <key>shikigva</key>
    <integer>128</integer>
    <key>unfairgva</key>
    <integer>1</integer>
    <key>agdpmod</key>
    <string>pikera</string>
    <key>rebuild-device-tree</key>
    <integer>1</integer>
    <key>enable-gva-support</key>
    <integer>1</integer>
</dict>
```

### What Each Property Does

| Property | Value | Effect |
|---|---|---|
| `CAIL,CAIL_DisableDrmdmaPowerGating` | 1 | Keeps DRM DMA engine at full speed |
| `CAIL,CAIL_DisableGfxCGPowerGating` | 1 | Prevents GPU clock gating / downclocking during active workloads |
| `CAIL,CAIL_DisableUVDPowerGating` | 1 | Keeps hardware video decode (UVD) engine active |
| `CAIL,CAIL_DisableVCEPowerGating` | 1 | Keeps hardware video encode (VCE) engine active |
| `CAIL,CAIL_DisableDynamicGfxMGPowerGating` | 1 | Prevents dynamic graphics memory power gating |
| `CAIL,CAIL_DisableGmcPowerGating` | 1 | Keeps the Graphics Memory Controller at full speed |
| `CAIL,CAIL_DisableSAMUPowerGating` | 1 | Keeps the Secure Asset Management Unit active |
| `PP,PP_WorkLoadPolicyMask` | 2 | Forces FULLSCREEN3D_WORKLOAD performance profile |
| `shikigva` | 128 | Enables hardware DRM decode (requires WhateverGreen) |
| `unfairgva` | 1 | Forces hardware video decode for DRM content (requires WhateverGreen) |
| `agdpmod` | pikera | Prevents AGDP board-id mismatch black screens (requires WhateverGreen) |
| `rebuild-device-tree` | 1 | Forces device tree rebuild for proper GPU initialization (requires WhateverGreen) |
| `enable-gva-support` | 1 | Enables General Video Acceleration (requires WhateverGreen) |

> **Note:** The `CAIL,` and `PP,` properties are read directly by the AMD kernel extensions and work **without** WhateverGreen. The `shikigva`, `unfairgva`, `agdpmod`, `rebuild-device-tree`, and `enable-gva-support` properties require [WhateverGreen.kext](https://github.com/acidanthera/WhateverGreen) to be loaded.

## How to Apply

### Method 1: Manual Edit

1. Mount your EFI partition:
   ```bash
   sudo diskutil mount disk0s1
   ```

2. Open your config.plist:
   ```bash
   open /Volumes/EFI/EFI/OC/config.plist
   ```

3. Navigate to `DeviceProperties → Add` and add the GPU entry shown above

4. Reboot

### Method 2: Using the Provided Plist Snippet

Copy `device-properties-gpu.plist` from this repo and merge it into your `DeviceProperties → Add` section.

## Additional Optimizations

### macOS Settings (No Reboot Required)

```bash
# Reduce compositor overhead (significant impact on 2GB VRAM at 5K)
defaults write com.apple.universalaccess reduceTransparency -bool true
defaults write com.apple.universalaccess reduceMotion -bool true

# Disable Stage Manager (causes severe tearing on legacy GPUs)
defaults write com.apple.WindowManager GloballyEnabled -bool false
```

### Optional Boot Arguments (Requires WhateverGreen)

If you add [WhateverGreen.kext](https://github.com/acidanthera/WhateverGreen) to your OpenCore config, you can also add these boot-args:

| Boot Arg | Effect |
|---|---|
| `radpg=15` | Disables all power gating modes via bitmask (belt-and-suspenders with CAIL properties) |
| `-rad24` | Forces 24-bit color instead of 30-bit, reducing VRAM pressure (~17% framebuffer savings at 5K) |

## Investigation Notes

### The R9 M390 Identity Problem

The "AMD Radeon R9 M390" in the iMac17,1 is widely assumed to be a **Tonga (GCN 3)** GPU based on the marketing name. It is actually a **Pitcairn (GCN 1)** die:

- **Device ID:** `0x6819`
- **OCLP classification:** `gcn_7000_ids` (GCN v1 / Southern Islands)
- **Accelerator class:** `AMDRadeonX4000_AMDPitcairnGraphicsAccelerator`
- **Controller:** `AMD7000Controller`
- **Architecture:** Southern Islands (GCN 1, 2012)

This can be verified with:
```bash
# Check device ID
system_profiler SPDisplaysDataType | grep "Device ID"
# Output: Device ID: 0x6819

# Check matched accelerator class
ioreg -rc AMDRadeonX4000_AMDGraphicsAccelerator | grep "class " | head -1
# Output: AMDRadeonX4000_AMDPitcairnGraphicsAccelerator

# Check controller
ioreg -rc AMD7000Controller | grep "class " | head -1
# Output: AMD7000Controller
```

### Why OCLP Doesn't Add These Properties

OCLP's `graphics_audio.py` contains code to add CAIL power gate patches for `Legacy_GCN_7000` GPUs:

```python
if self.computer.dgpu.arch == device_probe.AMD.Archs.Legacy_GCN_7000:
    self.config["DeviceProperties"]["Add"][backlight_path].update({
        "CAIL,CAIL_DisableDrmdmaPowerGating": 1,
        "CAIL,CAIL_DisableGfxCGPowerGating": 1,
        "CAIL,CAIL_DisableUVDPowerGating": 1,
        "CAIL,CAIL_DisableVCEPowerGating": 1,
    })
```

However, this code path is only triggered under specific conditions in `_imac_mxm_patching()` that are not met for all iMac17,1 configurations — specifically when `metal_build` is not set and the model detection path follows a different branch. The result is that the CAIL properties are never written to `config.plist`.

### OCLP Patch Stack (For Reference)

The following Monterey 12.5 kexts/bundles are patched into `/System/Library/Extensions`:

| Component | Version | Purpose |
|---|---|---|
| AMD7000Controller.kext | 12.5 | GCN 1 hardware controller |
| AMD8000Controller.kext | 12.5 | GCN 2 hardware controller |
| AMD9000Controller.kext | 12.5 | GCN 3 hardware controller |
| AMD9500Controller.kext | 12.5 | GCN 4 (Polaris) controller |
| AMD10000Controller.kext | 12.5 | GCN 5 controller |
| AMDRadeonX4000.kext | 12.5-23.4 | Core GPU driver (Sequoia-patched framebuffer) |
| AMDRadeonX4000HWServices.kext | 12.5 | Hardware services |
| AMDFramebuffer.kext | 12.5-GCN | Display output (GCN-specific patch) |
| AMDSupport.kext | 12.5 | Support framework |
| AMDRadeonVADriver.bundle | 12.5 | Hardware video decode (UVD) |
| AMDRadeonVADriver2.bundle | 12.5 | Hardware video decode v2 |
| AMDRadeonX4000GLDriver.bundle | 12.5 | OpenGL driver |
| AMDMTLBronzeDriver.bundle | 12.5-24 | Metal driver (Sequoia-tuned) |
| AMDShared.bundle | 12.5 | Shared GPU resources |

## System Info

- **Machine:** iMac17,1 (Late 2015 iMac 27")
- **GPU:** AMD Radeon R9 M390 2GB (Pitcairn / GCN 1 / Device ID 0x6819)
- **iGPU:** Intel HD Graphics 530 (Skylake)
- **Display:** Retina 5K (5120x2880) @ 30-bit color
- **OS:** macOS Sequoia 15.6 (24G325)
- **OCLP:** v2.4.1
- **OpenCore:** 1.0.4

## References

- [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher)
- [WhateverGreen AMD Radeon FAQ](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.Radeon.en.md)
- [AMD Radeon Performance Enhanced SSDT](https://www.tonymacx86.com/threads/amd-radeon-performance-enhanced-ssdt.296555/)
- [OCLP Patch Explanations](https://dortania.github.io/OpenCore-Legacy-Patcher/PATCHEXPLAIN.html)

## License

MIT

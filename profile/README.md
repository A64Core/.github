Early alpha project. Initial hardware bring-up targets the **Huawei MateBook E Go (Snapdragon 8cx Gen 3)**.

```text
UEFI Firmware ──► A64CorePkg (UEFI) ──► A64CoreMonitor (EL2) ──► ARM64e XNU + Kexts
```

### Core

| Repository | Description | License |
| --- | --- | --- |
| [A64CorePkg](https://github.com/A64Core/A64CorePkg) | EDK II UEFI bootloader, APFS DXE driver, kernelcache prelinker, and handoff runtime | `BSD-3-Clause` |
| [A64CoreMonitor](https://github.com/A64Core/A64CoreMonitor) | Position-independent AArch64 EL2 runtime monitor and USB GDB stub | `BSD-3-Clause` |

### Generic Kernel Extensions

| Repository | Description | License |
| --- | --- | --- |
| [AcArmSmmu](https://github.com/A64Core/AcArmSmmu) | ARM SMMUv2 IOMMU and `IOMapper` driver | `BSD-3-Clause` |
| [AcArmSmp](https://github.com/A64Core/AcArmSmp) | Generic ARM64 SMP bring-up and scheduler topology driver | `BSD-3-Clause` |
| [AcDwc3Xhci](https://github.com/A64Core/AcDwc3Xhci) | Generic Synopsys DWC3 / xHCI USB host controller driver | `BSD-3-Clause` |
| [AcMemVfs](https://github.com/A64Core/AcMemVfs) | In-memory union VFS driver | `BSD-3-Clause` |
| [AcSimpleFb](https://github.com/A64Core/AcSimpleFb) | Generic framebuffer display driver | `BSD-3-Clause` |
| [AcSoftAes](https://github.com/A64Core/AcSoftAes) | Software `IOAESAccelerator` driver | `BSD-3-Clause` |
| [AcUsbHidQuirks](https://github.com/A64Core/AcUsbHidQuirks) | Generic USB HID quirks driver | `BSD-3-Clause` |
| [AcUserPatcher](https://github.com/A64Core/AcUserPatcher) | Userspace binary patching driver | `BSD-3-Clause` |

### Platform Kernel Extensions

| Repository | Description | License |
| --- | --- | --- |
| [AcQcomGpio](https://github.com/A64Core/AcQcomGpio) | Qualcomm TLMM GPIO and interrupt controller driver | `BSD-3-Clause` |
| [AcQcomGcc](https://github.com/A64Core/AcQcomGcc) | Qualcomm GCC clock, reset, and power-domain driver | `GPL-2.0-only` |
| [AcQcomGeniI2c](https://github.com/A64Core/AcQcomGeniI2c) | Qualcomm QUPv3 GENI I2C controller driver | `GPL-2.0-only` |
| [AcQcomUsbPhy](https://github.com/A64Core/AcQcomUsbPhy) | Qualcomm USB2 HS and QMP USB3/USB43DP PHY driver | `GPL-2.0-only` |
| [AcQcomSpmi](https://github.com/A64Core/AcQcomSpmi) | Qualcomm SPMI PMIC Arbiter bus driver | `GPL-2.0-only` |
| [AcQcomRtc](https://github.com/A64Core/AcQcomRtc) | Qualcomm PM8xxx RTC and SDAM offset `IORTC` driver | `GPL-2.0-only` |
| [AcHuaweiEc](https://github.com/A64Core/AcHuaweiEc) | Huawei EC UCSI / Type-C mux and hotplug driver | `GPL-2.0-only` |

### Status

Current bring-up status on **Huawei MateBook E Go (Snapdragon 8cx Gen 3)**:

| Component | Status | Notes |
| --- | :---: | --- |
| UEFI Boot & EL2 Handoff | ✅ | APFS boot, IMG4/LZFSE unpack, kext prelink, SecureLaunch EL2 entry |
| Multi-Core SMP | ✅ | All cores online with scheduler topology & P-core frequency init |
| Display (Framebuffer) | ✅ | `AcSimpleFb` software framebuffer (~60 FPS) |
| USB & Type-C | ✅ | USB2/USB3 host, Type-C mux/hotplug (`AcHuaweiEc`), USB storage, HID & Ethernet |
| RTC / GPIO / I2C / SPMI | ✅ | Qualcomm TLMM, GENI I2C, SPMI, PM8xxx RTC |
| RecoveryOS / Installer UI | ✅ | Boots to GUI; full OS package extraction & validation passes |
| Full macOS Installation | 🚧 | Blocked at update personalization (virtual SEP / `AppleA7IOP` in research) |
| GPU Acceleration (Adreno 690) | 🚧 | Early hardware bring-up (draft, not yet published) |
| NVMe | ⬜ | Not yet implemented |
| DPU | ⬜ | Not yet implemented |
| Wi-Fi | ⬜ | Not yet implemented |
| Bluetooth | ⬜ | Not yet implemented |
| Audio | ⬜ | Not yet implemented |
| Battery | ⬜ | Not yet implemented |
| Sleep / Power Management | ⬜ | Not yet implemented |

---

> Independent open-source project for research and educational use. Not affiliated with Apple Inc., Arm Limited, Qualcomm Incorporated, or Huawei. No proprietary OS images, firmware, or keys are distributed.

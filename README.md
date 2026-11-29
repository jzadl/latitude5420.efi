<h1 align="center">💻 Dell Latitude 5420 - macOS Tahoe EFI</h1>
<p align="center">
  <b>OpenCore EFI for running macOS Tahoe on the Dell Latitude 5420 Tiger Lake</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-Tahoe-blue">
  <img src="https://img.shields.io/badge/OpenCore-Ready-brightgreen">
  <img src="https://img.shields.io/badge/Status-Tested-success">
</p>

---

## 🚀 Hardware Specs

| Component | Details |
| --------- | ------- |
| **Model** | Dell Latitude 5420 |
| **CPU** | Intel Core i5-1145G7 (Tiger Lake) |
| **RAM** | 8GB Ram. |
| **Storage** | NVMe via NVMeFix |
| **iGPU** | Intel Iris Xe `0x9A49` |
| **Wi-Fi / BT** | Intel AX201 CNVW |
| **SMBIOS** | MacBookPro16,2 |
| **Displays** | Internal 1920x1080 + external 1920x1080 over USB-C DP Alt Mode |

---

## 📸 Screenshots

<p align="center">
  <img src="assets/desktop.png" width="800"><br>
  <b>macOS Tahoe running on Dell Latitude 5420</b>
</p>

---

## ✅ What Works

| Feature | Status | Details |
| ------- | ------ | ------- |
| Boot | ✅ | Stable |
| Wi-Fi | ✅ | Native stack via ForbiddenItlwm 0.7.0-alpha.4 |
| Bluetooth | ✅ | BTLEAdvFixup 0.9.8 + IntelBluetoothFirmware 2.5.1 |
| AirDrop | ✅ | Verified with an iPad, flawless |
| AirPlay Receiver | ✅ | Working |
| Audio | ✅ | SimpleHDA 1.0.2, `alcid=54`, no VoodooHDA |
| Native GPU Acceleration | ✅ | Iris Xe via WhateverXe 0.8.6 |
| Brightness Keys | ✅ | Functional |
| Battery Management | ✅ | VirtualSMC family |
| Trackpad / Keyboard | ✅ | AlpsHID + VoodooPS2 |
| External Display Boot | ✅ | Direct USB-C DP Alt Mode, no MST |
| Sleep / Wake | ⚠️ | Not fully stressed, HibernationFixup included |

---

## ⚠️ Notes

*: The included serial, MLB, UUID, and ROM are jokes. Replace them if you need iMessage, FaceTime, or purchase history.

*: Do NOT re-apply OCLP Wi-Fi or Audio root patches. This setup uses the native Wi-Fi stack plus SimpleHDA.

*: Before a macOS update, remove `-btleadv` from boot-args, reboot once, then restore it. BTLEAdvFixup patches `bluetoothd` in memory.

**Install [This PKG](https://github.com/b00t0x/WhateverXe-Graphics/releases) to have Full Qe/Ci and Metal**

---

## 📋 Requirements

> [!WARNING]
> This EFI is **not plug-and-play**.
> You should understand how OpenCore works, editing `config.plist`, SMBIOS, and kext order.

---

## 🛠️ Post-Install

### 🧬 1. Generate your own SMBIOS, if you need Apple services

⚠️ **The included IDs are jokes on purpose**

Steps:

1. Open GenSMBIOS
2. Select:

   ```
   MacBookPro16,2
   ```
3. Copy values into:
   `PlatformInfo -> Generic`

Required fields:

* SystemSerialNumber
* MLB
* SystemUUID
* ROM (your MAC address without colons)

Check your serial here:
https://checkcoverage.apple.com
It should say: **"Purchase Date not Validated"**

### 🔊 2. Do NOT apply OCLP Wi-Fi or Audio patches

* Wi-Fi is handled by ForbiddenItlwm on the native macOS stack
* Audio is handled by SimpleHDA 1.0.2

### 🔄 3. Reset NVRAM

On first boot:

* Open OpenCore picker
* Select **Reset NVRAM**
* Then boot into macOS

### 🔄 4. After macOS updates (Wont likely happen anytime soon lol)

* Remove `-btleadv`, reboot once, update, then restore `-btleadv`

---

## 🙌 Credits

* Dortania - OpenCore Install Guide
* Acidanthera - OpenCore, Lilu, WhateverGreen, AppleALC
* ForbiddenItlwm and BTLEAdvFixup - Native Wi-Fi and AWDL
* IntelBluetoothFirmware and BlueToolFixup - Intel Bluetooth
* WhateverXe team - Iris Xe graphics
* SimpleHDA - Audio
* Dell Latitude 5420 Hackintosh community

---

<p align="center">
  Made for the Dell Latitude 5420 community 🧠💻
</p>

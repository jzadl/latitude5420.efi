# Changelog

All notable changes to this EFI release are documented here.

## 1.0.0 - 2026-11-28

Initial repo-ready release of the working Dell Latitude 5420 / macOS Tahoe EFI.

### Added

- Replaced serial, MLB, UUID, and ROM in `EFI/OC/config.plist` with deliberately silly placeholder values.
- Full working kext set, including `SimpleHDA.kext` 1.0.2 at the request of the user.
- `docs/INSTALL.md` and `docs/VERIFICATION.md`.
- `assets/desktop.png` screenshot.
- `scripts/verify-checksums.sh`.
- `SHA256SUMS.txt` for integrity verification.

### Changed / tuned

- ForbiddenItlwm `0.7.0-alpha.4` Tahoe for native Wi‑Fi and AWDL-based AirDrop/AirPlay.
- BTLEAdvFixup `0.9.8` Tahoe with `-btleadv` for Intel Bluetooth LE advertising.
- IntelBluetoothFirmware `2.5.1` with BlueToolFixup `2.7.2`.
- WhateverXe `0.8.6` plus WhateverXe-Graphics `0.4.5` for Iris Xe graphics and direct DP Alt Mode output.
- SimpleHDA `1.0.2` with `alcid=54`, replacing VoodooHDA and OCLP audio root patches.
- `Booter > Quirks > DisableLinkeditJettison = true`.
- Kept AMFIAnchor, AMFIAnchorInjector, AMFIPass, `-amfipassbeta`, `csr-active-config=03080000`, `-allow3d`, `-disablegfxfirmware`, `-no_compat_check`, and `-btlfxallowanyaddr`.

### Removed / excluded

- `AirportItlwm.kext`, because it is incompatible with Tahoe's missing `IO80211FamilyLegacy`.
- `oldConfig.plist` and `config.plist.before-simplehda` from the published copy.
- OCLP Wi‑Fi and Audio root patches are not part of this EFI and must not be re-applied.

### Verified

- Wi‑Fi on `en0`, `LinkQuality = 100`, AWDL active on channel 149.
- AirDrop tested successfully with an iPad; AirPlay Receiver confirmed working.
- Bluetooth pairing and AirDrop advertising healthy.
- Audio through SimpleHDA without VoodooHDA.
- Internal 1920×1080 plus external 1920×1080 on direct USB‑C / DP Alt Mode.

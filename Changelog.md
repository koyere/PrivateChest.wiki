# 📜 Changelog

This page contains the version history of **PrivateChest Free**.

---

## 🔄 Version 1.6
_Released: 2025-04_

- Improved compatibility with Minecraft 1.20 – 1.21.5
- Better support for double chests
- Added cleanup command `/clearchests`
- Added `notify-on-access` option to alert owners when a chest is accessed
- Code optimizations and performance improvements

---

## 🔄 Version 1.5
_Released: 2024-12_

- New configuration options:
  - `prevent-break`
  - `prevent-access-without-unlock`
- Added support for `messages.yml` (customizable messages)
- Added `privatechest.bypass` permission
- Bug fixes related to password verification

---

## 🔄 Version 1.4
_Released: 2024-09_

- Added `/privatechest reload` command
- Added support for colored messages using `&` codes
- Configurable password length
- Internal data structure cleanup

---

## 🔄 Version 1.3
_Released: 2024-06_

- Plugin migrated to Java 17
- Support for Minecraft 1.19.x and Paper/Purpur
- Minor command parsing improvements

---

## 🔄 Version 1.2
_Released: 2024-03_

- Fixed bug with unlocking chests in specific Y levels
- Improved message clarity for wrong-password attempts
- Added auto-protection when a chest is locked

---

## 🔄 Version 1.1
_Released: 2024-01_

- Added compatibility with Minecraft 1.18.x
- Improved file handling for config and messages
- Added first-pass YAML validation on load

---

## 🔄 Version 1.0
_Released: 2023-11_

- Initial release of PrivateChest Free
- Basic support for:
  - `/lockchest`
  - `/unlockchest`
- Protection for single and double chests
- Password-based locking system
- Data stored in `data.yml`

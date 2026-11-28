# CoreFW BLE HID prototype

Independent project based on Espressif's ESP-IDF BLE HID example. It does not modify either existing CoreFW firmware repository. See [docs/BLUETOOTH_HID.md](docs/BLUETOOTH_HID.md) for the BLE setup and current application behavior.

- Target: ESP32-D0WD-V3, ESP-IDF 5.5.6.
- BLE advertising name: `Kbd`.
- The board's CP2102 cable is a USB-to-serial programming interface, not USB HID.
- NVS must be preserved; do not use `erase_flash`. The app refuses to erase NVS if initialization fails.

**The source currently includes an automatic mouse-report task.** This document does not provide guidance for using simulated activity to bypass an unattended-session lock. For authorized interactive testing, prefer physical, user-triggered controls.

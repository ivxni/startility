## Startility — Wooting Serial Spoofer

Tools for changing the USB serial number on a Wooting 60HE keyboard (ARM-based).

### How It Works

1. Extracts the Wootility Electron app (`app.asar`)
2. Patches the firmware binary at address `0x0802C538` — replaces the serial format string with a literal serial number
3. Repacks the app and flashes via Wootility's offline troubleshoot mode
4. Restores the original app after flashing

### Tools

| Script | Purpose |
|--------|---------|
| `spoof.py` | Main spoofer — end-to-end serial change |
| `wooting_hid.py` | D1DA HID protocol implementation (ping, version, serial, bootloader) |
| `firmware_serial_patcher.py` | Intel HEX firmware patching |
| `check_serial.py` | Read current serial from device |
| `cdp_*.py` | Chrome DevTools Protocol automation for Wootility |

### Tech Stack

- **hidapi** — USB HID communication
- **intelhex** — Intel HEX firmware parsing
- **Node.js (npx asar)** — Electron app extraction/repacking

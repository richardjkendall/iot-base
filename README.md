# iot-base

Bootstrap firmware for ESP8266 devices (built for the ESP-01) managed by
[iot-hub](https://github.com/richardjkendall/iot-hub). Flash it onto a blank
module once over serial; from then on the device is set up through a Wi-Fi
portal and gets its real application firmware from the hub over the air.
There are no credentials in the code.

## What it does

**No saved config (first boot):**

1. Starts an access point `ESP-SETUP-<last 6 hex of MAC>`, password `configure`,
   with a captive portal at `http://192.168.4.1`.
2. The page shows the device's MAC and lets you pick a Wi-Fi network (or type
   one), enter its password (blank = open network) and the hub's address and
   port.
3. Saves them to `/config.json` on LittleFS and reboots.

**Config saved:**

1. Connects to Wi-Fi.
2. Calls the hub's `GET /update` (standard `ESPhttpUpdate` protocol, reporting
   its version). If the hub has an application image assigned to this MAC, the
   device downloads it, flashes it and reboots into it.
3. Otherwise it keeps checking every 60 seconds.

**Wi-Fi unreachable at boot:** the setup portal comes back, pre-filled with the
saved settings (leave the password blank to keep the saved one). If nobody uses
it for 5 minutes it reboots and tries Wi-Fi again, so a router outage recovers
on its own. In normal operation, 15 failed reconnects in a row trigger a reboot.

## The `/config.json` contract

Application firmware should read the same file rather than compiling in
credentials:

```json
{ "wifi_ssid": "...", "wifi_password": "...", "api_server": "host-or-ip", "api_port": 80 }
```

It must be built with the **same flash layout** (`eesz=1M64`: 1 MB flash, 64 KB
LittleFS) so it finds the same LittleFS partition. That layout leaves room for
OTA images up to roughly 470 KB.

## Building and flashing

Needs `arduino-cli` (or Arduino IDE 2, whose bundled copy is used
automatically), the ESP8266 core and ArduinoJson (`make deps` installs them).

| Command | |
|---|---|
| `make` | Build `build/iot-base.ino.bin` |
| `make flash` | Build and upload over serial (keeps any saved `/config.json`) |
| `make factory` | Erase the whole chip, then upload – a real factory reset |
| `make monitor` | Serial monitor at 115200 |
| `make ports` | List serial ports |

The serial port is auto-detected (`/dev/cu.usbserial-*` etc.); override with
`PORT=/dev/cu.xxx`. On a plain ESP-01 USB adapter, hold GPIO0 low at power-up
to flash, and replug to boot afterwards (the adapter can't reset the chip).

## Hardware notes (original ESP-01)

- EN, RST and GPIO0 need 10 kΩ pull-ups to 3.3 V – the original module has
  none (the ESP-01S does). GPIO2 must also be high at boot; a pull-up there is
  optional in practice but cheap insurance.
- Put a bulk capacitor (100–470 µF) right at VCC/GND. Without it the supply dips
  during Wi-Fi start-up or OTA flashing and the module resets – an OTA can loop,
  re-downloading forever.
- The 3.3 V supply should handle ≥ 500 mA peaks.

## Next steps

Register the device on the hub with its config and an application image (see
the [iot-hub README](https://github.com/richardjkendall/iot-hub#device-lifecycle)).

## License

MIT – see [LICENSE](LICENSE).

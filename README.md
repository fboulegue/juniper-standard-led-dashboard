# Juniper Standard LED Dashboard

[![ESPHome](https://img.shields.io/badge/ESPHome-ESP32-blue.svg)](https://esphome.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

ESPHome configuration for an **M5Atom** that controls retrofit ambient LED lighting in the **Tesla Model Y Juniper (Standard)** by passively listening to vehicle CAN-bus signals.

---

## Features

- **Passive CAN-Bus Listening (`500 kbit/s`, `LISTENONLY`)** — reads vehicle state without transmitting any CAN frames.
- **Side-Aware Door & Turn Signal Effects** — breathing door-open animation and independent left/right amber turn-signal feedback (`LED 0 = right`, `LED 1 = left`).
- **Local Web Interface** — configure steady and door-open RGB colors directly on the device (`web_server` v3, local assets).
- **Automatic Inactivity Timeout** — turns off LEDs after 2 minutes without seat occupancy, door, or indicator activity.
- **Fallback Hotspot** — opens `Tesla LED Hotspot` at `192.168.4.1` if the configured Wi-Fi network is unreachable.

## Repository Contents

| Path | Description |
| --- | --- |
| `m5atom-led-control.yaml` | Complete ESPHome configuration for M5Atom (`esp-idf`) |
| `secrets.yaml.example` | Template for local Wi-Fi credentials |
| `docs/Einbau des Tesla Y Premium Ambilight in das Model Y Standard 2.pdf` | Installation guide (German) |

## Hardware & Pinout

| Function | GPIO | Notes |
| --- | ---: | --- |
| CAN TX | `GPIO32` | Connected to transceiver (bus remains `LISTENONLY`) |
| CAN RX | `GPIO19` | 500 kbit/s passive CAN RX |
| Internal M5Atom LED | `GPIO27` | Status indicator |
| External LED Strip | `GPIO26` | 2x WS2812 (`LED 0 = right`, `LED 1 = left`) |

### Monitored CAN IDs

| CAN ID | Signal | Usage |
| --- | --- | --- |
| `0x102` | Left doors | Door open / closed state (`x[0] != 0x22`) |
| `0x103` | Right doors | Door open / closed state (`x[0] != 0x22`) |
| `0x3F5` | Turn signals | Left (`0x0C`) and right (`0x03`) indicator bitmasks |
| `0x3C2` | Seat occupancy | Resets the 2-minute inactivity timeout |

## Setup & Flashing

1. Create `secrets.yaml` from the template:
   ```bash
   cp secrets.yaml.example secrets.yaml
   ```
2. Edit `secrets.yaml` with your Wi-Fi SSID and password (`secrets.yaml` is git-ignored).
3. Validate the configuration:
   ```bash
   esphome config m5atom-led-control.yaml
   ```
4. Build and flash to the M5Atom:
   ```bash
   esphome run m5atom-led-control.yaml
   ```

## Safety

- The CAN controller runs strictly in `LISTENONLY` mode and never transmits frames onto the vehicle bus.
- Work on vehicle wiring and retrofits is at your own risk. Disconnect power safely before installation and follow the installation guide in `docs/`.

## License

MIT — see [LICENSE](LICENSE).

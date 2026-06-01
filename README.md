# XIAO ESP32-C6 Motion Sensor — ESPHome Configuration

Personal ESPHome configuration for a XIAO ESP32-C6 based mmWave (LD2412) presence sensor. Originally I had been using the xaio esp32-c3 with modified code from Screek. Credit to his code which led me to trying to create my own version for the C6 once my C3 devices failed and I was forced to use the devices I had on hand.
Please note that I had some help with this code from Claude. Upon trying to compile the code for the first time using ESP-IDF, I ran into an error or two that I couldnt figure out how to fix. It is noted below what specifically was fixed. The parts of the code containing C++ and lambda functions are from claude. I provided the base yaml config to work with.
## Hardware

| Component | Details |
|-----------|---------|
| MCU | Seeed Studio XIAO ESP32-C6 |
| Presence Sensor | LD2412 or LD2412S mmWave Radar |
| Light Sensor | BH1750 Illuminance |
| Board | Seeed Studio Xaio ESP32-C6 |

## Pinout (XIAO ESP32-C6)

| Pin | Function |
|-----|----------|
| GPIO16 (D6) | LD2412S UART TX |
| GPIO17 (D7) | LD2412S UART RX |
| GPIO22 (D4) | BH1750 I2C SDA |
| GPIO23 (D5) | BH1750 I2C SCL |
| GPIO15 | Onboard status LED |
| GPIO18 | Red info LED |
| GPIO0 | Boot control |

## Entities Exposed to Home Assistant

**Presence / Motion:**
- Presence (binary) — any target detected
- Moving Target (binary)
- Still Target (binary)
- Moving Distance (cm)
- Still Distance (cm)
- Move Energy
- Still Energy

**Environment:**
- BH1750 Illuminance (lux)
- LD2412S Light (raw)

**Diagnostics:**
- ESP Temperature
- ESP Uptime
- ESP Free Memory
- ESP CPU Speed
- RSSI
- ESP IP Address
- ESP MAC
- LD2412S Firmware Version
- LD2412S MAC Address
- ESP Reset Reason

**Controls:**
- ESP Reboot (button)
- LD2412S Reboot (button)
- LD2412S Factory Reset (button)
- LD2412S Query Params (button)
- LD2412S Bluetooth (switch)
- L13 Factory Reset (switch)
- Red Info Light (light)

## Known Issues / Workarounds

**ESPHome 2026.5.1 + ESP-IDF 5.5.4 build error:**  
GCC 14.2 rejects an implicit `uint8_t → uart_port_t` cast in ESPHome's UART component. Fixed with `-fpermissive` build flag until ESPHome patches it:
```yaml
platformio_options:
  build_flags: "-fpermissive"
```
Claude fixed this error.
## Requirements

- ESPHome 2026.5.1 or newer
- Home Assistant

## Secrets

All credentials are stored in `secrets.yaml` (excluded from this repo). Required keys:

```yaml
wifi_ssid: ""
wifi_password: ""
api_key: ""
ota_password: ""
ap_password: ""
```

## License

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)  
Non-commercial use only with attribution.  
https://creativecommons.org/licenses/by-nc/4.0/

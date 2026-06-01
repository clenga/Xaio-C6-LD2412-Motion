# Changelog

## v1.0 - 2026-05-30
### Initial Release
- ESPHome configuration for XIAO ESP32-C6 + LD2412S mmWave presence sensor
- BH1750 illuminance sensor integration
- Presence, moving target, and still target binary sensors
- Moving and still distance + energy sensors
- Full diagnostic entity set (temperature, uptime, memory, RSSI, reset reason)
- LD2412S controls: reboot, factory reset, query params, bluetooth toggle
- improv_serial and esp32_improv for streamlined provisioning
- Web server on port 80 for local access
- safe_mode disabled to prevent interference with normal boot cycle
- Workaround for ESPHome 2026.5.1 + GCC 14.2  build error from -fpermissive flag
- All credentials managed via secrets.yaml and redacted (must include your own api, ota, ap_password credentials for the yaml to work.

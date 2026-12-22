# Source Code Directory

> **Status:** No firmware source code (`.ino`, `.cpp`, `.h`, or web dashboard HTML/CSS/JS) was included in the uploaded 26-page project report. In accordance with repository accuracy guidelines, **no firmware or pin assignments have been invented.**

## Intended Firmware Responsibilities (Report Appendices G, H, K, and L)

When the verified project firmware is uploaded to this directory, it should be checked against the following documented requirements:

1. **Board Match (Appendix G.5):** Confirm whether the target board is **ESP32 DevKit V1 (30-pin)** or **ESP32-C3** (referenced in Fig. 4.1 caption).
2. **Pin Assignment Schedule (Appendix G.3):** Document exact GPIO mappings for MQ-7, MQ-135, MAX9814 (using `ADC1` pins to avoid Wi-Fi `ADC2` conflicts; note `GPIO34` & `GPIO35` are input-only on classic ESP32), DHT11, status LEDs, and buzzer.
3. **Sensor Initialization & Fault Handling (Appendices F.5, G.4, L.4):** Detect missing, stale, or invalid readings and surface them as *fault/unavailable* — never defaulting to `SAFE`.
4. **Baseline & Decision Logic Truth Table (Appendix L.1–L.3):** Explicitly define the *"gas rise"* baseline calculation, sampling/averaging window, exact `= 250` boundary, combined gas/temperature priority, and buzzer pattern (`continuous / intermittent / event-based`).
5. **Local Wi-Fi Access Point & Dashboard (Appendix K):** Document SSID/AP configuration (redact sensitive credentials if any), refresh interval, prominent `SAFE / CAUTION / DANGER` banner, live knock alert banner, and recommended last-update / stale-connection warning.

## Recommended Upload Checklist

- [ ] Main sketch / firmware folder (PlatformIO or Arduino IDE project)
- [ ] Exact pin-to-component mapping table
- [ ] Libraries and versions used
- [ ] Build/flash instructions tested on the physical board
- [ ] Removal of any hardcoded personal passwords or credentials before public push

# Working Principle & Decision Logic

This document summarizes the intended operating flow, signal path, local dashboard behaviour, and prototype status-indication logic strictly as described in the 26-page project report ([`../Report/Rescue_Probe_Kit_Project_Report.pdf`](../Report/Rescue_Probe_Kit_Project_Report.pdf)), Chapters 2–3 and Appendices B, H, K, and L.

---

## 1. End-to-End Operating Sequence (Appendix B)

1. **Probe Placement (B.1)**  
   The operator remains outside the suspected rubble void holding the control box, and carefully places the tethered sensor head at an accessible opening under the direction of responsible rescue personnel. The probe must **not** be used to push, lift, or disturb structural debris.

2. **Sensing Stage (B.2)**  
   - Surrounding air diffuses through the ~3 mm enclosure openings to the **MQ-7** (CO screening) and **MQ-135** (broader air-quality screening) elements.
   - The **DHT11** records local temperature and relative humidity near the probe head.
   - The **MAX9814** AGC microphone detects acoustic-level changes (such as faint knocks or tapping sounds) while dampened against handling noise by an acoustic foam windscreen.
   - *Important:* All readings reflect local conditions **only at the probe head**, not across an entire collapsed structure.

3. **Signal Conditioning & Processing Stage (B.3, Appendix H)**  
   - Analog gas responses, the analog acoustic signal, and digital temperature/humidity data travel over the ~1.5 m **Cat5 twisted-pair tether** to the external control box.
   - **Voltage-divider networks (`10 kΩ / 10 kΩ`)** scale MQ analog outputs from up to ~5 V down to ~2.5 V nominal so ESP32 ADC input limits (3.3 V max) are respected.
   - The **ESP32 microcontroller** is intended to sample inputs consistently on **ADC1** pins (`GPIO32`, `GPIO34`, `GPIO35` candidates), verify reading validity, and apply prototype decision rules.
   - *Filtering Note (Appendix H.3):* No specific moving-average, median, or event-window filter is claimed here because firmware source code was not included in the report.

4. **Local Indication & Wireless Communication Stage (B.4, Appendix K)**  
   - The control box drives **onboard LEDs** and a **buzzer** for immediate status indication.
   - The ESP32 operates as a standalone **local Wi-Fi access point (Soft-AP)** hosting a web dashboard accessible by any nearby phone, tablet, or laptop browser — **no external internet connection required**.
   - If the wireless link drops, operators must **not** assume live readings are still being transmitted; a stale screen must never be relied upon as current data.

5. **Decision Support Boundary (B.5)**  
   - The system acts solely as a **preliminary screening aid**.
   - An acoustic spike is **not** proof of a trapped survivor.
   - A low gas-sensor reading is **not** proof of breathable air.
   - Final interpretation and entry decisions belong strictly to trained responders using certified instruments and approved procedures.

---

## 2. Prototype Three-State Decision Logic (Table 3.1 & Appendix L)

The report reproduces the following **prototype decision settings**:

| Prototype State | Gas Rise | Temperature | Intended Communication |
| :--- | :---: | :---: | :--- |
| **SAFE** | `< 250` | `< 38 °C` | Green indicator / low screening change |
| **CAUTION** | `> 250` | `≥ 38 °C` | Amber indicator / elevated response — investigate |
| **DANGER** | `> 600` | `≥ 48 °C` | Red indicator / high screening response — alert |

### Mandatory Disclaimer
These thresholds are **project-specific prototype settings only**. They are **NOT**:
- parts-per-million (ppm) gas concentrations,
- certified occupational exposure limits (e.g., OSHA/NIOSH/IDLH),
- universal rescue-entry safety criteria.

### Ambiguities Requiring Mentor & Firmware Review (Appendix L.2–L.4)

Before finalizing firmware or publishing performance claims, the team must resolve and document the following in a written truth table approved by the faculty mentor:

1. **Exact Boundary Value:** Gas rise **exactly equal to `250`** is not covered by `< 250` or `> 250`.
2. **Combined-Condition Priority:** The report does not state how conflicting sensor states are resolved — for example, `Gas Rise > 600` while `Temperature < 48 °C`, or `Gas Rise < 250` while `Temperature ≥ 48 °C`.
3. **Undefined Baseline & Units:** The term *"gas rise"* implies subtracting a reference baseline, yet no baseline calculation formula, warm-up lock period, sensor unit (raw 12-bit ADC counts vs. scaled units), or calibration curve is documented.
4. **Humidity Exclusion:** DHT11 humidity is collected for context but has no rule in Table 3.1.
5. **Invalid / Faulty Sensors:** Disconnected sensors, failed initialization, or implausible values must **never** default to `SAFE`; they should trigger a visible `SENSOR FAULT` / `UNAVAILABLE` state.
6. **Acoustic Event Alert Mapping:** Table 3.1 covers only gas rise and temperature; how MAX9814 knock alerts interact with the dashboard state and buzzer pattern must be specified directly from the implemented firmware.

---

## 3. Recommended Operating Practice for Acoustic Screening (Appendix E.4)

- Keep the probe head and Cat5 tether **as still as practicable** during listening intervals.
- Pause unnecessary conversation and nearby machinery where safe and operationally feasible.
- Log the timestamp and surrounding circumstances of each acoustic alert.
- Repeat an observation before treating an isolated spike as meaningful.

---

## 4. Local Wi-Fi Dashboard Information Hierarchy (Appendix K.2)

1. **Primary Display:** Overall prototype state (`SAFE`, `CAUTION`, or `DANGER`) with a clear disclaimer that it is *not* an official safety certification.
2. **Event Highlight:** Live acoustic knock / event alert notifications.
3. **Supporting Data:** Underlying sensor readings (labelled clearly as relative/raw responses unless formally calibrated), sensor-fault indicators, and ideally a *last-updated* timestamp to warn against stale connections.

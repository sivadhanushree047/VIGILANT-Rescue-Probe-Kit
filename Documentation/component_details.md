# Hardware Component Details

All details in this document are derived strictly from the 26-page project report ([`../Report/Rescue_Probe_Kit_Project_Report.pdf`](../Report/Rescue_Probe_Kit_Project_Report.pdf)), Chapters 2–4 and Appendices C–J. Unspecified ratings, part revisions, or exact pin numbers are explicitly marked as **to be verified against the physical hardware**.

---

## Summary Table

| Component | Qty | Category | Role in Prototype | Estimated Cost | Verification Status |
| :--- | :---: | :--- | :--- | :---: | :--- |
| ESP32 DevKit V1 (30-pin)\* | 1 | Controller / Wi-Fi | Sensor reading, decision logic, LED/buzzer control, Soft-AP dashboard | ₹450 | \*Board mismatch vs. ESP32-C3 caption (Appendix G.5) |
| MQ-7 Gas Module | 1 | Gas Screening | Carbon monoxide (CO) related screening response | (₹280 combined) | Module revision, heater supply & calibration pending |
| MQ-135 Gas Module | 1 | Gas Screening | Broader air-quality / potentially hazardous fumes response | (combined above) | Baseline, cross-sensitivity & calibration pending |
| MAX9814 Microphone Amplifier | 1 | Acoustic Sensing | AGC microphone for knock/tap & acoustic spike detection | ₹180 | Gain setting, bias voltage & detection range pending |
| DHT11 Sensor | 1 | Environmental | Local temperature & relative humidity context | ₹80 | Pull-up resistor, validity checks & pin pending |
| Cat5 Cable & Enclosures | Set | Mechanical / Tether | ~1.5 m flexible twisted-pair tether + diffusive housing | ₹100 | Wire-pair map & strain relief to inspect |
| Passives, Buzzer, LEDs & Board | Set | Conditioning / Alerts | Two `10 kΩ / 10 kΩ` dividers, status LEDs, buzzer, perfboard/breadboard | ₹190 | Exact resistor tolerance & LED/buzzer pins pending |
| **Total (Table 4.1)** | — | — | **Prototype hardware estimate** *(power source not listed)* | **₹1,280** | Power source/battery not included in BOM |

---

## 1. ESP32 Microcontroller (`ESP32 DevKit V1, 30-pin`)*

- **Documented Role (Sec. 2.3, Appendix G.1):** Central microcontroller unit that reads sensor inputs, executes the prototype decision logic, drives onboard LED/buzzer indicators, and hosts the local Wi-Fi access point and web dashboard.
- **Analog Input Constraints (Sec. 3.2, Appendix G.2–G.3):**
  - Operating ADC input ceiling: **3.3 V** (cannot accept raw ~5 V MQ outputs directly).
  - Report names **ADC1-capable pins `GPIO32`, `GPIO34`, and `GPIO35`** to avoid `ADC2` conflicts when Wi-Fi is active.
  - On standard ESP32 variants, **`GPIO34` and `GPIO35` are input-only** pins (cannot drive LEDs, buzzers, or bidirectional lines).
  - **Open Item:** No complete sensor-to-GPIO pin table is given in the report.
- **Board Identity Discrepancy (Appendix G.5):**
  - The BOM and main text specify **ESP32 DevKit V1 (30-pin)**.
  - The caption placeholder for **Figure 4.1** (page 10) refers to an **ESP32-C3 environmental monitoring dashboard**.
  - *Action Required:* Confirm the exact board mounted in the prototype. An ESP32-C3 has a completely different GPIO and ADC pin layout than an ESP32 DevKit V1.

---

## 2. MQ-7 Carbon Monoxide Screening Sensor

- **Documented Role (Appendix C):** Provides a carbon-monoxide-related screening channel inside the probe head. Because CO is colourless and odourless, this sensor is included to flag air-response shifts requiring attention.
- **Measurement Principle (Appendix C.2):** Metal-oxide (MOX) sensing element whose electrical resistance changes in the presence of target gases. Its analog output is a **relative sensor response**, *not* an automatically calibrated ppm concentration.
- **Warm-Up & Calibration (Appendix C.3):**
  - Requires proper heater operation and stabilization before readings are meaningful.
  - No calibration curve or calibration certificate is included in the report.
- **Electrical Interface Note:** Output can reach approximately **5 V**, so a `10 kΩ / 10 kΩ` voltage divider is specified between MQ-7 analog out and the ESP32 ADC input.
- **Inspection Points (Appendix C.4):** Confirm exact module markings, heater/supply voltage requirements, output range, warm-up cycle, and divider protection before any supervised test.
- **Limitation:** Not a certified CO detector or occupational exposure monitor.

---

## 3. MQ-135 Air-Quality Screening Sensor

- **Documented Role (Appendix D):** Observes broader air-quality changes and potentially hazardous fumes, complementing the MQ-7 with a second gas-response channel.
- **Measurement Principle & Cross-Sensitivity (Appendix D.2):** Metal-oxide sensor whose resistance responds to mixed gases and ambient factors. Output is affected by **humidity, temperature, sensor ageing, heater stabilization, and cross-sensitivity**.
- **Using Together with MQ-7 (Appendix D.3):** Agreement between MQ-7 and MQ-135 may prompt further investigation but does **not** identify or quantify a specific contaminant. Disagreement should be treated as uncertain data and verified using approved instruments.
- **Electrical Interface Note:** Like MQ-7, its analog output can reach ~5 V and requires `10 kΩ / 10 kΩ` voltage-divider conditioning before reaching the ESP32.
- **Limitation:** Cannot declare any confined space safe for entry.

---

## 4. MAX9814 Microphone Amplifier (AGC)

- **Documented Role (Appendix E):** Captures acoustic-level changes near the sensor head — specifically aimed at flagging faint knocks, tapping patterns, or sudden sound events inside rubble voids.
- **Automatic Gain Control (AGC):** Helps compress loud fluctuations and amplify quieter sounds, making faint tapping easier to observe.
- **Acoustic Isolation (Sec. 2.5, Appendix J.4):** An **acoustic foam windscreen** is specified around the microphone to reduce handling-related vibration noise. The foam must not block the microphone aperture or excessively dampen incoming sound.
- **Noise Sources (Appendix E.3):** Handling vibration, cable movement, wind, nearby machinery, responder conversation, and impacts on the enclosure can trigger false positives.
- **Limitation:** Does not identify human speech or triangulate exact survivor location. No measured sensitivity, specificity, range, or validated knock-recognition rate is provided in the report.

---

## 5. DHT11 Temperature and Humidity Sensor

- **Documented Role (Appendix F):** Provides local **temperature** and **relative humidity** context near the probe head.
- **Usage in Decision Logic (Appendix F.2–F.3):**
  - Temperature is referenced in Table 3.1 prototype thresholds (`< 38 °C`, `≥ 38 °C`, `≥ 48 °C`) — these are project settings only, not certified hazard limits.
  - Humidity is **contextual** (important because moisture influences MOX gas sensors); Table 3.1 defines **no** humidity-based verdict rule.
- **Placement & Data Quality (Appendix F.4–F.5):** Position to sample surrounding air rather than touching warm surfaces/heaters; protect from water and heavy dust. Failed, stale, or implausible readings must be surfaced as *unavailable*, not treated as normal.

---

## 6. Cat5 Tether & Sensor Enclosure

- **Tether (Sec. 3.2, 3.5, Appendix J.1–J.2):**
  - **~1.5 m flexible Category 5 (Cat5) Ethernet cable** connecting the sensor head to the external control box.
  - Chosen instead of a rigid pole to negotiate tight, accessible openings.
  - Twisted pairs are intended to help reduce signal interference; **exact wire-pair assignments** are not documented and must be verified against physical wiring.
  - Route to avoid sharp bends, snagging, and terminal tension.
- **Diffusive Sensor Enclosure (Sec. 3.5, Appendix J.3):**
  - Houses MQ-7, MQ-135, DHT11, and MAX9814.
  - Features **~3 mm intake openings** to let surrounding air diffuse to the gas sensors while shielding the sensor cans from accidental contact.
  - Openings must never be obstructed by tape, foam, or debris.

---

## 7. Voltage-Divider Networks (`10 kΩ / 10 kΩ` ×2)

- **Purpose (Appendix I.1):** Step down potentially 5 V analog outputs from MQ-7 and MQ-135 into the safe input range of the ESP32 ADC (max 3.3 V).
- **Nominal Calculation (Appendix I.2):**

$$
V_{\text{out}} = V_{\text{in}} \times \frac{R_2}{R_1 + R_2} = 5\,\text{V} \times \frac{10\,\text{k}\Omega}{10\,\text{k}\Omega + 10\,\text{k}\Omega} = 2.5\,\text{V}
$$

- **Pre-Power Check (Appendix I.3–I.4):** Measure actual resistor values, identify midpoint node, verify solid **common ground (GND)** reference, and measure $V_{\text{out}}$ with a multimeter *before* connecting to an ESP32 pin.
- **Protection Boundary (Appendix I.5):** A passive divider alone does **not** supply power regulation, reverse-polarity protection, overcurrent/short-circuit protection, or ESD protection.

---

## 8. Onboard Status LEDs & Buzzer

- **Documented Role (Sec. 2.1, 2.3, Appendix K.3):** Provide immediate local visual (traffic-light LEDs) and audible (buzzer) feedback mirroring the three-state status (`SAFE`, `CAUTION`, `DANGER`) and/or acoustic alerts on the control box.
- **Unspecified Details:** Exact GPIO pin assignments, current-limiting resistor values for LEDs, active vs. passive buzzer type, driver transistor (if required), and exact buzzer cadence (continuous / intermittent / event-based) are not specified in the report and must be confirmed from the actual circuit and firmware.

---

## 9. Missing BOM Item: Power Supply

Appendix M.5 explicitly notes that **no battery, power bank, or regulated DC supply** is itemized in Table 4.1 (₹1,280 total). When finalizing the hardware documentation, record the exact power source, voltage/current rating (accounting for MQ sensor heater draw), and measured runtime.

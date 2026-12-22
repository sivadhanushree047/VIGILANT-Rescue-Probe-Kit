# Implementation Methodology, Verification Plan & Report Audit

This document consolidates the **24-hour build workflow**, **physical integration checklist**, **proposed verification plan** (not yet executed), **risk assessment**, **maintenance/troubleshooting notes**, and the **complete audit of discrepancies** found in the 26-page project report ([`../Report/Rescue_Probe_Kit_Project_Report.pdf`](../Report/Rescue_Probe_Kit_Project_Report.pdf)).

---

## 1. 24-Hour Fusion Hackathon Build Workflow (Table 3.2)

*Hackathon Schedule:* `04 December 2026, 2:00 P.M. – 05 December 2026, 2:00 P.M.`

| Time Window | Phase | Documented Activity |
| :---: | :--- | :--- |
| **0–2 hours** | Setup | Verify bill of materials and embedded development toolchain. |
| **2–6 hours** | Bring-up | Sensor heater burn-in and initial serial communication checks. |
| **6–14 hours** | Firmware | Develop the local Wi-Fi web interface and assemble the 1.5 m Cat5 tether. |
| **14–18 hours** | Tuning | Carry out controlled stimulus checks and sensor baseline zeroing. |
| **18–24 hours** | Demonstration | Prepare the collapse demonstration rig and final project presentation. |

---

## 2. Physical Integration & Pre-Power-Up Checklist

Derived from Section 3.5 and Appendices I–J:

- **Tether:** ~1.5 m flexible Cat5 cable; avoid sharp bends, snagging, and mechanical strain on solder joints/terminals. Confirm actual twisted-pair wire assignments.
- **Enclosure:** Ensure **~3 mm air-intake openings** are clear of tape, foam, or debris so ambient air can reach MQ-7 and MQ-135 elements.
- **Acoustic Foam:** Confirm windscreen sits around the MAX9814 without sealing off the microphone opening or causing excessive damping.
- **Electrical Inspection (Before Power-Up):**
  - Visually inspect polarity, solder joints, jumper wires, insulation, and cable continuity with power disconnected.
  - Measure `10 kΩ / 10 kΩ` divider resistors with a multimeter.
  - Confirm **common ground (GND)** continuity between sensor modules, voltage dividers, and ESP32.
  - Measure divider midpoint voltage $V_{\text{out}}$ under operating conditions and verify it does **not** exceed ESP32's 3.3 V input limit *before* attaching the ESP32 pin.

---

## 3. Proposed Verification & Test Plan (Appendix M)

> **Status:** The tests below are **proposed** supervised verification steps reproduced from Appendix M. They are **NOT** represented as completed tests. No experimental datasets are reported in the uploaded 26-page PDF.

| Test Area | Procedure Summary | Record Required |
| :--- | :--- | :--- |
| **M.2 Visual & Electrical Inspection** | Check board markings, polarity, joints, insulation, divider resistors, cable continuity, and divider $V_{\text{out}}$ before connecting ADC pins. | Measured voltages & photo ID |
| **M.3 Sensor Initialization** | Power in a clean, ventilated setting; allow MOX warm-up; confirm plausible DHT11 readings and MAX9814 response to controlled sound. | Stabilization time & raw readings |
| **M.4 Functional Checks** | Use safe, repeatable acoustic stimuli at logged distances/orientations; check false triggers from handling noise. **Do not release hazardous gases.** | Stimulus, distance, response |
| **M.5 Dashboard & Endurance** | Check Soft-AP startup, client connection, live refresh, indicator sync, restart recovery, and battery runtime (if battery-powered). | Connection range, uptime & power source |
| **M.6 Acceptance** | Define pass/fail criteria *before* testing; record failed or inconclusive trials honestly without claiming field readiness. | Signed supervisor sheet |

### Observation Record Template (Appendix N — Blank in Report)

Appendix N provides blank printable sheets capturing:
- **N.1 Identification:** Test ID, date/time, location, operator, supervisor, board marking, firmware version.
- **N.2 Pre-Test:** Power source & rating, divider values & measured $V_{\text{out}}$, cable condition/length, warm-up completed (Y/N), dashboard check (Y/N).
- **N.3 Trials Table:** Trial #, stimulus/condition, MQ-7 raw response, MQ-135 raw response, temperature/humidity, acoustic alert, displayed state.
- **N.4 Outcome:** Observed result, unexpected faults, corrective action, `PASS / FAIL / INCONCLUSIVE / NOT PERFORMED`, supervisor signature.

*Record Integrity Rule (N.5): Never populate observation sheets retrospectively with estimated values.*

---

## 4. Risk Assessment & Safe Demonstration Controls (Appendix O)

- **Structural Risk (O.1):** Never enter or disturb unstable rubble to deploy this prototype. Use a stable mock-up or open training rig for demonstrations.
- **Atmospheric Risk (O.2):** Do not use this kit to verify breathable air. Do not expose people to hazardous gases during testing.
- **Electrical Risk (O.3):** Disconnect power before modifying wiring; prevent exposed conductor shorts; use a suitable regulated supply.
- **Handling Risk (O.4):** Avoid cable trip/snag hazards and sharp bends.
- **Stop Conditions (O.5):** Halt demonstration immediately if wiring heats up, smoke appears, the enclosure is damaged, or readings behave erratically.

---

## 5. Maintenance, Troubleshooting & Storage (Appendix P)

| Symptom | Documented Likely Causes & Action |
| :--- | :--- |
| **Unstable gas readings (P.2)** | Insufficient warm-up, changing ambient conditions, loose wiring, ageing, contamination, or missing baseline. **Do not raise thresholds just to silence alerts.** |
| **No acoustic alert (P.3)** | Check mic orientation, connector continuity, power supply, firmware pin selection, or foam/enclosure obstruction. |
| **Dashboard unavailable (P.4)** | Verify ESP32 power, active Soft-AP SSID, client network connection, and local IP/URL. Log the fault before restarting. |
| **Storage (P.5)** | Power off, store clean and dry, protect tether from crushing, keep MOX modules away from corrosive vapours, liquids, or extreme heat. |
| **Service Log (P.6)** | Track component swaps, wiring edits, firmware updates, and calibrations; re-run verification checks after any change. |

---

## 6. Complete Report Audit & Discrepancies Flagged for Review

During preparation of this GitHub repository, the full 26-page PDF was audited against Appendix R (*Skilled-Officer Review Checklist*). The following items must be reviewed by Team VIGILANT and the faculty mentor before publishing publicly or finalizing academic grading:

| ID | Issue / Inconsistency | Report Location | Action Needed |
| :---: | :--- | :--- | :--- |
| **A1** | **Controller board mismatch:** Text/BOM specify **ESP32 DevKit V1 (30-pin)**, whereas Figure 4.1 caption cites an **ESP32-C3** dashboard. | pp. 8, 10, 16, 17 (Appendix G.5) | Verify actual hardware board and align report text, photos, diagrams, and firmware. |
| **A2** | **Missing photographs:** Page 10 says *"refer to original report"* for Figures 4.1 and 4.2 — neither photo is embedded in this 26-page PDF. | p. 10 | Provide original JPG/PNG photos for [`../Images/`](../Images/README.md). |
| **A3** | **Missing firmware source code:** No `.ino`, `.cpp`, `.h`, or web UI files were supplied. | Repo `Source_Code/` | Add verified firmware & pinout to [`../Source_Code/`](../Source_Code/README.md). |
| **A4** | **Incomplete GPIO mapping:** Report lists ADC1 options (`GPIO32`, `GPIO34`, `GPIO35`) without assigning which sensor uses which pin or specifying DHT11/LED/buzzer GPIOs. | p. 9, p. 17 (Appendix G.3) | Publish exact pin-to-component schedule verified against firmware. |
| **A5** | **Threshold logic ambiguities:** `= 250` edge case, combined gas/temperature priority, `"gas rise"` baseline/units, humidity rule, and buzzer cadence are unspecified. | p. 9 (Table 3.1), p. 20 (Appendix L) | Document exact firmware truth table & obtain mentor sign-off. |
| **A6** | **Power supply absent from BOM:** ₹1,280 total omits battery, USB power bank, or regulator. | pp. 10–11 (Table 4.1), p. 21 (Appendix M.5) | Specify power source, voltage/current rating, and measured endurance. |
| **A7** | **CSE team member omitted in narrative:** Title page & Appendix Q.1 list all 6 members (incl. **Sudeshna K — CSE, `26CS387`**), but Section 5.1 Conclusion and Appendix Q.2–Q.5 omit a CSE perspective subsection. | pp. 1, 11, 24–25 | Add Sudeshna K's specific technical contribution to README & final report. |
| **A8** | **No experimental datasets:** Appendix N test sheets are blank; no calibration, accuracy, repeatability, or wireless-range data are included. | pp. 10, 11, 21–22 | Execute Appendix M tests and log dated raw observations if claiming verified metrics. |
| **A9** | **Document formatting notes:** Pages 3–26 footer prints `"Page 1 of 1"`; Table of Contents uses internal numbering rather than PDF page numbers; Bonafide Certificate evaluation/STRIDE fields are blank. | pp. 2–26 | Optional cleanup before final academic PDF submission. |
| **A10** | **External reference images:** Reference #1 (*DVIDS Hub*) and Reference #2 (*Robocraze*) are listed as bibliography entries on p. 12. | p. 12 | Keep attribution clear; do not embed unrelated stock images as prototype photos. |

---

## 7. Skilled-Officer Review Checklist Summary (Appendix R)

- [ ] **R.1 Document consistency:** Title, team names, roll numbers, departments, mentor, hackathon dates, and controller model match across PDF, photos, README, and firmware.
- [ ] **R.2 Hardware verification:** Physical MQ-7, MQ-135, MAX9814, DHT11, ESP32 marking, 1.5 m tether, enclosure openings, and divider voltages inspected and measured.
- [ ] **R.3 Software verification:** Source code reviewed for pin map, sampling rate, error handling, resolved Appendix L truth table, Soft-AP settings, and LED/buzzer behaviour.
- [ ] **R.4 Evidence verification:** Photographs matched to prototype & date; test logs or demo videos verified separately.
- [ ] **R.5 Safety & claims:** No claim of certified rescue equipment, calibrated ppm accuracy, verified survivor detection, or safe-entry clearance without independent evidence.

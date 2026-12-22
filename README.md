<div align="center">

<img src="Images/project_banner.png" alt="Team VIGILANT — Rescue Probe Kit Banner" width="100%">

# RESCUE PROBE KIT
### Listen, Sense, and Screen Air Inside Collapsed Rubble

**Team VIGILANT** • *24-Hour Fusion Hackathon* • **KPR Institute of Engineering and Technology (Autonomous), Coimbatore**

[![Hackathon](https://img.shields.io/badge/Event-24--Hour_Fusion_Hackathon-0E7490?style=flat-square)](#2-project-overview)
[![Institution](https://img.shields.io/badge/Institution-KPRIET_Coimbatore-1D4ED8?style=flat-square)](#22-faculty-acknowledgement)
[![Controller](https://img.shields.io/badge/Controller-ESP32_DevKit_V1*-2563EB?style=flat-square)](#7-hardware-components-and-their-functions)
[![Est. Cost](https://img.shields.io/badge/Est._BOM-₹1%2C280_INR-16A34A?style=flat-square)](#17-bill-of-materials-and-estimated-cost)
[![Status](https://img.shields.io/badge/Status-Screening_Prototype_Concept-F59E0B?style=flat-square)](#19-limitations-and-safety-considerations)
[![License](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](LICENSE)

> **Primary Source of Truth:** All technical specifications, design choices, thresholds, cost estimates, and team details in this repository are grounded strictly in the [26-page Project Report (PDF)](Report/Rescue_Probe_Kit_Project_Report.pdf).  
> **Safety Notice:** This prototype is an educational engineering screening aid. It is **not** a certified gas detector, structural assessment tool, or life-safety rescue instrument.

</div>

---

## Table of Contents

1. [Project Title and Introduction](#1-project-title-and-introduction)
2. [Project Overview](#2-project-overview)
3. [Problem Statement](#3-problem-statement)
4. [Objectives](#4-objectives)
5. [Proposed Solution](#5-proposed-solution)
6. [System Architecture](#6-system-architecture)
7. [Hardware Components and Their Functions](#7-hardware-components-and-their-functions)
8. [Software and Technologies Used](#8-software-and-technologies-used)
9. [Working Principle](#9-working-principle)
10. [Three-Stage System Explanation](#10-three-stage-system-explanation)
11. [Sensor Integration](#11-sensor-integration)
12. [ESP32-Based Processing](#12-esp32-based-processing)
13. [Local Wi-Fi Dashboard](#13-local-wi-fi-dashboard)
14. [SAFE, CAUTION, and DANGER Status Indication](#14-safe-caution-and-danger-status-indication)
15. [Circuit and System Diagrams](#15-circuit-and-system-diagrams)
16. [Implementation Methodology](#16-implementation-methodology)
17. [Bill of Materials and Estimated Cost](#17-bill-of-materials-and-estimated-cost)
18. [Applications](#18-applications)
19. [Limitations and Safety Considerations](#19-limitations-and-safety-considerations)
20. [Future Scope](#20-future-scope)
21. [Team Contributions](#21-team-contributions)
22. [Faculty Acknowledgement](#22-faculty-acknowledgement)
23. [Reference to the Complete Project Report](#23-reference-to-the-complete-project-report)
24. [Items Flagged for Pre-Publication Review](#items-flagged-for-pre-publication-review)

---

## 1. Project Title and Introduction

**RESCUE PROBE KIT — *Listen, Sense, and Screen Air Inside Collapsed Rubble*** is a multidisciplinary student engineering project developed by **Team VIGILANT** during a **24-hour Fusion Hackathon** (`04 December 2026, 2:00 P.M. – 05 December 2026, 2:00 P.M.`) at **KPR Institute of Engineering and Technology (Autonomous)**, Arasur, Coimbatore – 641 407.

Following a structural collapse, responders face severe time pressure, restricted visibility, faint acoustic signals from trapped individuals, and potentially hazardous air inside enclosed rubble voids. The Rescue Probe Kit is designed as an **affordable, compact, cable-tethered screening prototype** combining acoustic event detection, dual gas-sensor screening, and temperature/humidity monitoring in a single probe connected to an external ESP32 control box and a local Wi-Fi dashboard.

---

## 2. Project Overview

| Attribute | Documented Details |
| :--- | :--- |
| **Project Title** | Rescue Probe Kit: Listen, Sense, and Screen Air Inside Collapsed Rubble |
| **Team Name** | Team VIGILANT (6 members across 5 engineering disciplines) |
| **Event** | 24-Hour Fusion Hackathon (`04–05 December 2026`) |
| **Institution** | KPR Institute of Engineering and Technology (Autonomous), Coimbatore |
| **Faculty Mentor** | Dr. R. Jagadeeswari, Assistant Professor, Dept. of Chemical Engineering |
| **Architecture** | 3-stage tethered pipeline (`Sensor Head` → `Control Box` → `Rescuer UI`) |
| **Core Controller** | ESP32 DevKit V1 (30-pin)\* *(see [board identity check](#items-flagged-for-pre-publication-review))* |
| **Sensors** | MQ-7 (CO screening), MQ-135 (air quality), MAX9814 (AGC mic), DHT11 (T/RH) |
| **Tether** | ~1.5 m flexible Cat5 twisted-pair cable |
| **Estimated Prototype Cost** | **₹1,280** *(power source/battery not included in BOM)* |
| **Documentation Status** | Design & report complete; firmware code, embedded photos & test datasets not included in PDF |

> \*The project report BOM and text specify an **ESP32 DevKit V1 (30-pin)**, whereas the Figure 4.1 caption placeholder on page 10 mentions an **ESP32-C3** dashboard. This discrepancy is flagged in Appendix G.5 and below for verification against the actual hardware.

### Quick Repository Navigation

- **Detailed Component Reference:** [`Documentation/component_details.md`](Documentation/component_details.md)
- **Operating Principle & Decision Logic:** [`Documentation/working_principle.md`](Documentation/working_principle.md)
- **Build Workflow, Verification Plan & Report Audit:** [`Documentation/implementation.md`](Documentation/implementation.md)
- **Diagrams:** [`Circuit_Diagrams/system_architecture.png`](Circuit_Diagrams/system_architecture.png) • [`Circuit_Diagrams/circuit_diagram.png`](Circuit_Diagrams/circuit_diagram.png)
- **Project Photographs Status:** [`Images/README.md`](Images/README.md)
- **Firmware Status:** [`Source_Code/README.md`](Source_Code/README.md)
- **Full 26-Page Report:** [`Report/Rescue_Probe_Kit_Project_Report.pdf`](Report/Rescue_Probe_Kit_Project_Report.pdf)

---

## 3. Problem Statement

When a building or structure collapses, people may become trapped in small voids beneath debris. Rescue teams must simultaneously locate potential survivors and screen whether air inside a cavity may be hazardous. The project report identifies **three core practical bottlenecks**:

1. **Acoustic Blindness:** Faint knocks or tapping sounds from trapped individuals may not be clearly heard by responders working outside the rubble amidst ambient noise.
2. **Toxic Void Air:** Carbon monoxide (CO) and other hazardous gases can accumulate inside enclosed voids without being visible or reliably detected by smell.
3. **High Equipment Cost:** Commercial search-and-rescue probes are often prohibitively expensive for local rescue teams, training units, and resource-constrained settings.

---

## 4. Objectives

The objectives defined in Chapter 1.2 of the project report are:

- Develop a **compact, multi-sensor probe** that can be introduced into tight, accessible rubble cavities using a flexible tether.
- Detect **acoustic spikes and possible survivor knocks** using a **MAX9814 automatic-gain-control (AGC) microphone**.
- Screen for **carbon monoxide and broader air-quality changes** using **MQ-7** and **MQ-135** gas sensor modules.
- Monitor **ambient temperature and humidity** using a **DHT11** sensor for environmental context.
- Process sensor inputs using an **ESP32 microcontroller** and present a simple **SAFE**, **CAUTION**, or **DANGER** indication.
- Provide **local wireless access** to a web dashboard with live knock alerts **without requiring an external internet connection**.
- Assemble an **affordable prototype** within the **24-hour hackathon framework**.

---

## 5. Proposed Solution

The Rescue Probe Kit separates the **sensing elements** (placed at an accessible opening in a void) from the **processing unit and operator** (kept outside the void) via a flexible **1.5 m Cat5 tether**:

- **Dual Gas Screening:** MQ-7 and MQ-135 provide two complementary metal-oxide gas-response channels for CO-related and broader air-quality/fume changes.
- **Acoustic Event Detection:** A MAX9814 microphone amplifier with Automatic Gain Control (AGC) captures sudden sound-level changes such as faint knocks.
- **Thermal & Humidity Context:** A DHT11 sensor measures local temperature and humidity near the probe head.
- **Local Alerting & Visualization:** Onboard LEDs, a buzzer, and a self-hosted ESP32 Wi-Fi dashboard summarize the prototype state into an easy-to-read three-level output (`SAFE`, `CAUTION`, `DANGER`).

### Proposed vs. Demonstrated Status

In accordance with technical integrity guidelines (Report Chapter 4.1, Appendix A.4, Appendix R.4–R.5):

| Capability / Deliverable | Status in Uploaded 26-Page Report | Notes |
| :--- | :--- | :--- |
| Three-stage architecture & design spec | Documented | Detailed in Chapters 2–3 & Appendices A–L |
| Hardware components & ₹1,280 BOM | Documented | Power supply/battery omitted from BOM |
| 10 kΩ / 10 kΩ voltage-divider design | Documented (nominal math) | Multimeter verification before power-up required |
| Prototype photographs (Figs. 4.1 & 4.2) | **Included in [`Images/`](Images/README.md)** | 4 actual hackathon demo photos added (`dashboard.jpg`, `project_prototype.jpg`, `sensor_modules.jpg`, `prototype_demo.jpg`) |
| Firmware source code (`.ino`/`.cpp`/UI) | **Not included** | Listed as intended design; see [`Source_Code/`](Source_Code/README.md) |
| Complete pin-to-sensor wiring map | **Not specified** | Only ADC1 candidates (`GPIO32`, `GPIO34`, `GPIO35`) named |
| Calibrated gas ppm measurements | **Not demonstrated** | Raw MOX responses only; no calibration curves |
| Quantified knock-detection accuracy | **Not demonstrated** | No sensitivity, specificity, or range data |
| Field trials / verification sheets | **Not completed** | Appendix N observation tables are blank |

---

## 6. System Architecture

The system is organized as a **three-stage signal pipeline** connecting the interior of a rubble cavity to a responder positioned outside:

```mermaid
flowchart LR
    subgraph S1["Stage 01 — Sensor Head (Inside Void)"]
        MQ7["MQ-7 Gas Module\n(CO Screening)"]
        MQ135["MQ-135 Gas Module\n(Air Quality)"]
        MIC["MAX9814 Mic\n(AGC Acoustic)"]
        DHT["DHT11 Sensor\n(Temp / Humidity)"]
    end

    TETHER["1.5 m Flexible\nCat5 Tether\n(Twisted Pairs)"]

    subgraph S2["Stage 02 — Control Box (Outside Void)"]
        VD["10 kΩ / 10 kΩ\nVoltage Dividers (×2)\n5 V → 2.5 V nom."]
        MCU["ESP32 DevKit V1*\n(ADC1: GPIO32, 34, 35)\nDecision Logic + AP"]
        IND["Onboard LEDs\n& Buzzer"]
    end

    WIFI(("Local Wi-Fi AP\n(No Internet)"))

    subgraph S3["Stage 03 — Rescuer UI"]
        UI["Local Web Dashboard\n(Phone / Tablet / Laptop)\nSAFE | CAUTION | DANGER\n+ Live Knock Alerts"]
    end

    MQ7 & MQ135 --> TETHER
    MIC & DHT --> TETHER
    TETHER --> VD
    VD --> MCU
    TETHER --> MCU
    MCU --> IND
    MCU --> WIFI
    WIFI --> UI
```

<div align="center">
  <img src="Circuit_Diagrams/system_architecture.png" alt="Rescue Probe Kit — Three-Stage System Architecture Diagram" width="100%">
</div>

| Stage | Block | Main Contents / Function |
| :--- | :--- | :--- |
| **Stage 01** | **Sensor Head** | MQ-7, MQ-135, DHT11, and MAX9814 microphone collect environmental and acoustic inputs inside a diffusive enclosure. |
| **Stage 02** | **Control Box** | ESP32 microcontroller, two 10 kΩ / 10 kΩ voltage-divider networks, buzzer, and LEDs condition, process, and indicate status. |
| **Stage 03** | **Rescuer UI** | Local Wi-Fi dashboard hosted by the ESP32 displays the three-state status and live knock alerts on a nearby client device. |

---

## 7. Hardware Components and Their Functions

| Component | Qty | Function in the Project | Key Design Note |
| :--- | :---: | :--- | :--- |
| **ESP32 DevKit V1 (30-pin)\*** | 1 | Main controller; reads sensor inputs, runs decision logic, drives indicators, hosts Wi-Fi AP | Max ADC input ~3.3 V; verify against ESP32-C3 caption in Fig. 4.1 |
| **MQ-7 Gas Module** | 1 | Carbon monoxide (CO) screening response | Metal-oxide sensor; requires heater warm-up; analog output up to ~5 V |
| **MQ-135 Gas Module** | 1 | Broader air-quality and potentially hazardous fumes screening | Cross-sensitive to humidity/temperature/gas mixtures; raw response only |
| **MAX9814 Microphone Amplifier** | 1 | AGC microphone module for acoustic events & knock detection | Paired with acoustic foam windscreen to reduce handling noise |
| **DHT11 Sensor** | 1 | Measures ambient temperature and relative humidity | Provides environmental context; temperature used in prototype table |
| **Cat5 Cable & Enclosures** | Set | ~1.5 m flexible twisted-pair tether and protective sensor housing | Diffusive enclosure with ~3 mm air-intake openings |
| **Voltage Dividers, Buzzer, LEDs & Board** | Set | Signal conditioning (`10 kΩ / 10 kΩ` ×2) and local status alerts | Power source/battery is **not** specified in the BOM |

For deeper technical details on each component (including electrical considerations, warm-up requirements, and inspection points), see [`Documentation/component_details.md`](Documentation/component_details.md).

---

## 8. Software and Technologies Used

| Layer | Technology / Approach (as Documented) | Status |
| :--- | :--- | :--- |
| **Embedded Platform** | ESP32 microcontroller firmware (intended for sensor sampling, spike detection, decision rules, LED/buzzer control) | Code not included in uploaded report |
| **Wireless Networking** | Local **Wi-Fi Access Point (Soft-AP)** hosted directly by the ESP32 (no external router or internet required) | Intended architecture; verify in firmware |
| **User Interface** | Local web-based **dashboard** accessible via browser on a nearby smartphone, tablet, or laptop | Reference screenshot (Fig. 4.1) not embedded |
| **Signal Conditioning** | Analog voltage-divider networks (`10 kΩ / 10 kΩ`) feeding ESP32 `ADC1` channels (`GPIO32`, `GPIO34`, `GPIO35` options) | Final pin map TBD |
| **Data Representation** | Three-state traffic-light verdict (`SAFE`, `CAUTION`, `DANGER`) + live knock alert banner + sensor context | Threshold ambiguities noted in Appendix L |

*Note: Specific IDE, libraries, baud rates, sampling intervals, smoothing filters, SSID/password, and IP addresses are not documented in the 26-page report and are intentionally not invented here.*

---

## 9. Working Principle

The documented end-to-end operating sequence (Report Appendix B) comprises five steps:

1. **Probe Placement:** Keeping the control box outside the suspected void, the operator gently positions the tethered sensor head at an accessible opening under authorized rescue supervision. The probe is **not** intended to push, lift, or disturb debris.
2. **Sensing Stage:** Surrounding air diffuses through the ~3 mm enclosure openings to the MQ-7 and MQ-135 sensors. The DHT11 measures local temperature and humidity, while the MAX9814 captures acoustic variations near the probe head.
3. **Signal Conditioning & Processing:** Signals travel through the ~1.5 m Cat5 tether to the control box. MQ analog outputs are stepped down through `10 kΩ / 10 kΩ` voltage dividers (`5 V → 2.5 V` nominal) to protect ESP32 inputs. The controller applies prototype decision rules to the inputs.
4. **Local Indication & Communication:** Status is output via onboard LEDs and a buzzer, and broadcast through the ESP32's local Wi-Fi dashboard so a nearby device can view the state without internet access.
5. **Decision Support Boundary:** Output reflects local conditions at the probe head only and serves strictly as a preliminary screening aid — **not** proof of breathable air or survivor presence.

For the full technical breakdown, see [`Documentation/working_principle.md`](Documentation/working_principle.md).

---

## 10. Three-Stage System Explanation

<div align="center">
  <img src="Images/three_stage_architecture.png" alt="Three-Stage Architecture and Prototype Status Indication" width="100%">
</div>

### Stage 01 — Sensor Head *(Inside the Void)*
- Houses **MQ-7**, **MQ-135**, **DHT11**, and **MAX9814** in a compact diffusive enclosure.
- Small **~3 mm air-intake openings** protect the MQ sensor cans while permitting air exchange (must remain unobstructed by tape, foam, or debris).
- An **acoustic foam windscreen** is specified around the MAX9814 microphone to reduce handling and cable-vibration noise.

### Stage 02 — Control Box *(Outside the Void)*
- Contains the **ESP32 DevKit V1 (30-pin)\*** microcontroller, **two `10 kΩ / 10 kΩ` voltage dividers**, **status LEDs**, and **buzzer**.
- Stays safely outside the narrow opening with the operator.
- Conditions potentially 5 V MQ analog outputs down to ~2.5 V nominal before reaching the ESP32 ADC1 input pins.

### Stage 03 — Rescuer User Interface *(Nearby Device)*
- Any Wi-Fi-enabled **smartphone, tablet, or laptop** connects directly to the ESP32 local access point.
- Displays the prominent three-state prototype indicator (**SAFE**, **CAUTION**, or **DANGER**) alongside supporting sensor values and live knock alerts.
- Operates completely offline without cellular or internet infrastructure.

---

## 11. Sensor Integration

- **Dual Gas Channels (`MQ-7` + `MQ-135`):** Using two metal-oxide modules adds a secondary screening channel. Agreement between readings may warrant closer inspection, while disagreement should be treated as uncertain data and checked with approved instruments. Neither module yields certified ppm concentrations without documented calibration curves and heater stabilization.
- **Acoustic Channel (`MAX9814`):** Automatic Gain Control helps highlight faint tapping or knock events against lower background levels. However, handling vibration, cable movement, wind, machinery, and nearby voices can trigger false positives. During listening periods, keeping the probe stationary and minimizing nearby noise is recommended.
- **Environmental Context (`DHT11`):** Temperature feeds into the prototype decision table, while humidity provides contextual information since moisture can influence metal-oxide gas sensors. Implausible, stale, or failed DHT11 readings should be flagged as unavailable rather than silently treated as normal.
- **Tether Routing:** Twisted pairs in the **1.5 m Cat5 cable** help reduce electrical interference between sensor lines. Strain relief, insulation, and actual wire-pair assignment should be verified prior to use.

---

## 12. ESP32-Based Processing

- **Role:** The ESP32 acts as the central acquisition, decision-logic, alerting, and Wi-Fi hosting unit.
- **ADC1 Pin Selection:** The report specifies ADC1-capable **`GPIO32`**, **`GPIO34`**, and **`GPIO35`** to avoid `ADC2` conflicts when Wi-Fi is active. On standard ESP32 modules, **`GPIO34` and `GPIO35` are input-only** pins.
- **Voltage Protection Math (Appendix I.2):** Because MQ modules can output up to ~5 V while ESP32 analog inputs are rated for a maximum of 3.3 V, each MQ analog line passes through a `10 kΩ / 10 kΩ` voltage divider:

$$
V_{\text{out}} = V_{\text{in}} \times \frac{R_2}{R_1 + R_2} = 5\,\text{V} \times \frac{10\,\text{k}\Omega}{10\,\text{k}\Omega + 10\,\text{k}\Omega} = 2.5\,\text{V} \text{ (nominal ideal)}
$$

> **Electrical Verification Required:** Confirm actual resistor values, identify the divider midpoint, verify common ground continuity, and measure $V_{\text{out}}$ with a multimeter **before** connecting any divider output to an ESP32 pin. Voltage dividers do not provide reverse-polarity, short-circuit, or power-regulation protection.

- **Sampling & Fault Handling (Intended):** Consistent sampling intervals, sensor validity checks, and visible fault/disconnection warnings are recommended in Appendices G.4 and H.3 so transient noise or disconnected sensors are never presented as `SAFE`.

---

## 13. Local Wi-Fi Dashboard

- **Offline Operation:** Designed around the ESP32 functioning as a standalone **local Wi-Fi access point**, enabling direct connection from a nearby browser device inside disaster environments lacking cellular or internet coverage.
- **Information Hierarchy (Appendix K.2):**
  1. Prominent three-state prototype status (`SAFE`, `CAUTION`, or `DANGER`).
  2. Live acoustic knock / event alert notifications.
  3. Supporting gas-response and temperature/humidity readings.
- **Stale-Data Caution (Appendix K.5):** If the wireless connection drops or firmware halts, the browser view may remain frozen on an old state. A last-update timestamp or connection warning is recommended; operators must **never** treat an unresponsive screen as live data.

---

---

### Actual Prototype & Live Dashboard Photographs

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Images/dashboard.jpg" alt="Live ESP32-C3 Environmental & Rescue Probe Dashboard" width="100%"><br>
      <sub><b>Live Dashboard (<code>192.168.4.1</code>)</b> — <code>ESP32-EnvMonitor</code> AP, gas, T/RH, and <code>92.8 dB</code> warning</sub>
    </td>
    <td align="center" width="50%">
      <img src="Images/sensor_modules.jpg" alt="Breadboard Sensor Modules Close-up" width="100%"><br>
      <sub><b>Breadboard Sensor Modules</b> — MQ-135, MQ-7, DHT11, ESP32-C3, and INMP441 (<code>NORMAL</code>, <code>81.1 dB</code>)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Images/project_prototype.jpg" alt="Hackathon Prototype Demonstration" width="100%"><br>
      <sub><b>Hackathon Demo Setup</b> — Live 60-sample telemetry trend and noise-level alert</sub>
    </td>
    <td align="center" width="50%">
      <img src="Images/prototype_demo.jpg" alt="Prototype Telemetry Capture" width="100%"><br>
      <sub><b>Telemetry Capture</b> — <code>30.5 °C</code>, <code>55 %</code> RH, and <code>87.4 dB</code> sound reading</sub>
    </td>
  </tr>
</table>

> **Observed Hardware vs. Report Differences (Visible in Photos):**
> - **Controller & AP:** The live dashboard displays **`ESP32-C3 Environmental & Rescue Probe`** (`AP: ESP32-EnvMonitor (WPA2, 192.168.4.1)`), matching Figure 4.1's caption rather than the report BOM's **ESP32 DevKit V1 (30-pin)**.
> - **Microphone Module:** The dashboard & breadboard show an **`INMP441`** digital I2S microphone (`WS4 / SCK5 / SD6`) instead of the **MAX9814** analog AGC module described in the report.
> - **Visible Dashboard Pin Map:** `MQ-135` (`GPIO0`), `MQ-7` (`GPIO1`), `DHT11` (`GPIO3`), `INMP441` (`WS4/SCK5/SD6`), `PWM Buzzer` (`GPIO7`), `Onboard Status LED` (`GPIO8`).
> - **Assembly Form Factor:** The photos show a benchtop breadboard prototype rather than the 1.5 m Cat5 tether and 3 mm diffusive enclosure described for field-style deployment in the report.

---

## 14. SAFE, CAUTION, and DANGER Status Indication

The following thresholds are reproduced **verbatim** from Table 3.1 (page 9) of the project report:

| Prototype Verdict | Gas Rise | Temperature | Intended Indication |
| :---: | :---: | :---: | :--- |
| 🟢 **SAFE** | `< 250` | `< 38 °C` | Green / normal prototype state |
| 🟡 **CAUTION** | `> 250` | `≥ 38 °C` | Amber / elevated screening response — investigate |
| 🔴 **DANGER** | `> 600` | `≥ 48 °C` | Red / high screening response — alert |

> **Critical Disclaimer — Prototype Settings Only:**  
> These numbers are **uncalibrated prototype decision settings**, **NOT** certified gas-exposure limits, ppm values, OSHA/NIOSH standards, or official rescue-entry criteria.
>
> **Unresolved Logic Ambiguities (Report Appendix L.2–L.4):**
> - The exact boundary value **`= 250`** is not assigned.
> - **Combined-condition priority** is unspecified (e.g., Gas Rise `> 600` while Temperature `< 48 °C`).
> - The baseline calculation, units (raw ADC counts vs. delta), and calibration procedure for **"gas rise"** are not defined.
> - **DHT11 humidity** has no threshold rule in Table 3.1.
> - **Buzzer pattern** (continuous, intermittent, or event-based) and LED activation conditions must be confirmed in the actual firmware.
> - A **disconnected or failed sensor** must never default to `SAFE`.

---

## 15. Circuit and System Diagrams

### Conceptual Signal-Conditioning & Interfacing Diagram

<div align="center">
  <img src="Circuit_Diagrams/circuit_diagram.png" alt="Conceptual Signal-Conditioning and Voltage-Divider Diagram" width="100%">
</div>

> **Important:** The diagram above is a **conceptual interfacing schematic** derived strictly from specifications in the 26-page report. Because the report does not contain a finalized pin-to-sensor wiring schedule, LED series-resistor values, buzzer driver details, or power-supply wiring, **do not power hardware solely from this diagram**. Always verify the actual board, resistor values, divider voltages, and wiring first.

Additional architecture visual: [`Circuit_Diagrams/system_architecture.png`](Circuit_Diagrams/system_architecture.png).

---

## 16. Implementation Methodology

### 24-Hour Fusion Hackathon Build Workflow (Table 3.2)

| Time Window | Phase | Planned Activity |
| :--- | :--- | :--- |
| **0–2 hours** | Setup | Check bill of materials and development toolchain. |
| **2–6 hours** | Bring-up | Sensor burn-in and serial communication checks. |
| **6–14 hours** | Firmware | Develop the web interface and assemble the 1.5 m Cat5 tether. |
| **14–18 hours** | Tuning | Carry out stimulus checks and sensor zeroing. |
| **18–24 hours** | Demonstration | Prepare the collapse demonstration rig and project presentation. |

### Physical Integration Highlights
- **1.5 m Flexible Cat5 Tether:** Selected instead of a rigid shaft for routing into accessible narrow spaces.
- **Diffusive Sensor Housing:** Specified with **~3 mm intake openings** to allow gas sampling while shielding sensor cans.
- **Acoustic Isolation:** Foam windscreen specified around the MAX9814 microphone to dampen handling vibration.
- **Operator Separation:** Control box remains outside the opening for safe reading of indicators and alerts.

For the full **proposed verification plan**, blank observation sheet summary, **risk assessment**, **maintenance/troubleshooting guide**, and **Skilled-Officer review checklist**, see [`Documentation/implementation.md`](Documentation/implementation.md).

---

## 17. Bill of Materials and Estimated Cost

Reproduced from Table 4.1 (pages 10–11) of the project report:

| Component | Quantity | Estimated Cost (INR) | Role |
| :--- | :---: | :---: | :--- |
| ESP32 DevKit V1 (30-pin)\* | 1 | ₹450 | Main controller, Wi-Fi access point & decision logic |
| MQ-7 and MQ-135 gas modules | 2 | ₹280 | CO and broader air-quality screening |
| MAX9814 microphone amplifier | 1 | ₹180 | Acoustic knock detection with AGC |
| DHT11 temperature & humidity sensor | 1 | ₹80 | Temperature and humidity monitoring |
| Cat5 cable and enclosures | Set | ₹100 | 1.5 m flexible harness and housing |
| Passives, buzzer, LEDs and board | Set | ₹190 | Voltage dividers and local status indicators |
| **TOTAL** | — | **₹1,280** | **Prototype hardware estimate** |

*\*Power supply, battery pack, USB cable, or voltage regulator are **not** itemized in Table 4.1 (noted in Appendix M.5).*

---

## 18. Applications

As documented in Section 4.3 of the report:

- **Preliminary Search Support:** Monitoring faint knocks or acoustic events inside accessible voids of collapsed structures during demonstration or supervised training.
- **Preliminary Air Screening:** Observing relative CO-related and broader air-quality shifts near an accessible void before responders approach.
- **Educational & Training Kits:** Low-cost engineering demonstration platform for disaster-management awareness, sensor interfacing, and embedded systems learning.

---

## 19. Limitations and Safety Considerations

- **Uncalibrated Gas Sensing:** MQ-7 and MQ-135 require heater warm-up, stabilization, and proper calibration; raw analog values are **not** certified gas concentration measurements (ppm).
- **Non-Certified Thresholds:** The `SAFE` / `CAUTION` / `DANGER` values are prototype settings only and must **never** be interpreted as safe-entry or occupational exposure limits.
- **Acoustic Ambiguity:** A detected sound spike alone cannot confirm the presence or location of a survivor and is vulnerable to false positives/negatives from vibration, wind, machinery, or speech.
- **Not a Replacement for Certified Gear:** Does not replace structural engineering assessment, certified multi-gas detectors, atmospheric testing, or established incident-command procedures.
- **No Field Validation Yet:** The supplied report contains no measured test datasets, calibration certificates, detection-rate metrics, wireless-range measurements, or field-trial results.
- **Missing Protection Circuitry:** Voltage dividers alone do not provide reverse-polarity, short-circuit, ESD, or regulated power protection.

---

## 20. Future Scope

Documented roadmap from Chapter 5.2 of the report:

1. **Calibrated Gas Sensing:** Upgrade to calibrated electrochemical CO and O₂ sensors for dependable atmospheric measurements.
2. **Thermal Imaging:** Explore thermal array or FLIR-based sensing for low-visibility void inspection.
3. **Live Audio Return:** Add headphone audio output so rescuers can listen directly to sound picked up by the probe.
4. **Robotic Mobility:** Develop a crawler chassis or telescopic arm to position the sensor head deeper into rubble.
5. **Rigorous Validation:** Perform controlled, dated experiments for sensor response, repeatability, acoustic detection range/rate, wireless range, battery endurance, and enclosure durability.
6. **Enhanced User Interface:** Add timestamped readings, data logging, explicit sensor-fault banners, and stale-connection warnings.

---

## 21. Team Contributions

**Team VIGILANT** brings together six undergraduate engineering students from five departments at KPR Institute of Engineering and Technology:

| Name | Roll Number | Department | Documented Perspective / Role (Title Page & Appendix Q) |
| :--- | :---: | :--- | :--- |
| **Siva Dhanushree** *(Team Leader)* | `26CH047` | Chemical Engineering | Team leadership; gas behaviour, sensor response, enclosure air movement & calibration awareness |
| **Afitha M** | `26CH003` | Chemical Engineering | Gas behaviour, MOX screening interpretation, airflow through enclosure & calibration emphasis |
| **Ananth K** | `26EE004` | Electrical and Electronics Engineering | Controller interfacing, power distribution, `10 kΩ / 10 kΩ` voltage dividers, grounding & indicator circuits |
| **Deepthi** | `26IT030` | Information Technology | Firmware logic concepts, data presentation & local Wi-Fi dashboard design |
| **Sri Amuthavarshini** | `26MI049` | Mechatronics | Physical integration, enclosure arrangement, Cat5 cable handling & mechanical packaging |
| **Sudeshna K** | `26CS387` | Computer Science and Engineering | Listed on Title Page & Appendix Q.1 *(specific subsection omitted in report — confirm contribution details before final portfolio release)* |

---

## 22. Faculty Acknowledgement

We express our sincere gratitude to the management and administration of **KPR Institute of Engineering and Technology (Autonomous)**, Arasur, Coimbatore – 641 407, for fostering multidisciplinary innovation, teamwork, and practical engineering learning.

- **Faculty Mentor:** **Dr. R. Jagadeeswari**, Assistant Professor, Department of Chemical Engineering, KPR Institute of Engineering and Technology (Autonomous) — for her continuous guidance and mentorship throughout the Rescue Probe Kit project.
- **Institutional Support:** **Mr. Karthikeyan**, Head of the Department, Department of Engineering Chemistry, KPR Institute of Engineering and Technology (Autonomous) — for institutional guidance and support extended to the team.

We also thank the faculty members, technical staff, and fellow team members whose collaboration made this 24-hour multidisciplinary hackathon prototype possible.

---

## 23. Reference to the Complete Project Report

The complete 26-page project report (including Chapters 1–5 and Appendices A–R) is archived in this repository:

📄 **[`Report/Rescue_Probe_Kit_Project_Report.pdf`](Report/Rescue_Probe_Kit_Project_Report.pdf)**

**Internal Report References Cited (Page 12):**
1. DVIDS Hub, *"Collapsed-structure search site image."*
2. Robocraze, *"MQ gas sensor module image."*
3. Team VIGILANT, *"Rescue Probe Kit: Listen, Sense, and Screen Air Inside Collapsed Rubble,"* project report, December 2026.
4. Team VIGILANT, *"Rescue Probe Kit"* project presentation, December 2026.

---

## Items Flagged for Pre-Publication Review

Before publishing this repository publicly or submitting it for academic/internship evaluation, please review and resolve these factual items detected directly from the 26-page PDF:

| # | Discrepancy / Missing Item | Where Found | Recommended Action |
| :---: | :--- | :--- | :--- |
| 1 | **ESP32 DevKit V1 vs. ESP32-C3 & MAX9814 vs. INMP441** | BOM/text (pp. 8, 10, 16) vs. Fig. 4.1 caption & uploaded demo photos | Uploaded photos confirm **ESP32-C3** (`192.168.4.1`) and **INMP441** (`WS4/SCK5/SD6`) on the breadboard; align report text/BOM when updating the PDF. |
| 2 | **Project photographs** | [`Images/`](Images/README.md) | **Resolved** — 4 actual hackathon demo photos added (`dashboard.jpg`, `project_prototype.jpg`, `sensor_modules.jpg`, `prototype_demo.jpg`). |
| 3 | **Firmware source code not provided** | Not present in upload | Add verified `.ino`/`.cpp`/UI files into [`Source_Code/`](Source_Code/README.md) along with exact pin map. |
| 4 | **CSE member contribution omitted in Sec. 5.1 & Appendix Q** | Title page/Q.1 list all 6 members incl. Sudeshna K (`26CS387`), but Sec. 5.1 & Q.2–Q.5 omit CSE | Add Sudeshna K's exact contribution to the team table and report before final submission. |
| 5 | **Incomplete pin-to-sensor mapping** | Sec. 3.2 (p. 9), Appendix G.3 (p. 17) | Document exact GPIO connections for MQ-7, MQ-135, MAX9814, DHT11, LEDs, and buzzer. |
| 6 | **Undefined threshold edge cases & units** | Table 3.1 (p. 9), Appendix L (p. 20) | Define `= 250`, combined-condition priority, "gas rise" baseline formula, and buzzer behavior. |
| 7 | **Power supply omitted from BOM** | Table 4.1 (pp. 10–11), Appendix M.5 (p. 21) | Document actual power source (battery/USB bank), voltage rating, and runtime if tested. |
| 8 | **Blank verification & test records** | Appendix N (pp. 21–22) | Add dated test logs only after executing supervised tests — never backfill estimated data. |
| 9 | **Report pagination & certificate blanks** | Pages 2–26 (*footer prints "Page 1 of 1"*; TOC uses internal numbers) | Optional report polish before final academic submission. |

---

<div align="center">

*Prepared locally for review by **Team VIGILANT** • KPR Institute of Engineering and Technology (Autonomous)*  
*Do not deploy as certified rescue equipment.*

</div>

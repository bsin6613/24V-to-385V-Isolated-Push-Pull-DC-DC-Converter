# 500W Isolated 24V-to-385V Push-Pull DC-DC Converter

## Overview
This repository presents the hardware design, loss modeling, **MATLAB/Simulink** simulation, and **PCB layout** of a **500W isolated 24V-to-385V Push-Pull DC-DC converter**.

This work represents my individual engineering contribution to a broader joint Bachelor's thesis project titled **"Design and Simulation of a DC-to-AC Converter for Solar Cell Power Supply Systems"**, developed in collaboration with **Mohammad Ebrahim Hemmat**. Within the overall solar power architecture, this isolated front-end stage steps up a 24V DC battery/PV bank (20V–28V operating range) into a tightly regulated high-voltage DC link for the subsequent DC-to-AC inverter stage.

### Key Specifications
| Parameter | Value / Specification |
| :--- | :--- |
| **Topology** | Isolated Push-Pull DC-DC Converter |
| **Nominal Input Voltage (V<sub>in</sub>)** | 24 V DC (Operating Range: 20 V – 28 V) |
| **Regulated Output Voltage (V<sub>out</sub>)** | 385 V DC |
| **Rated Output Power (P<sub>out</sub>)** | 500 W |
| **Switching Frequency (f<sub>sw</sub>)** | 100 kHz per switch (200 kHz oscillator) |
| **Estimated Full-Load Efficiency (η)** | 95.10% (P<sub>in</sub> = 525.78 W, P<sub>loss</sub> = 25.78 W) |
| **Output Voltage Ripple (ΔV<sub>out</sub>)** | 45 mV<sub>pp</sub> (~0.01%) at 500 W full load |

---

## Circuit Architecture & Schematic
The complete hardware design integrates power conversion, peak current-mode PWM control, high-current gate driving, auxiliary power regulation, and dual-threshold input voltage protection:

* **PWM Controller (`UC3846N`):** Peak current-mode control with cycle-by-cycle current limiting, soft-start ramps (0 → 385 V in 10 ms; current limit ramp in 2 ms), and built-in flux-imbalance protection.
* **Gate Driver (`UCC27324`):** Dual high-speed low-side MOSFET driver delivering up to 4 A peak drive current for fast switching transitions.
* **Primary Power Stage:** Two `STP120N10F4` (100 V) N-channel MOSFETs (`Q1`, `Q2`) protected by bidirectional `1.5KE60CA` TVS clamp diodes and RC snubbers (10 Ω + 2.2 nF).
* **Current Sensing:** 1:100 current sense transformer (`T3`) with a 2.5 Ω burden resistor and RC low-pass filtering (1 kΩ + 470 pF).
* **Secondary Rectification & Output Filter:** Full-bridge ultrafast rectifier (`4x STTH810`), LC low-pass filter (L<sub>out</sub> = 4.3 mH, C<sub>out</sub> = 2.2 μF), and a 148.2 kΩ (1 W) dummy/bleeder resistor.
* **Auxiliary Supply & Protection:** `LM7812` +12 V linear regulator and `LM358` dual op-amp comparators providing **UVLO** (Under-Voltage Lockout) and **OVLO** (Over-Voltage Lockout) shutdown signals to the `UC3846N`.

![Full Converter Schematic](Images/Schematic.jpg)

---

## Power Loss Breakdown & Efficiency Analysis
Detailed analytical loss modeling at nominal load (500 W, V<sub>in</sub> = 24 V) identifies thermal hotspots and establishes an overall efficiency of **95.10%**:

| Component / Subsystem | Power Loss (W) | Share of Total Loss |
| :--- | :---: | :---: |
| **Primary MOSFETs (`Q1`, `Q2` — 2x)** | 13.78 W (6.89 W each) | 53.45% |
| **Output Rectifier Diodes (`D5–D8` — 4x)** | 5.95 W | 23.08% |
| **High-Frequency Transformer (`T2`)** | 1.98 W | 7.68% |
| **Output Filter Inductor (`L1`)** | 1.50 W | 5.82% |
| **Dummy / Bleeder Load Resistor** | 1.00 W | 3.88% |
| **+12V Auxiliary Linear Regulator** | 0.80 W | 3.10% |
| **PWM Controller & Gate Driver ICs** | 0.60 W | 2.33% |
| **RC Snubber Networks** | 0.17 W | 0.66% |
| **Total Power Dissipation (P<sub>loss</sub>)** | **25.78 W** | **100%** |

> **Overall Efficiency Calculation:** η = P<sub>out</sub> / (P<sub>out</sub> + P<sub>loss</sub>) = 500 W / (500 W + 25.78 W) = **95.10%**

---

## MATLAB/Simulink Modeling & Simulation
The converter was modeled in **MATLAB/Simulink** incorporating non-ideal parasitic elements (transformer primary/secondary leakage inductances 100 nH / 5 μH, magnetizing inductance 500 μH, capacitor ESR, inductor DCR, and diode junction capacitances) to validate real-world transient and steady-state behavior.

### Simulink Model Architecture
| Control Subsystem (`UC3846` Logic & PI Loop) | Power Stage Subsystem |
| :---: | :---: |
| ![Simulink Control Block Diagram](Images/Controller-Block-Diagram.png) | ![Simulink Power Block Diagram](Images/Power-Block-Diagram.png) |

### Phase 1: Identifying & Solving Parasitic Hardware Challenges
Initial simulations without protection elements revealed two critical failure modes that were systematically resolved before final validation:
1. **Drain-Source Voltage Spikes (>305 V):** Primary leakage inductance energy caused destructive >305 V turn-off spikes across the 100 V MOSFETs. Adding `1.5KE60CA` TVS clamps successfully limited peak V<sub>ds</sub> to **71.71 V** at 500 W.
2. **No-Load Voltage Creep:** Minimum ON-time limitations of the PWM controller caused continuous output capacitor charging at 0 W load. Adding a **148.2 kΩ (1 W) bleeder resistor** stabilized no-load regulation cleanly at 385 V.

| Unprotected 500W Startup Spike (>305 V) | Unloaded Voltage Creep (0 W) | Stabilized No-Load with TVS & Bleeder |
| :---: | :---: | :---: |
| ![Unprotected Startup](Images/Unprotected%20Startup.png) | ![No-Load Creep](Images/No-Load-Creep.png) | ![No-Load Stabilized](Images/No-Load-Stabilized.png) |

---

## Simulation Results & Performance Validation

### 1. Steady-State & Startup Performance Across Load Conditions
| Load Condition | Mean Output Voltage (V<sub>out</sub>) | Output Voltage Ripple (ΔV<sub>out</sub>) | Peak MOSFET Current (I<sub>d,peak</sub>) | Peak MOSFET Voltage (V<sub>ds,peak</sub>) |
| :--- | :---: | :---: | :---: | :---: |
| **Full Load (500 W)** | 384.19 V | 0.045 V | 36.20 A (31 A flat-top) | 71.71 V |
| **Half Load (250 W)** | 384.69 V | 0.039 V | 23.29 A | 66.30 V |
| **Light Load (10 W — 2%)** | 384.98 V | 0.059 V | 5.40 A | 63.40 V |

#### Full Load (500 W) Waveforms
| 20ms Startup Transient (500 W) | Steady-State 2-Cycle Switch Current (500 W) |
| :---: | :---: |
| ![Startup 500W](Images/Startup_transient_500w.png) | ![M1 Current 500W](Images/Switching-current-500w.png) |

#### Half Load (250 W) & Light Load (10 W) Waveforms
| 20ms Startup Transient (250 W) | Steady-State 2-Cycle Switch Current (250 W) |
| :---: | :---: |
| ![Startup 250W](Images/Startup_transient_250w.png) | ![M1 Current 250W](Images/Switching-current-250w.png) |

| 20ms Startup Transient (10 W) | Steady-State 2-Cycle Switch Current (10 W) |
| :---: | :---: |
| ![Startup 10W](Images/Startup_transient_10w.png) | ![M1 Current 10W](Images/Switching-current-10w.png) |

#### Output Voltage Ripple Comparison (10 W, 250 W, 500 W)
![Output Ripple Comparison](Images/Output_ripple.png)

---

### 2. Line Regulation (V<sub>in</sub> = 20 V, 24 V, 28 V)
Tested across battery voltage variations from 20 V to 28 V using a 1:22 transformer turns ratio (2T:44T):

| Load Power | V<sub>out</sub> @ V<sub>in</sub> = 20 V | V<sub>out</sub> @ V<sub>in</sub> = 24 V | V<sub>out</sub> @ V<sub>in</sub> = 28 V |
| :--- | :---: | :---: | :---: |
| **500 W** | 376.62 V | 384.19 V | 384.34 V |
| **250 W** | 384.65 V | 384.69 V | 384.74 V |
| **10 W** | 384.97 V | 384.98 V | 385.00 V |

| Line Regulation (500 W) | Line Regulation (250 W) | Line Regulation (10 W) |
| :---: | :---: | :---: |
| ![Line Reg 500W](Images/Line-regulation-500w.png) | ![Line Reg 250W](Images/Line-regulation-250w.png) | ![Line Reg 10W](Images/Line-regulation-10w.png) |

---

### 3. Dynamic Load Step Response (V<sub>in</sub> = 24 V)
Evaluated under severe sequential load steps (10 W → 250 W → 500 W → 250 W → 10 W):
* **10 W → 250 W Step-Up:** Voltage dip of **32.22 V** with smooth recovery to 385 V.
* **250 W → 500 W Step-Up:** Voltage dip of **26.43 V**.
* **500 W → 250 W Step-Down:** Voltage overshoot of **28.32 V**.
* **250 W → 10 W Step-Down:** Voltage overshoot of **30.92 V**.

![Dynamic Load Step Response](Images/Dynamic-load-response.png)

---

## PCB Layout & Thermal Engineering
* **High-Current Copper Polygons & Input Interface:** Wide copper pours carry >36 A peak primary currents from an `XT60` input connector (<0.8 mΩ contact resistance) through five parallel 1000 μF electrolytic capacitors placed immediately adjacent to the transformer center tap and MOSFET sources to minimize high-frequency AC loop inductance.
* **Magnetic Flux Symmetry:** Symmetrical layout of `Q1`/`Q2`, TVS clamps, snubbers, and matched gate-drive trace lengths from `UCC27324` (`U1`) prevent propagation delay mismatch and transformer core saturation.
* **Thermal Management:** With 6.89 W dissipation per TO-220 MOSFET (T<sub>j</sub> ≤ 100 °C target at T<sub>a</sub> = 50 °C), the required heatsink thermal resistance is R<sub>θSA</sub> ≤ 5.75 °C/W. A unified extruded finned aluminum heatsink (5 × 5 cm profile, R<sub>θSA</sub> ≈ 2.5 °C/W) with silicone insulating pads provides passive natural-convection cooling without forced airflow.

| PCB Top Layer Layout | PCB Bottom Layer Layout |
| :---: | :---: |
| ![PCB Top Layer](Images/PCB-top.png) | ![PCB Bottom Layer](Images/PCB-bottom.png) |

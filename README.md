# Analog EMF / B-Field Detector (LM324 + 4-LED Diode Ladder)

Inspired by the **K2 EMF meter** seen in paranormal investigation videos and games, I decided to build it myself to learn how it works. This project is a microcontroller-free analog magnetic-field detector. I don't think it detects ghosts though.
However it responds to real alternating magnetic fields (such as `50/60 Hz` mains leakage and motor/fan fields) using a **20 mH coil**, **LM324** amplification stages, an **MT3608** boost converter (`3.7 V` → `9 V`), and a **4-LED series-tap diode ladder** built with **4× 1N4148 diodes total**.

## Stage Architecture

- **Stage 1 — Amplifier 1 (`×101`):** Initial pickup gain stage for the `20 mH` coil (shunted with a `330 Ω` damping resistor).
- **Stage 2 — Amplifier 2 (`×11`):** Second amplification stage to bring the AC signal up before rectification.
- **Stage 3 — Rectifier + Amp (`×2`):** Half-wave envelope rectification (`1N4148` `D1`, smoothing stage, and `200 kΩ` bleed resistor) paired with output scaling feeding `Vout3` up to `~4.6 V`.
- **Stage 4 — LED Bar:** 3-diode series-tap ladder (`D2–D4`, cathode stripes pointing toward the Red LED) driving **4 LEDs**:
  - **Tap 1 (Green):** `1 kΩ`
  - **Tap 2 (Orange):** `680 Ω`
  - **Tap 3 (Orange):** `470 Ω`
  - **Tap 4 (Red):** `220 Ω`

## Build Stages & Gallery

### 1. Coil & Single-Stage Pickup Test
Started with Stage 1 (`×101`) and the `20 mH` coil to verify the inductor actually picks up AC magnetic fields before building out the rest of the chain.

<p align="center">
  <img src="Images/1.%20Inductor_Test.jpg" alt="Inductor Test" width="420" />
</p>

### 2. Single-LED Envelope Check
Added rectification and a basic indicator check to confirm the AC signal could be turned into a usable DC response on a single LED.

<p align="center">
  <img src="Images/2.%20LED_Indicator.jpg" alt="LED Indicator" width="420" />
</p>

### 3. Full Circuit Architecture & Schematic
Scaled up to the full `LM324` signal chain on a `9 V` boosted rail (`MT3608` from `3.7 V`), combining Stage 1 (`×101`), Stage 2 (`×11`), Stage 3 (Rectifier + `×2` Amp), and the Stage 4 LED bar ladder.

<p align="center">
  <img src="Images/3.%20Schematic.png" alt="Full Schematic" width="600" />
</p>

### 4. Breadboard Prototype
Wired the full analog chain and Stage 4 LED ladder on a breadboard, verifying the diode-tap voltage drops (`~0.5–0.7 V` per step under saturation) and tuning the bleed resistor to `200 kΩ` to smooth out mid-distance flicker.

<p align="center">
  <img src="Images/4.%20Prototype.jpg" alt="Prototype" width="420" />
</p>

### 5. Proximity Tests Near Electronics
Tested the finished detector around real devices to see the bar graph respond in order as field strength changes.

| Test 1 | Test 2 |
| :---: | :---: |
| <img src="Images/5.%20Test_1.jpg" alt="Test 1" width="340" /> | <img src="Images/6.%20Test_2.jpg" alt="Test 2" width="340" /> |

## SPICE Simulation Files

The repository includes separate SPICE files for individual stages alongside the merged full-circuit simulation (update the paths below to match your exact filenames):

| Scope | File | Notes |
| :--- | :--- | :--- |
| Stage 1 | `Models/LTSpice/Stage 1/AC_Amp.asc` | Coil pickup & `×101` amplification check |
| Stage 2 | `Models/LTSpice/Stage 2/AC_Amp_2.asc` | `×11` second-stage gain |
| Stage 3 | `Models/LTSpice/Stage 3/Rectifier.asc` | Rectification, `200 kΩ` bleed, and `×2` output scaling |
| Stage 4 | `Models/LTSpice/Stage 4/LED_Bar.asc` | DC sweep of ladder taps and branch currents |
| Full Combined Circuit | `Models/LTSpice/Full Circuit/EMF.asc` | Single-file merged simulation of all four stages |

> **Simulation note:** For LED checks in LTspice, low-$V_f$ references (such as `QTLP690C` or custom low-drop `.model` cards) approximate the ladder thresholds much closer than high-$V_f$ InGaN models.

## Behavior & Trade-Offs

- **Overlapping analog fades:** Without comparators or hysteresis, LEDs blend and brighten together rather than snapping in hard blocks.
- **Short detection range (~3 cm):** Steep near-field magnetic falloff and `Vout3` headroom keep the active window tight.

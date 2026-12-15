# 🔴 Pure Analog Laser Audio Transmission System (Li-Fi / FSO)

![Electronics](https://img.shields.io/badge/Electronics-Pure%20Analog-blue)
![No MCU](https://img.shields.io/badge/Microcontroller-None-red)
![Simulation](https://img.shields.io/badge/Proteus-8.9%2B-green)
![Wavelength](https://img.shields.io/badge/Laser-650nm%205mW-crimson)

A complete **Free-Space Optical (FSO / Li-Fi) Audio Communication Link** designed and built using **100% discrete analog electronics — with zero microcontrollers or DSPs**.

The system modulates an analog audio signal (from a 3.5 mm AUX source) onto a **650 nm red laser beam**, transmits it across free space, detects the optical intensity variations with a **BPW34 Silicon PIN photodiode**, filters out ambient light and high-frequency noise, and drives an **8 Ω speaker** with clear, real-time audio.

---

## ✨ Key Features

- **Pure Analog Architecture:** Built entirely with op-amps (`LM358`, `TL072`), a BJT (`2N3904`), and an audio power amp (`LM386`) — no Arduino, ADC/DAC, or firmware required.
- **Single-Supply Battery Operation:** Powered by clean **3S 14500 Li-Ion packs (~11.1 V–12.6 V)** to eliminate 50 Hz mains hum and switching power-supply noise.
- **Continuous Lasing Bias:** Modulates laser current around a DC operating point above the lasing threshold to avoid turn-off clipping and distortion.
- **High-Sensitivity TIA Receiver:** Uses a reverse-biased `BPW34` photodiode with a `TL072` JFET Transimpedance Amplifier for low noise and wide audio bandwidth.
- **Noise Rejection:** Combines DC blocking (`1 µF`), a `~15.9 kHz` low-pass filter, optical shielding, and a Zobel stability network on the speaker output.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph TX["Transmitter (Tx)"]
        A["3.5mm AUX<br/>Audio Input"] --> B["AC Coupling<br/>1µF"]
        B --> C["LM358<br/>Pre-Amp (Gain ≈ 2)"]
        C --> D["2N3904<br/>Current Modulator"]
        D --> E["650nm Red Laser<br/>5mW, 12VDC"]
    end

    E == "Free-Space Optical Beam" ==> F

    subgraph RX["Receiver (Rx)"]
        F["BPW34<br/>PIN Photodiode"] --> G["TL072 TIA<br/>Rf = 200kΩ, Cf = 10pF"]
        G --> H["DC Block + LPF<br/>fc ≈ 15.9 kHz"]
        H --> I["10kΩ Log Pot<br/>Volume Control"]
        I --> J["LM386N-1<br/>Audio Power Amp"]
        J --> K["8Ω Speaker"]
    end
```

---

## 📂 Suggested Repository Structure

```text
├── proteus/
│   ├── optical_TX.pdsprj        # Transmitter Proteus schematic & simulation
│   └── optical_RX.pdsprj        # Receiver Proteus schematic & simulation
├── pcb/
│   ├── tx_layout.png            # Transmitter PCB layout (2D/3D)
│   └── rx_layout.png            # Receiver PCB layout (2D/3D)
├── images/
│   ├── tx_schematic.png         # Transmitter schematic capture
│   ├── rx_schematic.png         # Receiver schematic capture
│   ├── scope_results.jpg        # DSO-TC3 oscilloscope measurements
│   └── hardware_setup.jpg       # Breadboard / soldered PCB photo
├── docs/
│   └── Project_Report.pdf       # Full academic engineering report
└── README.md
```

---

## 🔧 Circuit Design Overview

### 1. Optical Transmitter (`optical_TX.pdsprj`)
- **AC Input & Biasing:** `C1 (1 µF)` and `R10 (220 Ω)` isolate the phone/laptop AUX output. Voltage divider `R4 (33 kΩ)` / `R5 (20 kΩ)` biases the `LM358` non-inverting input into its linear region.
- **Pre-Amplifier (`LM358`):** Configured as a non-inverting amplifier (`R1 = R2 = 10 kΩ`) giving a clean linear gain of `Av = 2`.
- **Laser Modulator (`2N3904`):** Common-emitter current driver (`RB = 1 kΩ`, `RB2 = 220 Ω`, `R7 = 30–47 Ω`). The DC collector bias keeps the 650 nm laser continuously lit while the AC audio signal modulates its brightness:
  $$I_{\text{laser}}(t) = I_{\text{DC}} + i_{\text{audio}}(t)$$
  *(Note: While collector voltage is 180° inverted, the laser optical intensity follows collector current and stays in phase with the original audio.)*

### 2. Optical Receiver (`optical_RX.pdsprj`)
- **Virtual Ground (`Vref ≈ 6 V`):** Created using `Ra = Rb = 10 kΩ` and `Cb = 47 µF` for single-supply operation.
- **Transimpedance Amplifier (`TL072`):** The `BPW34` photodiode is reverse-biased (Cathode → Pin 2 virtual ground, Anode → GND). Feedback resistor `Rf = 200 kΩ` converts microampere photocurrents into voltage, while `Cf = 10 pF` prevents parasitic oscillation.
- **DC Block & Low-Pass Filter:** `C1 (1 µF)` removes the 6 V DC bias and constant ambient light. `R3 (10 kΩ)` and `C2 (1 nF)` form an LPF cutting high-frequency noise above:
  $$f_c = \frac{1}{2\pi R_3 C_2} \approx 15.9\text{ kHz}$$
- **Audio Power Stage (`LM386N-1`):** Driven through a `10 kΩ` logarithmic volume potentiometer and `10 µF` coupling cap. Includes a `100 nF` supply decoupling cap, `220–470 µF` output coupling cap, and a **Zobel network (`10 Ω + 47 nF`)** to prevent high-frequency oscillation.

---

## 📋 Bill of Materials (BOM)

### Transmitter (Tx)
| Ref | Component | Value / Part | Qty | Purpose |
| :--- | :--- | :--- | :---: | :--- |
| `U1` | Dual Op-Amp | `LM358` (DIP-8) | 1 | Audio pre-amplifier |
| `Q1` | NPN Transistor | `2N3904` (TO-92) | 1 | Laser current modulator |
| `LD1` | Laser Module | `650 nm, 5 mW, 12 VDC` | 1 | Optical carrier source |
| `J1` | Audio Jack | `3.5 mm AUX` | 1 | Audio input |
| `R4, R5` | Resistors | `33 kΩ`, `20 kΩ` (¼ W) | 2 | Op-amp DC bias divider |
| `R1, R2, R3, R9` | Resistors | `10 kΩ` (¼ W) | 4 | Gain & load resistors |
| `R10` | Resistor | `220 Ω` (¼ W) | 1 | Input protection |
| `RB, RB2, R7` | Resistors | `1 kΩ`, `220 Ω`, `30–47 Ω` | 3 | Transistor biasing & stabilization |
| `C1, CC` | Capacitors | `1 µF`, `10 µF / 25 V` | 2 | AC audio coupling |
| `BAT1` | Power Supply | `3S 14500 Li-Ion (11.1–12.6 V)` | 1 | Ripple-free DC power |

### Receiver (Rx)
| Ref | Component | Value / Part | Qty | Purpose |
| :--- | :--- | :--- | :---: | :--- |
| `D1` | Photodiode | `BPW34` Silicon PIN | 1 | Optical detector (430–1100 nm) |
| `U1` | Dual JFET Op-Amp | `TL072` (DIP-8) | 1 | Low-noise TIA stage |
| `U2` | Audio Power Amp | `LM386N-1` (DIP-8) | 1 | Speaker driver |
| `RF, CF` | Feedback Pair | `200 kΩ` (¼ W), `10 pF` | 1 pair | TIA gain & phase stability |
| `RA, RB, CB` | Vref Network | `10 kΩ` (×2), `47 µF / 25 V` | 1 set | 6 V mid-rail virtual ground |
| `C1` | Capacitor | `1 µF` (Film/Ceramic) | 1 | DC & ambient light blocking |
| `R3, C2` | LPF Network | `10 kΩ`, `1 nF` (102) | 1 pair | ~15.9 kHz low-pass filter |
| `RV1` | Potentiometer | `10 kΩ Log` | 1 | Volume control |
| `C3, C5` | Capacitors | `10 µF / 25 V` (×2) | 2 | Input coupling & optional gain boost (Pins 1–8) |
| `C4, C_pwr` | Decoupling Caps | `100 nF`, `100 µF / 25 V` | 2 | Power rail noise suppression |
| `C6` | Output Cap | `220–470 µF / 16 V` | 1 | Speaker DC blocking |
| `Rz, Cz` | Zobel Network | `10 Ω`, `47 nF` (473) | 1 pair | LM386 anti-oscillation |
| `LS1` | Loudspeaker | `8 Ω, 0.5–2 W` | 1 | Audio output |
| `BAT2` | Power Supply | `3S 14500 Li-Ion (11.1–12.6 V)` | 1 | Ripple-free DC power |

---

## 🖥️ Running the Proteus Simulation

> **Version Requirement:** The `.pdsprj` project files require **Proteus 8.9 Professional or later**.

### Simulation Tips
1. **Simulating the Photodiode (`BPW34`):**
   - Replace the photodiode with an AC current source (`ISIN`, amplitude `10–50 µA`, frequency `1–5 kHz`), **or** connect a standard `SINE` voltage generator (`1 V`, `1 kHz`) in series with a `100 kΩ` resistor into Pin 2 of `TL072` (producing `10 µA` into the virtual ground).
2. **Volume Potentiometer:**
   - Use **`POT-HG`** or **`POT-LIN`** (SPICE-enabled models) and keep the wiper between `10%–90%` before starting simulation to avoid convergence errors.
3. **Simulating the 12 V Laser Module:**
   - In Proteus, model the 12 V laser module using a red LED in series with a `560 Ω` resistor to represent the module's internal current-limiting stage.

---

## 📊 Experimental Results

The hardware was prototyped on a breadboard and verified with a **FNIRSI DSO-TC3** digital oscilloscope before PCB fabrication:

| Test Point | Measured Value | Notes |
| :--- | :--- | :--- |
| **Tx Audio Input (AUX)** | `1.09 Vpp` | Standard laptop/phone line level |
| **Tx LM358 Output (Pin 1)** | `1.40 Vpp` | Clean, unclipped sine wave |
| **Tx Laser Collector Node** | `~1.50 Vpp` | Stable modulation around DC bias |
| **Rx Recovered Signal (at C3)** | `0.74 – 1.15 Vpp` | Line-level output ready for `LM386` |
| **Frequency Accuracy (5 kHz Test)** | **`5.000 kHz` (50.0% Duty)** | 100% frequency preservation across optical link |

### 🖼️ Gallery
*(Add your project images inside the `images/` and `pcb/` folders to display them below)*

| Transmitter Schematic | Receiver Schematic |
| :---: | :---: |
| ![Transmitter Schematic](images/tx_schematic.png) | ![Receiver Schematic](images/rx_schematic.png) |

| Oscilloscope Output (5.000 kHz) | Hardware / PCB Implementation |
| :---: | :---: |
| ![Oscilloscope Results](images/scope_results.jpg) | ![Hardware Setup](images/hardware_setup.jpg) |

---

## 🛡️ Practical Hardware Tips

- **Ambient Light Immunity:** Mount a small black heat-shrink tube (shroud) over the `BPW34` photodiode to block room fluorescent/LED flicker (`100 Hz`) and stray light.
- **Optimal Alignment Distance:** Testing at **30 cm – 2 m** prevents optical overdrive/clipping while delivering clean, loud audio.
- **Power Decoupling:** Always place `100 nF` ceramic capacitors as close as possible to the power pins of `TL072` and `LM386`.
- **Laser Safety:** Even at `5 mW`, never look directly into the 650 nm laser beam or aim it at reflective surfaces.

---

## 🎓 Academic Information

- **Author:** Deyaa Hassan Selim (`ID: 12511727`)
- **Supervisor:** Dr. Samar Elbialy
- **Course:** Optical Communication Systems (Fall 2026/2027)
- **Institution:** Department of Electronics & Communications Engineering, Faculty of Engineering, **Delta University for Science and Technology**, Egypt.

---

## 📄 License

This project is open-source and available for educational and non-commercial use.

# ⚡ Efficient H-Bridge for DC Motor Direction Control

> A custom PCB-based H-Bridge circuit designed for bidirectional DC boat motor control, featuring overcurrent/low-voltage protection and LED status indicators.

![Platform](https://img.shields.io/badge/Platform-Custom%20PCB-yellow)
![Tool](https://img.shields.io/badge/Simulation-Proteus-blue)
![PCB](https://img.shields.io/badge/PCB%20Design-Altium-orange)
![Course](https://img.shields.io/badge/Course-Electronic%20Devices%20%26%20Circuits-purple)
![University](https://img.shields.io/badge/University-NUST-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Overview

This project involves the design and implementation of a highly efficient **H-Bridge circuit** on a custom **Printed Circuit Board (PCB)** for controlling the direction of a DC boat motor. The circuit enables smooth forward and reverse motor operation with built-in protection features, developed as a semester project for the Electronic Devices and Circuits (EE215) course at NUST SEECS.

---

## ✨ Features

- 🔄 **Bidirectional Motor Control** — smooth forward and reverse operation
- 🛡️ **Overcurrent Protection** — current-sensing circuit cuts off at unsafe levels
- 🔋 **Low Voltage Cutoff** — protects motor and circuit from undervoltage
- 💡 **LED Indicators** — visual feedback for direction (forward/reverse) and fault status
- 📐 **Compact PCB Design** — optimized layout for minimal power loss
- ✅ **Hardware Validated** — tested with actual boat motor in controlled environment

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Proteus 7 Professional** | Circuit schematic and simulation |
| **Altium Designer** | PCB layout and design |
| **Multisim/PSPICE** | Additional circuit simulations |
| **Soldering Station** | PCB assembly |
| **Oscilloscope** | Waveform analysis and testing |

---

## 🔩 Components Used

| Component | Description |
|---|---|
| BD139 / BD140 Transistors | NPN/PNP transistors for H-Bridge switching |
| MOSFETs | High-efficiency switching elements |
| Shunt Resistor | Current sensing for overcurrent protection |
| LEDs | Direction and fault status indicators |
| Resistors & Capacitors | Snubbing, filtering, and biasing |
| Custom PCB | Fabricated and assembled board |

---

## ⚙️ How It Works

```
Input Control Signals
        │
        ▼
  6-Transistor H-Bridge
  ┌─────────────────┐
  │  Q7    Q8       │
  │  (PNP) (PNP)    │
  │    ┌───┐        │
  │    │ M │  Motor │
  │    └───┘        │
  │  Q9    Q10      │
  │  (NPN) (NPN)    │
  └─────────────────┘
        │
   Protection Circuit
   (Overcurrent + Low Voltage)
        │
   LED Indicators
   (Forward / Reverse / Fault)
```

- Turning on **Q7 + Q10** → motor spins **forward**
- Turning on **Q8 + Q9** → motor spins **reverse**
- Current sensor triggers cutoff if current exceeds safe threshold

---

## 📁 Repository Structure

```
H-Bridge-DC-Motor-Control-PCB/
├── hardware/
│   └── (circuit schematic diagrams)
│   └── (PCB layout images)
├── media/
│   └── demo_video.mp4
│   └── hardware_photo1.jpg
│   └── hardware_photo2.jpg
├── report/
│   └── project_report.pdf
└── README.md
```

---

## 📊 Key Calculations

| Parameter | Value |
|---|---|
| Collector-Base Voltage (IE=0) | VCB = 80V |
| Collector-Emitter Voltage (IB=0) | VCE = 80V |
| Collector Current | IC = 1.5A |
| Base Current | IB = 0.5A |
| Collector Peak Current | ICM = 3A |

---

## 👥 Team

| Name | Roll No |
|---|---|
| Ahmed Shabbir Choudhary | 465206 |
| Abdul Rafay Hashmi | 454144 |
| Muhammad Husnain Shabir | 455436 |

---

## 🏫 Course Information

- **Course:** Electronic Devices and Circuits (EE215)
- **Instructor:** Dr. Qurat ul Ain
- **University:** NUST SEECS, Islamabad
- **Semester:** Spring 2025

---

## 🔮 Future Enhancements

- Upgrade to MOSFET-only design for higher efficiency
- Add PWM speed control alongside direction control
- Integrate microcontroller for automated directional switching
- Design for higher current ratings for larger marine motors

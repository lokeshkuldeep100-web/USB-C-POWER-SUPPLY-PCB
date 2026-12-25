<div align="center">

# 🔌 USB-C Power Supply

### A compact USB Type-C input board that provides a +5V DC output.

<img src="assets/pcb_3d_render.png" alt="3D render of the USB-C power supply PCB" width="82%">

<p>
  <img src="https://img.shields.io/badge/Project-PCB%20Design-blue?style=for-the-badge" alt="PCB Design">
  <img src="https://img.shields.io/badge/EDA-EasyEDA-orange?style=for-the-badge" alt="EasyEDA">
  <img src="https://img.shields.io/badge/Output-5V%20DC-green?style=for-the-badge" alt="5V DC Output">
</p>

**Designed in EasyEDA | USB-C Input | 5V Output**

</div>

---

## 📖 About The Project

The **USB-C Power Supply** is a compact PCB designed to take power from a USB Type-C input and make a +5V supply available through a two-pin screw-terminal connector.

The board includes USB-C configuration resistors, input/output bypass capacitors, and an LED power indicator. The PCB layout also includes four mounting holes and custom Hack Club branding.

This repository contains the circuit schematic, PCB layout renders, bill of materials (BOM), pick-and-place data, and a design walkthrough video.

## ✨ Features

- USB Type-C 6-pin input connector.
- +5V DC output through a 2-pin terminal block.
- Two 5.1kΩ CC resistors (CC1 and CC2).
- 100nF capacitors for supply bypassing.
- Power indicator LED with a 1kΩ series resistor.
- Four PCB mounting holes.
- Compact custom PCB with labelled input and output areas.

## 🖼️ Project Gallery

### Circuit schematic

The schematic shows the USB-C input, CC resistors, bypass capacitors, LED indicator, and +5V output terminal.

<p align="center">
  <img src="assets/schematic.png" alt="USB-C power supply circuit schematic" width="95%">
</p>

### PCB layout

<p align="center">
  <img src="assets/pcb_layout.png" alt="Top view of the USB-C power supply PCB layout" width="95%">
</p>

### 3D PCB render

<p align="center">
  <img src="assets/pcb_3d_render.png" alt="3D render of the assembled USB-C power supply PCB" width="95%">
</p>

### Design walkthrough

[▶ Watch the EasyEDA design walkthrough](assets/design_walkthrough.mp4)

## ⚙️ Circuit Overview

| Section | Components | Purpose |
|---|---|---|
| USB-C input | J1 | Receives power from a USB-C source |
| CC configuration | R2, R3 – 5.1kΩ | USB-C sink-side configuration on CC1 and CC2 |
| Input filtering | C1, C2 – 100nF | Supply bypass capacitors |
| Output filtering | C3 – 100nF | Output bypass capacitor |
| Power indicator | LED1, R1 – 1kΩ | Indicates that the board is powered |
| Power output | J2 | Provides +5V and GND at the output terminal |
| Mounting | MH1–MH4 | Mechanical mounting holes |

## 🔌 Input & Output

| Connector | Pin / Signal | Description |
|---|---|---|
| J1 – USB-C | VBUS | USB-C +5V input |
| J1 – USB-C | GND | Ground |
| J1 – USB-C | CC1, CC2 | USB-C configuration pins |
| J2 – Output | Pin 2 | +5V output |
| J2 – Output | Pin 1 | GND |

> **Important:** This design is a 5V power-input/output board. The schematic does not show a DC-DC voltage converter or a USB Power Delivery negotiation controller. Do not assume that it can generate 9V, 12V, or other negotiated USB-PD voltages. The available output current depends on the USB-C source, cable, connector, PCB traces, and component ratings. Verify the complete design and ratings before connecting a load.

## 🧩 Bill of Materials (BOM)

The following component details are taken from the supplied EasyEDA BOM export.

| Ref. | Component / Value | Qty. | Footprint | Manufacturer Part | LCSC Part |
|---|---|---:|---|---|---|
| C1, C2, C3 | 100nF capacitor | 3 | C0805 | CC0805KRX7R9BB104 | C49678 |
| J1 | USB-C 6-pin connector | 1 | TYPE-C-SMD_TYPE-C-6P-073 | TYPE-C 6P(073) | C668623 |
| J2 | 2-pin screw terminal | 1 | CONN-TH_2P-P5.08_1729128 | MKDSN 1,5/ 2-5,08 | C5183989 |
| LED1 | Green LED | 1 | LED0805-R-RD | KT-0805G | C2297 |
| R1 | 1kΩ resistor | 1 | R0805 | 0805W8F1001T5E | C17513 |
| R2, R3 | 5.1kΩ resistors | 2 | R0805 | 0805W8F5101T5E | C27834 |

**Total listed components: 9**

For the complete supplier and footprint information, see [`assets/BOM.xlsx`](assets/BOM.xlsx).

## 📁 Repository Structure

```text
USB-C-Power-Supply/
│
├── README.md
│
└── assets/
    ├── schematic.png
    ├── pcb_layout.png
    ├── pcb_3d_render.png
    ├── design_walkthrough.mp4
    ├── BOM.xlsx
    ├── BOM_reference.csv
    └── PickAndPlace.xlsx
```

## 🏭 Manufacturing Files

The repository includes the exported manufacturing reference files:

| File | Description |
|---|---|
| [`BOM.xlsx`](assets/BOM.xlsx) | Bill of Materials with component values, footprints, quantities, and supplier part numbers |
| [`PickAndPlace.xlsx`](assets/PickAndPlace.xlsx) | Component placement coordinates, rotation, layer, and designator information |
| [`BOM_reference.csv`](assets/BOM_reference.csv) | Additional BOM CSV export supplied with the project |

Before ordering or manufacturing the PCB, export and include the final Gerber and drill files from EasyEDA. Check the board outline, copper layers, drill data, solder mask, silkscreen, and component orientation.

## 🛠️ Design Tools

- **EasyEDA** – Circuit schematic capture and PCB design.
- **BOM export** – Component and supplier information.
- **Pick-and-Place export** – Automated assembly placement data.

## 🚀 How to Use

1. Connect a suitable USB-C 5V power source to connector **J1**.
2. Check that the input polarity and board connections are correct.
3. Measure the output between the **+5V** and **GND** pins of connector **J2**.
4. Connect a 5V-compatible load only after confirming the output voltage and current requirements.

> Always test the board with a current-limited bench supply or a suitable protected USB source first. Check for shorts and incorrect component orientation before applying power.

## 📌 Project Status

- [x] Circuit schematic designed
- [x] PCB layout completed
- [x] 3D PCB model generated
- [x] BOM exported
- [x] Pick-and-place data exported
- [ ] Gerber and drill files added
- [ ] Prototype assembled and tested

Update the checklist as the project progresses.

## 🤝 Acknowledgement

Designed as a USB-C power supply PCB project with Hack Club branding.

---

<div align="center">

**If you find this project useful, consider giving the repository a ⭐**

Made with ❤️ using EasyEDA

</div>

<div align="center">

# 🔌 USB-C POWER SUPPLY PCB

### USB Type-C 5V Power Supply Board

**A compact USB-C powered PCB designed using EasyEDA.**

![3D PCB View](Images/3D_PCB_2026-12-23.png)

[![Design](https://img.shields.io/badge/Design-EasyEDA-blue)](https://easyeda.com/)
[![Input](https://img.shields.io/badge/Input-USB--C-black)](#input-and-output)
[![Output](https://img.shields.io/badge/Output-5V%20DC-green)](#input-and-output)

[Repository](https://github.com/lokeshkuldeep100-web/USB-C-POWER-SUPPLY-PCB) ·
[Images](Images/) ·
[Manufacturing Files](Manufacturing%20files/) ·
[Source Files](Source%20files/)

</div>

---

## 📖 About the Project

The **USB-C Power Supply PCB** is a compact power board designed to receive 5V DC through a USB Type-C connector and provide a 5V output through a 2-pin terminal block.

The circuit includes USB-C CC configuration resistors, bypass capacitors, and a power-indicator LED. The PCB layout also includes four mounting holes and custom Hack Club branding.

This repository contains the PCB and schematic images, editable EasyEDA source files, and manufacturing exports.

## ✨ Features

- USB Type-C power input.
- 5V DC output through a 2-pin terminal block.
- 5.1kΩ CC1 and CC2 configuration resistors.
- 100nF bypass capacitors.
- Power-indicator LED with a 1kΩ series resistor.
- Four PCB mounting holes.
- Custom PCB layout with Hack Club branding.
- EasyEDA source and manufacturing files.

## 🖼️ Project Preview

### 3D PCB View

<p align="center">
  <img src="Images/3D_PCB_2026-12-23.png" alt="3D render of the USB-C Power Supply PCB" width="90%">
</p>

[Open 3D PCB image](Images/3D_PCB_2026-12-23.png)

### PCB Layout

<p align="center">
  <img src="Images/PCB_PCB_2026-12-23.png" alt="USB-C Power Supply PCB layout" width="90%">
</p>

[Open PCB layout image](Images/PCB_PCB_2026-12-23.png)

### Circuit Schematic

The schematic image is stored in the [`Images/`](Images/) folder. Its full filename is truncated in the supplied repository screenshot, so the image is linked through the folder rather than using an unverified filename.

[View the schematic in the Images folder](Images/)

## ⚙️ Circuit Overview

| Section | Components | Function |
|---|---|---|
| USB-C input | J1 | Receives 5V power |
| CC configuration | R2, R3 – 5.1kΩ | USB-C CC configuration |
| Input bypass | C1, C2 – 100nF | Input supply bypassing |
| Output bypass | C3 – 100nF | Output supply bypassing |
| Power indicator | LED1, R1 – 1kΩ | Indicates that power is present |
| Output connector | J2 | Provides +5V and GND |
| Mounting | MH1–MH4 | PCB mounting points |

## 🔌 Input and Output

| Connector | Signal | Description |
|---|---|---|
| J1 – USB-C | VBUS | 5V input |
| J1 – USB-C | GND | Ground |
| J1 – USB-C | CC1 / CC2 | Configuration pins |
| J2 – Output | +5V | Positive output |
| J2 – Output | GND | Ground output |

> **Power note:** The supplied design information indicates a 5V power path. The schematic details available for this README do not show a USB Power Delivery negotiation controller or a DC-DC converter. Do not assume the board provides negotiated 9V, 12V, or other PD voltages. Verify the circuit and component ratings before connecting a load.

## 🧩 Bill of Materials (BOM)

The component values below are based on the BOM information discussed for this project. Refer to the original spreadsheet for the complete supplier and purchasing details.

| Designator | Component / Value | Quantity | Footprint | LCSC Part |
|---|---|---:|---|---|
| C1, C2, C3 | 100nF capacitor | 3 | C0805 | C49678 |
| J1 | USB-C 6-pin connector | 1 | TYPE-C-SMD_TYPE-C-6P-073 | C668623 |
| J2 | 2-pin terminal block | 1 | CONN-TH_2P-P5.08_1729128 | C5183989 |
| LED1 | KT-0805G LED | 1 | LED0805-R-RD | C2297 |
| R1 | 1kΩ resistor | 1 | R0805 | C17513 |
| R2, R3 | 5.1kΩ resistors | 2 | R0805 | C27834 |

**Total: 9 electronic components**, excluding the four mechanical mounting-hole features.

[Open the Manufacturing files folder to view the BOM spreadsheet](Manufacturing%20files/)

## 📂 Repository Structure

```text
USB-C-POWER-SUPPLY-PCB/
│
├── Images/
│   ├── 3D_PCB_2026-12-23.png
│   ├── PCB_PCB_2026-12-23.png
│   └── SCH_USB-C power supply_... (schematic image)
│
├── Manufacturing files/
│   ├── BOM spreadsheet (.xlsx)
│   ├── Gerber_PCB_2026-12-23.zip
│   └── PickAndPlace spreadsheet (.xlsx)
│
├── Source files/
│   ├── PCB.epro2
│   └── schematic.epro2
│
└── README.md
```

- [Browse Images](Images/)
- [Browse Manufacturing files](Manufacturing%20files/)
- [Browse Source files](Source%20files/)

## 🏭 Manufacturing Files

The [`Manufacturing files/`](Manufacturing%20files/) folder contains the project's manufacturing exports.

| File | Purpose |
|---|---|
| BOM spreadsheet (`.xlsx`) | Component designators, values, quantities, footprints, and supplier information |
| [Gerber_PCB_2026-12-23.zip](Manufacturing%20files/Gerber_PCB_2026-12-23.zip) | PCB fabrication archive |
| Pick-and-Place spreadsheet (`.xlsx`) | Component placement information |

The BOM and Pick-and-Place filenames are shortened in the supplied GitHub screenshot. Use the folder link above to open the exact files without relying on guessed filenames.

Before fabrication, inspect the Gerber archive and confirm that the required copper, solder-mask, silkscreen, board-outline, and drill data are present.

## 🛠️ EasyEDA Source Files

The [`Source files/`](Source%20files/) folder contains the editable design files.

- [PCB.epro2](Source%20files/PCB.epro2) – PCB layout source.
- [schematic.epro2](Source%20files/schematic.epro2) – Circuit schematic source.

Open these files in a compatible EasyEDA environment to inspect or continue editing the design.

## 🚀 Basic Usage and Testing

1. Review the schematic and PCB layout before assembly.
2. Check component orientation, connector polarity, and footprints.
3. Inspect the Gerber files before ordering the PCB.
4. Assemble the board using the BOM and Pick-and-Place data.
5. Check for shorts, solder bridges, and incorrect component placement.
6. Apply power using a suitable, protected 5V USB-C source.
7. Measure the output between +5V and GND with a multimeter.
8. Connect only a load compatible with the verified voltage and current capability.

> **Safety:** Verify component ratings, PCB trace capability, connector polarity, and output current limits before powering the board.

## 📋 Project Status

- [x] Circuit schematic designed
- [x] PCB layout designed
- [x] 3D PCB view generated
- [x] EasyEDA source files exported
- [x] BOM exported
- [x] Pick-and-Place data exported
- [x] Gerber archive exported
- [ ] PCB prototype assembled
- [ ] Hardware testing completed

## 💻 Design Tools

- **EasyEDA** – Circuit schematic and PCB layout.
- **Gerber export** – PCB fabrication data.
- **BOM export** – Component documentation.
- **Pick-and-Place export** – Assembly placement data.

## 🙌 Acknowledgements

Designed in EasyEDA with Hack Club branding.

---

<div align="center">

**If you find this project useful, consider giving the repository a ⭐**

Made with ❤️

</div>

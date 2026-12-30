# USB-C Power Supply PCB

## About This Project

This is my USB-C Power Supply PCB project. I designed this board using EasyEDA Pro.

The board is made to take 5V power through a USB Type-C connector and provide an output through a 2-pin terminal block. I also added an LED as a power indicator.

I have shared the design and manufacturing files in this repository so others can study the project and use the files as a starting point for their own designs.

## PCB Images

### 3D PCB View

![3D PCB](Images/3D_PCB_2026-12-23.png)

### PCB Layout

![PCB Layout](Images/PCB_PCB_2026-12-23.png)


## Components Used

- USB Type-C connector
- 5.1kΩ resistors
- 100nF capacitors
- LED indicator
- 1kΩ resistor
- 2-pin terminal block

Please check the schematic and BOM for the exact component values and quantities before ordering parts.

## How It Works

The USB Type-C connector is the 5V input. The CC pins use resistors, and capacitors are placed on the power line. The LED is used as a power indicator. The output is available at the 2-pin terminal block.

## Project Files

### 1. Schematic File

![USB-C Power Supply Schematic](Images/SCH_USB-C%20power%20supply_1-schematic_2026-12-23.png)

A schematic is the circuit drawing. It shows the electronic components and how they are connected.

Open the schematic in EasyEDA Pro to study the circuit. You can edit the circuit and change components or connections if you understand the design.

[Open schematic source file](Source%20files)

### 2. PCB Source File

The PCB source file contains the board layout, including the component positions, copper tracks and board outline.

Open it in EasyEDA Pro to view or edit the PCB. After making changes, check the footprints, clearances and connections before exporting manufacturing files.

[Open PCB source file](Source%20files)

### 3. Gerber Files

Gerber files describe the different layers used to manufacture a PCB, such as copper, solder mask, silkscreen and board outline.

PCB manufacturers use these files to make the physical board. If you edit the PCB, export a fresh Gerber set from the updated design.

[Open manufacturing files](Manufacturing%20files/)

### 4. BOM File

BOM means Bill of Materials. It is the parts list for the PCB. Depending on the file, it can include component references, values, footprints and quantities.

Use the BOM to check which parts are needed. Confirm the values and quantities against the latest schematic before ordering components.

[![View BOM](https://img.shields.io/badge/View-BOM-blue)](https://github.com/lokeshkuldeep100-web/USB-C-POWER-SUPPLY-PCB/blob/main/Manufacturing%20files/BOM_USB-C_Power_Supply.csv)


[Open manufacturing files](Manufacturing%20files/)


### 5. Pick and Place File

The Pick and Place file lists component locations and rotations on the PCB. It is mainly used by automated assembly machines to place components.

If you change component positions or rotations, export a new Pick and Place file from the updated PCB design.


[Open manufacturing files](Manufacturing%20files/)

## How to Use These Files

1. Download the source files from this repository.
2. Open EasyEDA Pro.
3. Open the schematic file to understand the circuit.
4. Open the PCB source file to view the board layout.
5. Make any changes you need in your own copy of the design.
6. Check the circuit connections, component footprints and board layout.
7. If you changed the design, export updated Gerber and Pick and Place files.
8. Check and update the BOM so it matches the final design.

You can use these files to learn from the design, modify your own copy, or prepare a revised version for manufacturing. Please do not send old manufacturing files to a PCB manufacturer after changing the design.

## Software Used

- EasyEDA Pro — circuit schematic and PCB design

## Important Note

This board is intended for a 5V supply. Before powering or manufacturing any version of it, check the schematic, component ratings, footprints and PCB connections carefully. The repository files are design references and should be reviewed before use.


## PCB Design Video

Here are the videos showing the PCB design process:

lapse link : https://lapse.hackclub.com/timelapse/nwyuBahhNEdv


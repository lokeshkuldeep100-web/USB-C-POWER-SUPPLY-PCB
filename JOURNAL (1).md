# USB-C Power Supply — Design Journal

This journal documents the six EasyEDA design stages for the **USB-C Power Supply** project, focusing strictly on technical workflow milestones and visual evidence from the project screenshots.

---

## Stage 1: Project Setup & Workspace Initialization
- Created a dedicated **USB-C Power Supply** project workspace in EasyEDA.
- Organized the project structure to separate schematic capture, PCB layout, and documentation assets (screenshots stored under `images/`).

## Stage 2: Schematic Capture
- Drafted the schematic for the USB-C to 5V power supply circuit, including the USB-C input interface and step-down voltage regulation path.
- Verified electrical connections, net labels, and component annotations prior to layout conversion.

![USB-C Power Supply Schematic](images/image-01.png)

## Stage 3: Schematic Verification & BOM Review
- Reviewed the schematic against the Bill of Materials (BOM) and Design Manager to confirm component values, footprints, and electrical rule compliance.
- Resolved any missing references or unmapped footprints before transferring the design to the PCB editor.

## Stage 4: PCB Conversion & Component Placement
- Converted the verified schematic to the PCB editor canvas.
- Defined the board outline and arranged component footprints logically to support clean power routing and compact board geometry.

![PCB Layout and Component Placement](images/image-02.png)

## Stage 5: Copper Routing & Design Rule Check (DRC)
- Routed copper traces across the board to complete all schematic nets, prioritizing power-path clarity and manufacturable clearances.
- Performed a Design Rule Check (DRC) in EasyEDA to verify trace spacing, pad clearances, and connection integrity.

![Completed PCB Copper Routing](images/image-03.png)

## Stage 6: 3D Preview & Final Inspection
- Generated the 3D PCB preview in EasyEDA to visually inspect component alignment, connector orientation, silkscreen legibility, and overall mechanical fit.
- Confirmed the layout matches the intended USB-C 5V Power Supply form factor prior to fabrication export.

![Final 3D PCB Preview](images/image-04.png)

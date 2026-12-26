# USB-C 5V Power Supply PCB Design Journal

**Project Name:** USB-C Power Supply  
**Software:** EasyEDA Pro (V4.1.128)  
**Target:** Compact 5V DC Power Delivery Breakout Board with Power Indicator LED, Screw Terminal Output, and Custom Mounting Holes.

---

## Step 1: Project Initialization & Schematic Design

* **Date:** December 21, 2026
* **Stage:** Project Setup, Component Selection & Schematic Capture

Created a new project named **`USB-C power supply`** in EasyEDA Pro. Organized the schematic canvas with clear labels for **USB-C (INPUT)**, **+5V (OUTPUT)**, and **MOUNTING HOLES**.

![Project Image 3](https://raw.githubusercontent.com/lokeshkuldeep100-web/USB-C-POWER-SUPPLY-PCB/main/journal%20images/1798280313887.png)

### Circuit & Component Breakdown:
1. **Input Stage (USB-C):**
   * **Connector (`USB1`):** 6-Pin USB Type-C SMD receptacle (`TYPE-C 6P(073)`).
   * **CC Pull-Down Resistors (`R1`, `R2`):** Two $5.1\text{ k}\Omega$ resistors connected from `CC1` and `CC2` pins to `GND` for proper $5\text{V}$ power negotiation.
   * **Decoupling Capacitors (`C1`, `C2`):** Two $100\text{ nF}$ SMD ceramic capacitors (`0805`) wired between `+5V` (`VBUS`) and `GND` to filter noise and stabilize the supply rail.
2. **Power Indicator Stage:**
   * **Current Limiting Resistor (`R3`):** $1\text{ k}\Omega$ resistor connected in series with the indicator LED.
   * **Indicator LED (`LED1`):** Green SMD LED (`KT-0805G`) providing visual power confirmation.
3. **Output Stage (+5V):**
   * **Output Filter Capacitor (`C3`):** $100\text{ nF}$ capacitor placed near the output terminal.
   * **Terminal Block (`U1` / `J2`):** 2-pin PCB screw terminal (`MKDSN 1,5/ 2-5,08`) for `+5V` and `GND` output connections.
4. **Custom Mounting Hole & Documentation:**
   * Created a custom mounting hole device and footprint (`MH_7.5x2.7MM`) with a $7.5\text{ mm}$ outer diameter and $2.7\text{ mm}$ drill hole (`MH1`–`MH4`), tied to `GND`.
   * Added a **USB Max Current Reference Table** directly on the schematic:
     * `0 - 0.66V` $\rightarrow$ $0.5\text{ A}$
     * `0.66 - 1.23V` $\rightarrow$ $1.5\text{ A}$
     * `above 1.23V` $\rightarrow$ $3\text{ A}$
5. **Validation:** Ran **Annotate Designator** and **Check DRC** on the schematic (`Fatal Error: 0, Error: 0, Warning: 0`).

---

## Step 2: PCB Conversion & Initial Component Placement

* **Date:** December 22, 2026 (8:10 PM)
* **Stage:** Netlist Import & Floorplanning

Converted the validated schematic into the PCB editor. All footprints were imported onto the `Top Layer`, and the four `GND`-connected mounting holes (`MH1`–`MH4`) were grouped alongside the USB-C port (`J1`), screw terminal (`J2`), and SMD passives.

![Project Image 4](https://raw.githubusercontent.com/lokeshkuldeep100-web/USB-C-POWER-SUPPLY-PCB/main/journal%20images/1798280430887.png)
### Key Actions:
* Switched workspace units to `mm` for precise mechanical alignment.
* Grouped and staged `MH1`–`MH4` before moving them to the board corners.
* Checked ratlines to plan the shortest path between the USB-C input (`J1`) and screw terminal output (`J2`).

---

## Step 3: Board Outline, Layout, Design Rules & Routing

* **Date:** December 22, 2026 (8:43 PM – 11:55 PM)
* **Stage:** 2D Layout, DRC Setup, Copper Pours & Silkscreen

Positioned all components tightly within a compact, rounded-rectangle **Board Outline** and configured custom manufacturing design rules before routing.

![Project Image 2](https://raw.githubusercontent.com/lokeshkuldeep100-web/USB-C-POWER-SUPPLY-PCB/main/journal%20images/1798280311645.png)

### Key Actions:
* **Mechanical Placement:** Positioned `MH1`–`MH4` symmetrically at the four corners of the board, `J1` on the left edge, `J2` on the right edge, and all SMD components (`C1`–`C3`, `R1`–`R3`, `LED1`) centrally between them.
* **Design Rules:** Configured track clearance, stroke widths (`Min: 0.127 mm`, `Default: 0.254 mm`), via dimensions, and thermal relief spoke settings.
* **Routing & Copper Pours:**
  * Routed `+5V`, `CC1`, `CC2`, and `GND` traces cleanly on the `Top Layer`.
  * Added **Top Layer** copper pour for `+5V` and **Bottom Layer** copper pour for `GND`, stitched with vias for solid current handling.
  * Updated silkscreen polarity (`+`/`-`), `IN`/`OUT` labels, and `POWER LED` text.
* **Branding & Details:**
  * **Top Silkscreen:** Added `HACK CLUB` text and a colorful Hack Club logo image (`Colorful Silkscreen`).
  * **Bottom Silkscreen:** Added date (`23/12/2026`), `HACKCLUB V1.0`, and project graphics.
* **Verification:** Completed PCB **Check DRC** with zero errors (`Operation success!`).

---

## Step 4: 3D Visualization & Mechanical Review

* **Date:** December 23, 2026
* **Stage:** Final 3D Model Inspection

Inspected the finished PCB in EasyEDA Pro's 3D viewer to confirm silkscreen legibility, component clearances, pad plating, and overall board finish.

![Project Image 1](https://raw.githubusercontent.com/lokeshkuldeep100-web/USB-C-POWER-SUPPLY-PCB/main/journal%20images/1798280309247.png)

### Board Specifications:
* **Board Material:** FR-4
* **Board Thickness:** $1.6\text{ mm}$
* **Silkscreen Technology:** Colorful Silkscreen
* **Pad Plating:** Golden (ENIG)
* **Layer Stack:**
  * Top Solder Mask: $0.010\text{ mm}$
  * Top Copper Layer: $0.035\text{ mm}$
  * Dielectric1: $1.510\text{ mm}$
  * Bottom Copper Layer: $0.035\text{ mm}$
  * Bottom Solder Mask: $0.010\text{ mm}$

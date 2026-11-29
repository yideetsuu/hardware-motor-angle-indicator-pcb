# Microcontroller-Free DC Motor Angle Indicator (ICL7107 & KiCad PCB)



A purely hardware-based electromechanical measurement system that tracks and displays the real-time angular position of a DC motor (`000–360°`) on three Common-Anode 7-segment LEDs—**without any microcontroller or firmware**.



The project documents the full engineering lifecycle from initial discrete TTL logic prototyping (**v1**) to the final **ICL7107 (TC7107)** Dual-Slope ADC architecture (**v2**), including Proteus simulation, single-sided KiCad PCB design, DIY toner-transfer fabrication, soldering, mechanical shaft coupling, and reference voltage calibration.



## Engineering Design Evolution



| Iteration | Architecture | Key Components | Outcome / Engineering Decision |

| :---: | :--- | :--- | :--- |

| **v1** | Discrete TTL Pulse Counter & Comparator | `2x 74LS193`, `2x 74LS47`, `2x 74LS85`, `74LS08`, `74LS32`, `TIP122`, `BC547` | Simulated & laid out in KiCad (`hardware/v1_ttl_logic/`). Revised due to TTL input leakage affecting `10 kΩ` pull-downs on `74LS85`, encoder motor sourcing constraints, and high routing density (8 ICs) on a single-layer PCB. |

| **Eval** | Relative Counter / Bar-Graph | `CD4026` / `LM3914` | Eliminated: `CD4026` tracks relative pulses instead of absolute angle; `LM3914` does not drive numeric 7-segment displays. |

| **v2 (Final)** | **Dual-Slope ADC & Direct 7-Segment Driver** | **`ICL7107CPL (TC7107)`**, `10 kΩ` Linear Pot, `3x 7-Segment LED`, `3296W` Trimpot | **Selected & Fabricated.** Reduced IC count from **8 to 1**, eliminated external segment current-limiting resistors, and achieved **absolute angle retention** across power cycles. |



## Final Circuit Architecture (v2 — ICL7107)



![v2 Proteus Schematic](assets/v2_proteus_schematic.png)



- **Angle Sensing (`Pins 30, 31, 32`):** A `10 kΩ` linear potentiometer (`WH148`) mechanically coupled to the low-RPM geared DC motor shaft via a flexible coupling outputs an angle-proportional analog voltage into `VIN+` (`Pin 31`), with `VIN-` (`Pin 30`) and `ACOM` (`Pin 32`) tied to `GND`.

- **Calibration (`Pins 35, 36`):** A multi-turn `10 kΩ` Bourns `3296W` trimpot sets `VREF+` (`Pin 36`) to **`1.00 V`**, establishing a `1 mV = 1°` direct linear display scale.

- **Internal Oscillator (`Pins 38–40`):** `R1 = 100 kΩ` and `C1 = 100 pF` generate a `~48 kHz` clock for ~3 readings/second refresh rate.

- **Dual-Slope Integrator & Auto-Zero (`Pins 27–29, 33–34`):** Configured with `C2 = 100 nF` (reference cap), `R2 = 47 kΩ`, `C3 = 470 nF` (auto-zero), and `C4 = 220 nF` (integrator).

- **Symmetric Power Supply (`Pins 1, 21, 26`):** `+5 V` positive rail (`Pin 1`), `GND` (`Pin 21`), and a dedicated `-4.5 V` negative rail (`Pin 26`) supplied via `3x 1.5 V` AA cells in series for the internal op-amp stage.



## Bill of Materials (v2 Final)



| Component | Qty | Value / Package | Function |

| :--- | :---: | :--- | :--- |

| `ICL7107CPL` | 1 | DIP-40 (Socketed) | 3.5-Digit Dual-Slope ADC & 7-Segment Driver |

| `7-Segment LED` | 3 | Common-Anode (DIP-10) | Real-Time Angle Readout (`000–360`) |

| Linear Potentiometer | 1 | `10 kΩ` (`WH148`) | Shaft Angular Position Sensor |

| Multi-Turn Trimpot | 1 | `10 kΩ` (`3296W`) | `VREF+` (`Pin 36`) Calibration |

| Resistors | 2 | `100 kΩ`, `47 kΩ` (1/4W) | Oscillator & Input Filter |

| Capacitors | 4 | `100 pF`, `100 nF`, `220 nF`, `470 nF` | Oscillator, Reference, Integrator & Auto-Zero |

| Terminal Blocks | 3 | `2x KF301-2P`, `1x KF301-3P` | Power & Sensor Input Connections |

| Geared DC Motor | 1 | `6V–12V` Low-RPM | Mechanical Drive & Angle Actuation |

| Copper Clad Board | 1 | `10×15 cm` Single-Sided FR4 | DIY PCB Substrate |



## KiCad PCB Design & DIY Fabrication



- **Layout Strategy:** Aligned the three 7-segment displays along the upper axis with the `DIP-40` IC centered directly below to minimize the 21 segment routing traces; clustered analog oscillator/integrator passives near Pins `27–40` and placed screw terminals on the board perimeter.

- **Trace Widths:** `1.0–1.2 mm` for power (`+5 V`, `-4.5 V`) and `GND` rails to survive chemical etching and minimize voltage drop; `0.5–0.6 mm` for display segment lines with minimal top-side jumper wires.

- **Fabrication Workflow:** 1:1 laser print on glossy paper → copper cleaning & thermal toner transfer → acid etching → precision drilling (`0.8 mm` for IC/passives, `1.0–1.2 mm` for terminals) → low-to-high profile soldering (socketed `DIP-40` to protect CMOS IC from soldering heat) → shaft coupling & multimeter calibration.



| KiCad Layout (v2) | Toner Transfer | Acid Etching |

| :---: | :---: | :---: |

| ![KiCad Layout](assets/v2_kicad_layout.png) | ![Toner Transfer](assets/fabrication_toner_transfer.jpg) | ![Etching](assets/fabrication_etching.jpg) |



## Contributors

- **Süleyman Özyurt**  Circuit Design, KiCad PCB Layout, Simulation 

- **Mehmet Atabey**  Circuit Design, Prototyping 

- **Serkan karabulut**  Circuit Design, Prototyping, Simulation



*Developed for the Electromechanical Systems course at Isparta University of Applied Sciences (ISUBÜ), Department of Mechatronics Engineering.*


# PowerCore 3V3

**USB-C 1S Li-Po power management and 3.3 V supply PCB**

PowerCore 3V3 is a compact hardware platform that charges a single-cell
lithium-polymer battery, manages power from USB or battery, protects the
battery, and provides a regulated 3.3 V output for embedded projects.

| | |
|---|---|
| **Board revision** | A |
| **Status** | Prototype / engineering design |
| **Battery** | 1S Li-Po (JST-PH 2-pin) |
| **Input** | USB-C 5 V |
| **Output** | 3.3 V, intended for up to 500 mA |
| **Charge current** | Up to approximately 500 mA |
| **Design tool** | KiCad 10.0 |

![PowerCore 3V3 top view](Photos/Top.png)

## Features

- USB-C 5 V input with 5.1 kΩ CC pulldowns
- MCP73871 1S Li-Po charger and system power-path management
- DW01A and FS8205A battery protection
- TPS63802 buck-boost regulator for a stable 3.3 V output
- 1.5 A USB input PTC protection
- Charge and status indication LEDs
- Separate load and battery JST-PH connectors
- KiCad source, fabrication exports, and assembly position files included

## Power Architecture

```text
USB-C 5 V
    │
    ▼
Input PTC + transient protection
    │
    ▼
MCP73871 charger + power path
    ├──────────────────────────┐
    ▼                          ▼
DW01A + FS8205A              VSYS
battery protection           │
    │                        ▼
    ▼                 TPS63802 buck-boost
1S Li-Po battery                │
                                ▼
                              3.3 V
                                │
                                ▼
                           system load
```

## Typical Connections

| Connector | Purpose |
|---|---|
| `USB-C1` | 5 V USB-C input |
| `Battery1` | 1S Li-Po battery |
| `Load1` | 3.3 V system output and ground |

> [!WARNING]
> Li-Po batteries can catch fire or explode if overcharged, over-discharged,
> damaged, shorted, or connected with reversed polarity. Verify the battery
> connector pinout and polarity before every connection.

## Main Components

| Reference | Component | Role |
|---|---|---|
| `U2` | MCP73871-2CCI/ML | Li-Po charger and power-path controller |
| `U3` | DW01A | Battery protection controller |
| `Q1` | FS8205A | Battery discharge and charge protection switches |
| `U4` | TPS63802DLAR | 3.3 V buck-boost regulator |
| `F1` | 1.5 A PTC | USB input over-current protection |
| `USB-C1` | USB-C 16-pin | 5 V power input |
| `Battery1`, `Load1` | JST-PH S2B-PH-K-S | Battery and load connections |

## Electrical Configuration

### Charger

| Setting | Configuration |
|---|---|
| Maximum charge current | `PROG1 = 2 kΩ` |
| Termination current | `PROG3 = 20 kΩ` |
| Input current mode | `SEL = 5 V USB` |
| Charging enabled | `CE` pulled high |
| Safety timer | `TE#` tied to ground |
| Thermal setting | Fixed 10 kΩ resistor to ground |
| Power-path input | `VPCC` tied to USB 5 V |

The approximately 500 mA charge-current setting is a maximum. The MCP73871
can reduce charge current when the load consumes input power or the USB
source cannot supply enough current.

### 3.3 V Output

| Parameter | Value |
|---|---|
| Output voltage | 3.3 V |
| Intended load | Up to 500 mA |
| Regulator | TPS63802 |
| Switching inductor | 0.47 µH |
| Input capacitor | 10 µF |
| Output capacitor | 22 µF |
| Feedback divider | 511 kΩ / 91 kΩ |
| Enable | `VSYS` |
| Mode | Ground |

The buck-boost topology maintains 3.3 V when the battery voltage is both
above and below the regulated output voltage.

### USB-C Input

The USB-C connector is configured for power input:

- `CC1` → 5.1 kΩ → ground
- `CC2` → 5.1 kΩ → ground
- `D1` provides input transient/ESD protection
- `F1` provides 1.5 A PTC input protection

## Battery and Output Polarity

The current KiCad schematic uses:

| JST-PH pin | Connection |
|---|---|
| Pin 2 | Battery positive |
| Pin 1 | Battery negative / `B-` |

JST-PH pin numbering does not define battery cable polarity. Before
connecting a battery, confirm the mating cable and PCB silkscreen markings.
The battery connector should also be clearly labeled with `+` and `-` in
the enclosure or assembly drawing.

## Battery Protection

The protection stage uses a DW01A and the FUXINSEMI FS8205A selected in the
design.

| Q1 pin | Connection |
|---|---|
| 1 | `S1` |
| 2 | `D1/D2` common drain |
| 3 | `S2` |
| 4 | `G2` |
| 5 | `D1/D2` common drain |
| 6 | `G1` |

- `S1` → battery negative `B-`
- `S2` → system ground / `P-`
- `G1` → DW01A `OD`
- `G2` → DW01A `OC`
- `CSI` → 1 kΩ → system ground / `P-`

## Power Budget

For a 500 mA system load:

```text
3.3 V × 0.5 A = 1.65 W
```

Actual usable load and charge current vary with USB supply capability,
charger state, battery voltage, regulator efficiency, PCB temperature, and
component thermal limits.

## Board Views

| Top | Bottom |
|---|---|
| ![Top PCB view](Photos/Top.png) | ![Bottom PCB view](Photos/Bottom.png) |

## Repository Contents

```text
Li-Po_Battery_Charger.kicad_pro  KiCad project
Li-Po_Battery_Charger.kicad_sch  Schematic
Li-Po_Battery_Charger.kicad_pcb  PCB layout
Li-Po_Battery_Charger.rpt        PCB footprint report
Fabrication_Files/
  Gerber/                        Gerber fabrication layers
  Drill/                         Plated and non-plated drill files
  Li-Po_Battery_Charger.csv      BOM
  Li-Po_Battery_Charger-all.pos  Component placement
  Li-Po_Battery_Charger.pdf      Assembly/fabrication output
  Li-Po_Battery_Charger.step     3D PCB model
Photos/
  Top.png                        Top assembly view
  Bottom.png                     Bottom assembly view
```

## Manufacturing

1. Open `Li-Po_Battery_Charger.kicad_pro` in KiCad 10.x.
2. Run Electrical Rules Check (ERC) on the schematic.
3. Run Design Rules Check (DRC) on the PCB.
4. Review the footprint pin mapping, especially `U3` and `Q1`.
5. Confirm battery cable polarity and JST-PH pin assignment.
6. Order a prototype before committing to a larger assembly batch.

The ready-to-manufacture-style export is available in
`Fabrication_Files/`. Submit the Gerber and drill files together with the
exclusion-specific requirements of the chosen PCB manufacturer.

## Prototype Verification Checklist

Before energizing a completed board:

- [ ] Verify the battery connector is wired to the same pinout used by the PCB.
- [ ] Verify no shorts exist from the 5 V, system, battery, and 3.3 V rails to ground.
- [ ] Verify USB-C 5 V polarity and source capability.
- [ ] Verify `U3` and `Q1` pin mapping against their datasheets.
- [ ] Confirm 3.3 V regulation with and without the battery.
- [ ] Test charging behavior both with and without a system load.
- [ ] Verify charge termination, status LEDs, thermal behavior, and battery protection.
- [ ] Verify PTC and regulator thermal derating in the final enclosure.

> [!CAUTION]
> This is a prototype design. It has not been independently certified for
> safety, battery compliance, or production use.

## Applications

- ESP32 and other microcontroller projects
- Battery-powered sensors
- Portable embedded systems
- IoT automation hardware
- Custom electronics prototypes

## Author

**Hossam Mamdouh** — Embedded Systems Engineer

[Portfolio](https://hossam-mamdouh.github.io/)

[LinkedIn](https://www.linkedin.com/in/hossam-mamdouh/)

## License

This repository is licensed under the [MIT License](LICENSE).

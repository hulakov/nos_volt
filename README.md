# NosVolt v2

Universal smart UPS and power board, controlled over I²C.

This is version 2, a complete redesign. Version 1 is available in the git history.

NosVolt takes power from a USB-C adapter or a DC power supply, charges a battery, and switches to that battery without interrupting the outputs when external power is gone. Any I²C controller, such as an ESP32, can monitor and control it.

## Overview

| | |
|---|---|
| **USB-C input** | Up to 20 V and 100 W. For example: PD 65 W (20 V, 3.25 A), PD 20 W (9 V, 2.22 A), QC 18 W (9 V, 2 A), plain USB (5 V, 2 A) |
| **DC input** | Up to 20 V |
| **Battery** | 3S or 4S, Li-ion or LiFePO4 |
| **12 V output** | 2 channels, 4 A total |
| **USB-C output** | 45 W, PD 3.0 / PPS and QC |
| **5 V controller supply** | 1 A, always on |
| **Control** | I²C and an interrupt line, 3.3 V |

A weak source still works. If the outputs need more than it can give, charging slows down first, then the battery covers the difference.

## Architecture

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 60, "padding": 10, "diagramPadding": 2}}}%%
flowchart LR
    IN(USB-C input) --> PD[CH224A<br/>USB-C PD sink] --> D1[LTC4412<br/>ideal diode 1]
    DC(DC input) --> D2[LTC4412<br/>ideal diode 2]
    D1 --> CHG[SC8886<br/>charger and<br/>power path]
    D2 --> CHG
    BAT(Battery<br/>3S or 4S) <--> CHG
    CHG --> VSYS{{VSYS}}

    VSYS --> B12[TPS55288<br/>12 V supply]
    B12 --> INA1[INA3221<br/>channels 1, 2]
    INA1 --> S1[12 V switch 1] --> O121(12 V out 1)
    INA1 --> S2[12 V switch 2] --> O122(12 V out 2)

    VSYS --> BUSB[TPS55288<br/>USB-C supply]
    BUSB --> SW[SW2303<br/>USB-C source] --> OUSB(USB-C out)

    VSYS --> B5[MP2315<br/>5 V supply]
    B5 --> INA2[INA3221<br/>channel 3] --> O5(Controller<br/>supply)

    classDef i2c fill:#2e7d32,stroke:#1b5e20,color:#ffffff
    class PD,CHG,B12,BUSB,SW,INA1,INA2 i2c
```

```mermaid
%%{init: {"flowchart": {"minNodeWidth": 60, "padding": 10, "diagramPadding": 2}}}%%
flowchart LR
    subgraph Legend
        direction LR
        L1(Connector) ~~~ L2[On the I²C bus] ~~~ L3[Not on the bus] ~~~ L4{{Power rail}}
    end

    classDef i2c fill:#2e7d32,stroke:#1b5e20,color:#ffffff
    class L2 i2c
```

VSYS is the common internal rail. External power feeds it when connected, the battery otherwise.

Two more chips are on the bus but not in the power path: LM75A ×2 (temperature) and PCF8574T (12 V channel switches and interrupts).

### Metrics and control

| Chip | Address | Reports | Controls |
|---|---|---|---|
| CH224A | 0x22 / 0x23 | Input protocol, adapter voltages and current | Requested input voltage |
| SC8886 | 0x6B | Input voltage and current, battery voltage, charge and discharge current, VSYS voltage, faults | Charge voltage and current, input current limit |
| TPS55288, 12 V | 0x75 | Overcurrent, short circuit and overvoltage faults | On/off, total 12 V current limit |
| TPS55288, USB-C | 0x74 | Same faults | On/off, voltage, current limit |
| SW2303 | 0x3C | Output protocol, requested voltage, output voltage and current | Maximum USB-C power |
| INA3221 | 0x40 | Voltage and current: 12 V channel 1, 12 V channel 2, controller supply | - |
| LM75A ×2 | 0x49, 0x4A | Temperature near the charger and near the converters | - |
| PCF8574T | 0x21 | Which chip raised an interrupt | 12 V channels 1 and 2 |

## Key design decisions

- **No microcontroller on the board.** An external controller manages every chip directly over I²C.
- **Battery switchover works without a controller.** So does the controller supply. Everything else is decided in software.
- **Outputs survive a controller restart.** Outputs that are already running stay on. After a complete power loss, 12 V and USB-C wait for the controller to start them.
- **Every output is switched separately.** Both 12 V channels and USB-C can be turned off in software. The controller supply cannot.
- **Overheat protection is in software.** The controller reads both temperature sensors and decides what is normal, what is a warning and when to shut down. If the controller hangs, only the built-in thermal protection of the power chips remains.
- **Battery use is controlled in software.** Charging can be stopped, and the board can be told to run from the battery while external power is connected. Fully disconnecting the battery is the job of the BMS.
- **Battery management is separate.** Cell balancing and cell protection belong to an external BMS.

## Module design

Modules are listed in the order they are designed and tested.

### 1. Controller supply, 5 V

[MP2315](datasheets/MP2315.pdf) buck converter, transistors built in. Always on.

### 2. I²C and monitoring

[INA3221](datasheets/INA3221.pdf), [LM75A](datasheets/LM75A.PDF) ×2, [PCF8574T](datasheets/PCF8574.pdf).

- INA3221 covers only the outputs that the power chips do not measure themselves. Shunts are 10 mΩ.
- An AP2112K-3.3 LDO powers these chips from the 5 V controller supply. They need only a few milliamps, and the 12 V channels stay on even if the controller is disconnected.
- The 3V3 pin of the I²C connectors is not connected to this supply.
- Pads for optional pull-up resistors, for controllers that do not have their own.

**Interrupts.** PCF8574T collects the alert signals and pulls the shared INT line low when any of them changes. The controller reads PCF8574T to see which chip needs attention, then reads the details from that chip. INT is pulled up to 3.3 V on the board. Using it is optional, polling works too.

| PCF8574T pin | Direction | Signal |
|---|---|---|
| P0, P1 | Output | 12 V channels 1 and 2 |
| P2 | Input | SC8886 CHRG_OK: external power lost or charger fault |
| P3 | Input | INA3221 Critical: overcurrent |
| P4 | Input | INA3221 Warning: high current |
| P5 | Input | LM75A OS, both sensors together: overheating |
| P6 | Input | TPS55288 USB-C INT: short circuit, overcurrent, overvoltage |
| P7 | Input | TPS55288 12 V INT: same faults |

A new voltage request from SW2303 does not raise an interrupt, so SW2303 still has to be polled.

**Low power.** On battery, with the 12 V and USB-C outputs off, INA3221 and LM75A can be put to sleep over I²C. The board then draws about 1.8 mA from the battery (calculated for 3S, without the controller). PCF8574T stays awake, so INT can wake the controller when external power returns. There are no LEDs that are always on.

### 3. 12 V output

[TPS55288](datasheets/TPS55288.pdf) buck-boost converter with two switched channels.

- **Why buck-boost:** the battery voltage can be above or below 12 V.
- **Transistors:** 2× [BSC093N04LSG](datasheets/BSC093N04LSG.PDF) for the converter (the other two are built in), [AO4407A](datasheets/AO4407A.pdf) for each channel, driven by [BSS138](datasheets/BSS138.pdf).
- **Inductor:** 4.7 µH.
- **Current limit:** set in software in 50 mA steps, shared by both channels.
- **Feedback:** internal, which leaves the FB/INT pin free for the interrupt. The software must select the feedback ratio 0.0752, which limits the output to about 16 V. The default ratio allows more than 20 V.
- **Overvoltage protection:** protects 12 V devices if the software sets a wrong voltage. A 13 V Zener diode (BZT52C13) from the output drives the gate of a BSS138, which pulls the EN pin of TPS55288 low at about 14 to 15 V. This turns the converter off and resets its registers, so the output stays off until the controller sets it up again. Not final, see [Open questions](#open-questions).
- **Voltage spikes:** SMBJ15A at the output.

### 4. USB-C output

[TPS55288](datasheets/TPS55288.pdf) and [SW2303](datasheets/SW2303.pdf) ([registers](datasheets/SW2303_registers.pdf), in Chinese).

- SW2303 talks to the connected device. The controller reads the requested voltage from it and sets that voltage on TPS55288. If the controller hangs, the voltage stays at its last value.
- **Transistors:** 2× BSC093N04LSG for the converter, AO4407A for the output switch.
- **Limits:** power in 1 W steps (SW2303), current in 50 mA steps (TPS55288).
- **Bus isolation:** SW2303 is powered from the USB-C converter, so it has no power while the output is off. In that state it can hold the I²C lines low and block the whole bus. Two BSS138 transistors disconnect it until it is powered: source to SW2303, drain to the bus, gate to SW2303 VDD ([AN97055](datasheets/AN97055_I2C_isolation.pdf), section 2.3.4).
- **Restart timing:** keep the output off and discharged for at least 110 ms, then wait 100 ms after switching it on before accessing SW2303.

### 5. Inputs

**USB-C:** [CH224A](datasheets/CH224A.pdf).

- Requests up to 20 V. A 120K resistor sets this by default, so no controller is needed.
- The 28 V profile must never be requested.

**DC:** up to 20 V. A 24 V supply must not be used, see below.

**Both inputs:**

- An ideal diode on each input ([LTC4412](datasheets/LTC4412.PDF) with AO4407A) keeps one source from feeding the other. If both are connected, the higher voltage is used.
- SMBJ20A protects each input from short voltage spikes.
- **Why not 24 V:** SC8886 is rated for 24 V at most and may shut down its input from 25 V. A 24 V supply with a normal 5 % tolerance can reach 25.2 V. SMBJ20A also starts to conduct at about 22 V.

### 6. Charger and battery

[SC8886](datasheets/SC8886.pdf) buck-boost charger, which also switches between external power and the battery.

- **Transistors:** 4× BSC093N04LSG for the converter, [AON6407](datasheets/AON6407.pdf) for the battery switch.
- **Charge current is 0 by default.** Charging starts only after the controller sets it. The exception is a deeply discharged battery, which gets 128 mA for up to 30 minutes.
- **Charging stops if the controller is lost.** The charger's 175 s watchdog stays enabled.
- **Battery protection:** a fuse.
- **Connection spikes:** SMBJ20A at the battery connector.
- **Current shunts:** 10 mΩ. The battery one carries up to about 12 A (1.4 W), so it is a 2512 part rated for 3 W.

**Loop compensation.** The parts on the COMP1 and COMP2 pins set how fast the charger reacts to changes. The datasheet gives no values. The starting point comes from a [third-party schematic](https://e2e.ti.com/cfs-file/__key/communityserver-discussions-components-files/196/gwi_5F00_19v_5F00_pwr_5F00_mb_5F00_v10_5F00_20231221b_2800_2_2900_.pdf) that lists separate values for each chip, and it has not been tested here:

| Pin | Resistor and capacitor in series | Second capacitor to ground |
|---|---|---|
| COMP1 | 100K, 1 nF | 10 pF |
| COMP2 | 330K, 1 nF | 220 pF |

SC8886S needs different values, so its circuits cannot be copied as they are. On the first revision these six parts are 0603 or larger, with test pads next to them, so that they are easy to replace.

**Set by resistors:**

| Parameter | Value |
|---|---|
| Number of cells | 3S: 120K, 4S: 300K (CELL_PRES pin, 100K upper resistor) |
| Inductor type | 137K for 2.2 µH (IADP pin). Made of two resistors in series: 130K + 6.8K |
| Highest allowed input current | Divider on the ILIM_HIZ pin. Software can go lower, not higher |

**Set in software:**

| Parameter | Range |
|---|---|
| Charge voltage | 8 mV steps |
| Charge current | 0 to 8.128 A, 64 mA steps |
| Input current limit | 50 mA steps, 3.3 A by default |
| Lowest input voltage | 64 mV steps. Below it the charger reduces its load on the source |

The cell resistor loads safe defaults for that number of Li-ion cells. For LiFePO4 the software must set a lower charge voltage before it enables charging:

| Cells | Li-ion, default | LiFePO4, set in software |
|---|---|---|
| 3S | 12.6 V | 10.95 V |
| 4S | 16.8 V | 14.6 V |

SC8886 accepts any charge voltage from the software, even one too high for the installed battery. The BMS is the last line of protection.

## Connectors

| Connector | Type |
|---|---|
| USB-C input, USB-C output | USB-C |
| DC input | KF301-2P screw terminal, 5.08 mm |
| Battery | XT60PW-M, on the board edge |
| 12 V output ×2 | KF301-2P screw terminal, 5.08 mm |
| Controller supply | JST 1.25 mm, 2 pins |
| I²C ×2 | JST 1.25 mm, 4 pins: GND, 3V3, SDA, SCL. The second one passes the bus through |
| Interrupt, optional | JST 1.25 mm, 2 pins: INT, GND |

## Connecting to NosHub

NosHub is an ESP32-S3 board with a touch display. It can act as the controller for NosVolt.

| Cable | NosVolt | NosHub | Wires |
|---|---|---|---|
| Power | Controller supply, 2 pins | J2 PWR_5V, 2 pins | 5 V, GND |
| Data | I²C, 4 pins | J7 or J9 I2C_EXT, 4 pins | GND, SDA (IO16), SCL (IO15). NosVolt does not use 3V3 |
| Interrupt, optional | Interrupt, 2 pins | J4 I2S1_3V3, 5 pins | INT to pin 3 (GPIO3), GND to pin 2. Pins 1, 4 and 5 are not connected |

- GPIO3 can wake the ESP32-S3 from deep sleep. J4 cannot be used for a microphone at the same time.
- NosHub already has 2.2K pull-up resistors on SDA and SCL, so the optional ones on NosVolt stay empty.
- The bus runs at 100 kHz, the limit of PCF8574T.

### I²C addresses

Both boards share one bus. There are no address conflicts.

| Address | NosHub | NosVolt | Function |
|---|---|---|---|
| 0x10 | VEML7700 | - | Light sensor |
| 0x20 | PCF8574T | - | I/O expander |
| 0x21 | - | PCF8574T | I/O expander |
| 0x22 or 0x23 | - | CH224A | USB-C input |
| 0x3C | - | SW2303 | USB-C output |
| 0x40 | - | INA3221 | Power monitor |
| 0x48 | LM75A | - | Temperature sensor |
| 0x49 | - | LM75A | Temperature sensor |
| 0x4A | - | LM75A | Temperature sensor |
| 0x5A | DRV2605L | - | Haptic driver |
| 0x5D or 0x14 | GT911 | - | Touch controller |
| 0x6B | - | SC8886 | Charger |
| 0x74 | - | TPS55288 | USB-C converter |
| 0x75 | - | TPS55288 | 12 V converter |

PCF8574T and LM75A are used on both boards. Their addresses are set by the A0 to A2 pins, which must be wired as in this table. Any other I²C device added to the bus must avoid all of these addresses.

## Notes

- **12 V channels are on by default.** The outputs of PCF8574T are high after power-on, so both 12 V switches are closed. The controller must turn off the channels it does not need before it starts the 12 V converter.
- **PPS is turned off at first.** In this USB-C mode the device keeps asking for small voltage changes, and the controller must follow them in time. SW2303 has no interrupt, so the controller polls it every 10 ms while a device is connected. Start with the fixed 5, 9, 12, 15 and 20 V, then test PPS.
- **Flashing NosHub over USB.** If NosVolt has no power, its unpowered chips can block the shared I²C bus, and the touch screen of NosHub stops working. Unplug the I²C cable or power NosVolt first.

## Open questions

- **12 V overvoltage protection.** The interrupt from the 12 V TPS55288 stays, so its FB/INT pin cannot be used for a feedback divider. The Zener circuit has a weak point: the converter stops when EN drops below 1.23 V, but its registers are reset only below 0.4 V. It may therefore keep turning on and off at about 14 to 15 V instead of staying off. A capacitor and a diode at the gate of the BSS138 should hold EN low long enough. Decide on the final circuit and test it.

## First revision

Every module can be isolated and tested separately, so that a mistake in one does not hide mistakes in the others.

- **Power jumpers**, open until the module is checked: input to SC8886, VSYS to each of the three converters, USB-C converter to SW2303, 5 V to the controller connector.
- **I²C jumpers** on SDA and SCL of every module.
- **Test pads** on all power rails, switching nodes, internal chip supplies, I²C and enable lines, with GND next to each module.

### To verify

- SC8886 stability: the converter may oscillate with the wrong COMP1 and COMP2 parts. The author of a [similar UPS](https://oshwhub.com/kevin1415926/sk150c-expansion-board-four-stri) could not make the plain SC8886 work on a board designed for SC8886S. First power-up is without a battery, with a current-limited supply and an oscilloscope on the switching nodes and VSYS.
- SC8886 recharging: on [one laptop](https://github.com/bin4re/ulank6-charge-limit) the charger did not start again after a full charge until the charge voltage and current were written again. Check whether this happens here.
- USB-C output: how quickly the voltage follows the request when it passes through the controller.
- 12 V overvoltage protection: the exact voltage at which it trips, and that the output stays off afterwards.
- Low power: the actual current drawn from the battery.
- Battery and DC connection: the voltage spike when a live connector is plugged in. SC8886 is rated for 29 V and MP2315 for 28 V.
- SW2303: starts in I²C mode behind the isolation transistors.
- CH224A: has no power when USB-C is unplugged. Check that it does not block the I²C bus in that state.
- Total power limits, especially with a 3S battery.

## Similar projects

| Project | What is useful |
|---|---|
| [SK150C battery power supply](https://oshwhub.com/kevin1415926/sk150c-expansion-board-four-stri), [firmware](https://github.com/Kevin-2450/-UPS-) | The closest charger design: SC8886S, 4S battery, USB-C PD input, charging at up to 100 W with a fan |
| [100W-Charging-PCB](https://github.com/Redherring32/100W-Charging-PCB) | KiCad layout for BQ25713, a similar charger from TI |
| [mains-aegis](https://github.com/IvanLi-CN/mains-aegis) | UPS with TPS55288 and INA3221 |
| [Noora UPS](https://hackaday.io/project/207472-an-advanced-ups-for-every-sbc) | UPS with TPS55288, USB-C PD or DC input, 1S to 4S battery |
| [Sirith Pico](https://hackaday.io/project/202095-sirith-pico/details) | Open power board in KiCad: USB-C PD input, 2S or 3S battery, switched outputs |

Check the license of each project before reusing any part of it.

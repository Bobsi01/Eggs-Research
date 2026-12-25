# **EGGSFERT IOT HARDWARE WIRING AND SYSTEM SCHEMATIC SPECIFICATION**

This document shows how the Eggsfert reactor is wired: its power supply, liquid path, controller boards, and pin connections. The *IoT Hardware Specification* describes the parts themselves.

**Status.** The pin assignments match the current controller software. The full reactor has not yet been assembled and tested. Parts marked *planned* are not yet wired.

**Safety rule for this version.** The crusher, agitator, pump, and drain valve are locked in software, so the reactor only monitors. The operator pours, mixes, and drains by hand. The conditions for unlocking the actuators are in Chapters 1 to 3, Table 3.7.2.

---

## **1. Power and Liquid Path**

**Motors and sensors use separate power lines so that motor noise does not disturb the readings.** A 12 V supply feeds the motors, pump, and valve directly. Step-down converters provide 5 V for the boards and sensors. The two sides share ground at only one point. Figure 1 shows the layout.

**Figure 1**

*Power Supply and Liquid Path*

```mermaid
flowchart LR
    AC["220 V AC, through a 500 VA UPS"] --> SMPS["12 V 15 A power supply"]

    subgraph PowerBus["12 V side: motors and valve (locked)"]
        SMPS --> L298N["Motor driver"] --> CRUSHER["Crusher motor"]
        SMPS --> RELAY["4-channel isolated relays"]
        RELAY --> PUMP["Dosing pump"]
        RELAY --> VALVE["Drain valve, normally closed"]
    end

    subgraph LogicRail["5 V and 3.3 V side: boards and sensors"]
        SMPS --> BUCK["5 V step-down converters"] --> MCU["Controller boards"]
        BUCK --> PHMOD["pH probe board"] --> DIV["2:1 voltage divider"] --> ADS["External 16-bit pH converter (planned)"] --> MCU
        MCU --- HX["Load-cell converter and 5 kg load cell"]
        MCU --- TEMP["Temperature probe"]
    end

    subgraph FluidPath["Liquid path"]
        VESSEL["5.0 L vessel, 4.0 L of liquid"] --> FILTER["80-mesh steel filter"]
        FILTER --> VALVE2["Drain valve (locked)"]
        FILTER --> BYPASS["Manual valve (used in this version)"]
    end
```

*Note.* The drain valve appears twice: once on the power side and once on the liquid side.

The wiring has these protections:

- **Voltage spikes.** A flyback diode across each motor, pump, and valve coil absorbs the spike when it turns off.
- **Relays.** They are electrically isolated and start in the OFF position, so nothing runs when the boards turn on.
- **pH signal.** The probe board can give up to 5.0 V, which is too high for the converter. The 2:1 divider lowers it to 2.50 V at most.
- **Sensor supply.** Small capacitors (100 nF and 10 µF) near the load-cell and pH converters smooth their power.
- **Time limits.** The crusher may run for at most 60 seconds and the pump for at most 15 seconds, in supervised tests only.

---

## **2. Controller Boards and Pin Connections**

**The reactor uses two ESP32-S3 boards so that measuring is kept apart from the screen and Wi-Fi.** Board 1 reads the sensors, checks safety, and stores records. It has no active radio. Board 2 runs the touch screen, Wi-Fi, and Bluetooth. Figure 2 shows how they connect, and Tables 1 and 2 list the pins. Table 1 covers Board 1 and Table 2 covers Board 2.

**Figure 2**

*Two-Board Wiring*

```mermaid
flowchart LR
    subgraph Node1["Board 1: sensors, safety, and storage"]
        IN["Load cell, pH probe, temperature probe, emergency stop (planned)"] --> C1["ESP32-S3"]
        C1 --> CARD["Memory card"]
        C1 --> ACT["Relays and motor signals (locked)"]
    end
    subgraph Node2["Board 2: screen and network"]
        C2["ESP32-S3"] --> TFT["4.0-inch touch screen"]
        C2 --> NET["Wi-Fi and Bluetooth"]
    end
    C1 <-->|"Serial cable"| C2
    NET <-->|"Encrypted upload; server confirms each saved record"| SRV["Server and database"]
```

### **2.1 Board 1 Pins**

**Table 1**

*Pin Connections of the Controller Board*

| Part | Pin (GPIO) | Notes |
| --- | --- | --- |
| Temperature probe (DS18B20) | 4 | 4.7 kΩ pull-up resistor; the batch goes on hold at 45.0 °C or higher |
| Load-cell converter (HX711) | 5 (data), 6 (clock) | Calibration from 0 to 5 kg still to be done |
| pH probe board, present bench wiring | 7 | Through a 10 kΩ and 15 kΩ divider, for testing only |
| External pH converter (ADS1115) | To be assigned | Planned, with the 2:1 divider; its pins and driver are not yet in the software |
| Emergency stop switch | 8 | Normally closed; the switch is still to be installed |
| Memory card | 10, 11, 12, 13 | One record per minute |
| Agitator | 14 | Locked |
| Crusher | 15 (relay), 16 (speed) | Locked; motor stall protection still to be added |
| Link to Board 2 | 17 (send), 18 (receive) | 330 to 1,000 Ω resistors in series and a shared ground |
| Drain valve relay | 21 | Locked; opens only after candidate review, at pH 5.20 or higher and below 45.0 °C |
| Dosing pump relay | 38 | Locked; vinegar is poured by hand |
| Liquid-level sensor (optional) | 1, 2 | Not installed |

### **2.2 Board 2 Pins**

**Table 2**

*Pin Connections of the Display Board*

| Part | Pin (GPIO) | Notes |
| --- | --- | --- |
| Touch screen display (ST7796S, 480 x 320) | 9, 10, 11, 12, 13, 14, 21 | Data/command, chip select, data out, clock, data in, reset, backlight |
| Touch sensor (FT6336) | 4, 5, 6, 7 | Data, clock, reset, interrupt |
| Link to Board 1 | 17 (send), 18 (receive) | Send and receive wires are crossed between boards |
| Wi-Fi and Bluetooth | Built in | Wi-Fi settings are loaded before use |

No pin is used twice in either table, so the two-board design has no wiring conflicts.

---

## **3. Manual Draining**

**The manual valve follows the same release limits as the locked drain valve.** The proposed rule is that the operator opens it only when all of these are true:

1. A calibrated probe reads pH 5.20 or higher.
2. The liquid is below 45.0 °C.
3. The sensor readings are valid.
4. The readings have stayed steady for the required waiting time.
5. The batch log is complete.

A batch that will be discarded follows a separate supervised disposal record and is never bottled.

---

## **4. Work Remaining on the Wiring**

These items must be finished before the related activity in Chapters 1 to 3, Table 3.7.2:

- connect the external pH converter and its divider, and correct pH for temperature;
- calibrate the load cell from 0 to 5 kg;
- check the vessel's free space, venting, and spill containment;
- install the emergency stop switch, motor stall protection, and valve position feedback, and check relay faults;
- connect the calibration and completion screens; and
- test restart after a power outage.



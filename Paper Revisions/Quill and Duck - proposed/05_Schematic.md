# **EGGSFERT IOT HARDWARE WIRING AND SYSTEM SCHEMATIC SPECIFICATION**

This document shows how the Eggsfert reactor is wired: its power supply, liquid path, controller boards, and pin connections. The *IoT Hardware Specification* describes the parts themselves.

**Status.** The pin assignments match the current controller software. The full reactor has not yet been assembled and tested. Parts marked *planned* are not yet wired.

**Safety rule for this version.** The crusher, agitator, pump, and drain valve are locked in software, so the reactor only monitors. The operator pours, mixes, and drains by hand. The conditions for unlocking the actuators are in Chapters 1 to 3, Table 3.7.2.

---

## **1. Power and Liquid Path**

**Motors and sensors use separate power lines so that motor noise does not disturb the readings.** A 12 V supply feeds the motors, pump, and valve directly. Step-down converters provide 5 V for the boards and sensors. The two sides share ground at only one point. Figure 1 shows the layout.

**Figure 1**

*Power Supply and Liquid Path*

![Power supply and liquid path](figures/power_and_liquid_path.svg)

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
%%{init: {"theme": "base", "fontFamily": "Segoe UI, Inter, Arial, sans-serif", "themeVariables": {"fontFamily": "Segoe UI, Inter, Arial, sans-serif", "fontSize": "16px", "primaryColor": "#E9F4EC", "primaryBorderColor": "#1F6B3A", "primaryTextColor": "#1F2D24", "lineColor": "#5B6B61", "textColor": "#1F2D24", "clusterBkg": "#F8FAF8", "clusterBorder": "#C9D6CC", "edgeLabelBackground": "#FFFFFF", "titleColor": "#1F2D24"}, "flowchart": {"curve": "basis", "nodeSpacing": 34, "rankSpacing": 42, "padding": 14, "wrappingWidth": 210, "subGraphTitleMargin": {"top": 6, "bottom": 12}}}}%%
flowchart TB
    subgraph Node1["Board 1: sensors, safety, and storage"]
        IN("Load cell, pH probe, temperature probe, emergency stop (planned)"):::ext --> C1("<b>ESP32-S3</b>"):::strong
        C1 --> CARD[("Memory card")]:::store
        C1 --> ACT("Relays and motor signals (locked)"):::plan
    end
    subgraph Node2["Board 2: screen and network"]
        C2("<b>ESP32-S3</b>"):::strong --> TFT("4.0-inch touch screen"):::main
        C2 --> NET("Wi-Fi and Bluetooth"):::main
    end
    C1 <-->|"Serial cable"| C2
    NET <-->|"Encrypted upload; server<br/>confirms each saved record"| SRV[("Server and database")]:::store
    classDef main fill:#E9F4EC,stroke:#1F6B3A,stroke-width:1.5px,color:#1F2D24
    classDef strong fill:#1F6B3A,stroke:#1D5630,stroke-width:1.5px,color:#FFFFFF
    classDef ext fill:#FBEFE6,stroke:#C2683A,stroke-width:1.5px,color:#3A2416
    classDef store fill:#E8F1F9,stroke:#3B7DB8,stroke-width:1.5px,color:#16293A
    classDef ask fill:#FFF6DB,stroke:#C79A1B,stroke-width:1.5px,color:#3A2E08
    classDef stop fill:#FCEAEA,stroke:#B83A3A,stroke-width:1.5px,color:#3D1414
    classDef plan fill:#FFFFFF,stroke:#7A8A80,stroke-width:1.5px,stroke-dasharray:5 4,color:#1F2D24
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



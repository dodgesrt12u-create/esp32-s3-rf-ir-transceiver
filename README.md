# ESP32-S3 RF, NFC & IR Transceiver Board

## Description
[I made this project for multi protocol wireless testing and many activities contains many modules especially the cheapest module that save the coordinates of the location. project is for educational purpose only]

### Key Features
- [instead of messy jumperwire i designed this PCB]
- [I customised many pin configuration]







## Bill of Materials (BOM)

```text
┌─────┬─────┬─────────────────────────────┬────────────────────┬────────────────────┬─────────────┬─────────────┐
│ No. │ Qty │ Component / Value           │ Designators        │ Footprint          │ LCSC Part   │ Robu.in SKU │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 1   │ 1   │ 100nF Capacitor (1206)      │ C1                 │ C1206              │ C5137468    │ 596586      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 2   │ 2   │ 10uF Capacitor (1206)       │ C2, C3             │ C1206              │ C13585      │ 1090076     │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 3   │ 1   │ 100nF Capacitor (1206)      │ C4                 │ C1206              │ C309030     │ 596586      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 4   │ 1   │ CC1101 Transceiver Module   │ CC1                │ CC1101-FOOTPRINT   │ -           │ R207795     │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 5   │ 1   │ IR Transmitter (3-Pin)      │ D1                 │ HDR-M-2.54_1X3     │ -           │ 766353      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 6   │ 1   │ ExpNext Display (8-Pin)     │ DIS1               │ HDR-TH_8P-P2.54    │ C2897390    │ 555698      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 7   │ 2   │ 2-Pin Power Header (5V/BAT) │ J5V, JBAT          │ HDR-TH_2P-P2.54    │ C6114582    │ 470829      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 8   │ 1   │ CATALEX MicroSD Adapter     │ P1                 │ HDR-M-2.54_1X6     │ -           │ 11566       │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 9   │ 5   │ 10kΩ Resistor (1206)        │ R1, R2, R3, R4, R5 │ R1206              │ C17902      │ 662903      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 10  │ 5   │ Tactile Push Button (6x6mm) │ SW1-SW5            │ SW-TH_4P-L6.0-W6.0 │ C393938     │ 615295      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 11  │ 1   │ ESP32-S3-DEVKITC-1-N8R8     │ U1                 │ CONN-TH_ESP32-S3   │ C20541519   │ R186282     │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 12  │ 1   │ nRF24L01+PA+LNA Module      │ U2                 │ COMM-TH_NRF24L01   │ C9900187674 │ 18826       │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 13  │ 1   │ NEO-6M-0-001 GPS Module     │ U3                 │ HDR-TH_4P-P2.54    │ -           │ 11782       │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 14  │ 1   │ PN532 NFC Module (4-Pin)    │ U4                 │ HDR-TH_1X4P        │ C9900236824 │ 699611      │
├─────┼─────┼─────────────────────────────┼────────────────────┼────────────────────┼─────────────┼─────────────┤
│ 15  │ 1   │ KY-022 IR Receiver Module   │ U5                 │ HDR-M-2.54_1X3     │ -           │ 44258       │
└─────┴─────┴─────────────────────────────┴────────────────────┴────────────────────┴─────────────┴─────────────┘
```

### Component Sourcing Links (Robu.in)
* **Item 1 & 3 (`C1`, `C4`):** [100nF 1206 SMD Ceramic Capacitor (SKU: 596586)](https://robu.in)
* **Item 2 (`C2`, `C3`):** [10uF 50V 1206 SMD Capacitor (SKU: 1090076)](https://robu.in)
* **Item 4 (`CC1`):** [EBYTE E07-M1101D-SMA CC1101 433MHz Module (SKU: R207795)](https://robu.in)
* **Item 5 (`D1`):** 38kHz IR Transmitter Sensor Module (SKU: 766353)
* **Item 6 (`DIS1`):** [2.54mm 1x40 Pin Female Single Row Header Strip (SKU: 555698)](https://robu.in)
* **Item 7 (`J5V`, `JBAT`):** [1x40 Pin 2.54mm Male Berg Strip Connector (SKU: 470829)](https://robu.in)
* **Item 8 (`P1`):** [Micro SD Card Reader Module (SKU: 11566)](https://robu.in)
* **Item 9 (`R1`–`R5`):** [10kΩ 1/4W 1206 SMD Resistor (SKU: 662903)](https://robu.in)
* **Item 10 (`SW1`–`SW5`):** [6x6x5mm Tactile Push Button Switch (SKU: 615295)](https://robu.in)
* **Item 11 (`U1`):** [Espressif ESP32-S3-DevKitC-1-N8R8 Development Board (SKU: R186282)](https://robu.in)
* **Item 12 (`U2`):** [2.4GHz NRF24L01+PA+LNA SMA Wireless Transceiver (SKU: 18826)](https://robu.in)
* **Item 13 (`U3`):** [NEO-6M GPS Module with EEPROM (SKU: 11782)](https://robu.in)
* **Item 14 (`U4`):** [PN532 NFC RFID Reader Writer Module V3 (SKU: 699611)](https://robu.in)
* **Item 15 (`U5`):** [Infrared IR Receiver Module (SKU: 44258)](https://robu.in)
* 







## schematic



![Schematic Diagram](schematic.svg)

## PCB
![PCB Layout](pcb.png)





# Portable Emergency Communication Relay Network

A portable embedded communication system designed to provide GPS location tracking and emergency messaging in environments without cellular or internet infrastructure.

PECRN uses an STM32 field unit, LoRa wireless communication, an Arduino relay node, and a PC-based base station to deliver GPS telemetry, system status, and emergency SOS messages.

The project also includes a custom two-layer Arduino UNO R4 WiFi shield designed in KiCad to integrate the relay node's communication, power distribution, voltage translation, and protection circuitry.

## Status

- Milestone 1 Complete - GPS Integration
- Milestone 2 Complete - OLED Display Integration
- Milestone 3 Complete - GPS and OLED Integration
- Milestone 4 Complete - LoRa Communication and STM32 Field Unit
- Milestone 5 Complete - Three-Node Reliable Relay Network
- Milestone 6 Complete - Custom Relay Node PCB Design (Rev A)

The three-node communication prototype has been functionally demonstrated using development boards and discrete hardware.

The custom Rev A relay node PCB design, design verification, and manufacturing preparation have been completed.

Physical PCB fabrication, hardware validation, battery-powered deployment, and enclosure development are reserved for future development.

## Project Highlights

| Category | Implementation |
|---|---|
| Field Microcontroller | STM32 NUCLEO-F446RE |
| Relay Microcontroller | Arduino UNO R4 WiFi |
| Wireless Communication | 915 MHz LoRa |
| Communication Protocol | PECRN Protocol V1 |
| Embedded Interfaces | UART, I2C, GPIO |
| Reliability | Acknowledgements, retransmission, packet queue |
| Emergency Messaging | SOS priority and GPS fallback |
| Base Station | Python |
| PCB Design | KiCad 10.0.6 |
| PCB Architecture | Two-layer Arduino shield |
| Power Protection | Resettable PTC fuse and Schottky diode |
| Voltage Translation | TXU0202DCUR |
| Development Status | Functional prototype and completed PCB design |

## Custom Relay Node PCB - Rev A

<img src="images/milestone6_pcb_3d_top.png" width="700">

KiCad 3D rendering of the custom Arduino UNO R4 WiFi relay shield. Physical fabrication and validation remain pending.

# Progress

- [x] GPS module integration
- [x] UART communication verified
- [x] GPS fix acquired
- [x] OLED display integration
- [x] GPS coordinates displayed on OLED
- [x] LoRa module verification
- [x] STM32 ↔ RYLR998 UART communication
- [x] Point-to-point LoRa communication
- [x] STM32 field unit → Arduino receiver wireless transmission
- [x] Bidirectional LoRa communication
- [x] GPS coordinate transmission over LoRa
- [x] Three-node relay network
- [x] Field → Relay → Base communication
- [x] PECRN Protocol V1
- [x] Packet identification
- [x] Field → Relay acknowledgements
- [x] Relay → Base acknowledgements
- [x] Automatic retransmission
- [x] Relay packet queue
- [x] Duplicate packet detection
- [x] FIFO telemetry forwarding
- [x] SOS priority
- [x] Emergency SOS messages
- [x] GPS validation and last-known position
- [x] PC-based base station
- [x] Custom Arduino UNO R4 WiFi shield design
- [x] KiCad electrical schematic
- [x] 5V and 3.3V UART voltage translation design
- [x] Battery power distribution design
- [x] Overcurrent protection design
- [x] Reverse-current protection design
- [x] Component selection and footprint assignment
- [x] Two-layer PCB routing
- [x] Ground copper pour
- [x] Electrical Rule Check (ERC)
- [x] Design Rule Check (DRC)
- [x] 3D PCB visualization
- [x] Gerber and drill file generation
- [x] BOM and CPL generation
- [x] Manufacturing quotation and component placement review
- [ ] Physical PCB fabrication and assembly
- [ ] Custom PCB hardware validation
- [ ] Custom STM32 field node PCB
- [ ] Battery-powered deployment
- [ ] Range and reliability testing
- [ ] Portable enclosure

## Project Goal

Build a portable emergency communication network capable of transmitting GPS coordinates and emergency SOS messages in environments without cellular or internet infrastructure.

The current prototype uses a GPS-enabled STM32 field node, an Arduino LoRa relay, and a PC-based base station.

The system implements acknowledgement-based packet delivery using retransmission, packet buffering, duplicate detection, and emergency-message prioritization.

A custom relay node PCB was subsequently designed to consolidate the relay's discrete circuitry into an integrated Arduino-compatible shield.

## Documentation

- Project Plan: `docs/project_plan.md`
- System Architecture: `docs/system_architecture.md`

## Current System

```text
STM32 FIELD UNIT
LoRa Address 1
GPS + OLED + SOS
       │
       │ GPS / STATUS / SOS
       ▼
ARDUINO RELAY
LoRa Address 0
       │
       │ Forwarded Packet
       ▼
BASE STATION
LoRa Address 2
       │
       ▼
Python PC Interface
```

## Planned Features

- [x] GPS location tracking
- [x] OLED status display
- [x] Emergency SOS message generation
- [x] LoRa wireless communication
- [x] Relay forwarding
- [x] PC-based base station
- [x] Reliable acknowledgement protocol
- [x] Duplicate protection
- [x] Custom relay node PCB design
- [x] Battery power architecture design
- [x] Circuit protection design
- [x] Manufacturing file preparation
- [ ] Custom PCB fabrication
- [ ] Battery-powered field operation
- [ ] Portable enclosure
- [ ] Extended range testing

## Hardware

### Functional Prototype

- Arduino UNO R4 WiFi
- STM32 NUCLEO-F446RE
- NEO-6M GPS Module
- SSD1306 0.96 inch I2C OLED Display
- RYLR998 LoRa Modules (3)
- CP2102 USB-to-UART Adapter
- PC / macOS Base Station

### Custom Relay PCB - Rev A Design

- Arduino UNO R4 WiFi shield
- TXU0202DCUR voltage-level translator
- SS14 Schottky diode
- 750mA resettable PTC fuse
- 100nF ceramic capacitors (3)
- 10uF ceramic capacitor
- 5-pin removable LoRa module connector
- Battery input connector
- External charging connector
- External power switch connector
- Arduino mating pin headers

The custom relay PCB components represent the selected design BOM and have not yet been physically assembled.

### Future Hardware

- Protected 7.4V lithium battery packs
- Compatible external battery chargers
- External power switches
- Custom STM32 field node PCB
- Portable enclosures

## Repository Structure

```text
/docs       — project plan, BOM, architecture, and notes
/hardware   — hardware documentation, wiring, and diagrams
/software   — embedded firmware and base station software
/images     — project photos, screenshots, and PCB renderings
```

---

# Milestone 1 - GPS Integration

## Objective

Integrate the NEO-6M GPS module with the Arduino UNO R4 WiFi and verify location tracking.

## Results

- GPS communication established using UART
- TinyGPSPlus successfully decoded NMEA messages
- GPS fix successfully acquired
- Real-time latitude and longitude displayed in Serial Monitor

## Example Output

```text
Latitude: 47.667700
Longitude: -122.313024
Satellites: 6
```

## Evidence

<img src="images/milestone1_gps_fix.png" width="550">

---

# Milestone 2 - OLED Display Integration

## Objective

Integrate the SSD1306 OLED display with the Arduino UNO R4 WiFi and verify display functionality.

## Results

- OLED display successfully initialized
- I2C communication established using SDA and SCL
- Text successfully displayed on OLED screen
- Adafruit SSD1306 and GFX libraries integrated successfully

## Example Output

```text
HELLO
```

## Evidence

<img src="images/milestone2_oled_hello.png" width="450">

---

# Milestone 3 - GPS and OLED Integration

## Objective

Integrate the NEO-6M GPS module and SSD1306 OLED display into a standalone embedded system.

## Results

- GPS data successfully displayed on OLED screen
- Real-time latitude and longitude updates verified
- Satellite count displayed on OLED
- GPS fix status displayed on OLED
- Standalone operation achieved without Serial Monitor

## Example Output

```text
GPS STATUS
SAT: 6
FIX: YES
LAT: 47.xxxxxx
LON: -122.xxxxxx
```

## Evidence

<img src="images/milestone3_gps_oled.png" width="450">

---

# Milestone 4 - LoRa Communication and STM32 Field Unit

## Objective

Develop an STM32-based field unit capable of acquiring GPS coordinates, displaying location information locally, and transmitting the coordinates wirelessly using RYLR998 LoRa transceivers.

The field unit uses the STM32 NUCLEO-F446RE as the primary microcontroller and communicates with the GPS, OLED display, and LoRa transceiver through multiple embedded communication interfaces.

## Results

- Successfully connected the RYLR998 LoRa module to the STM32 NUCLEO-F446RE
- Verified UART communication between the STM32 and RYLR998
- Configured RYLR998 modules for point-to-point LoRa communication
- Integrated the NEO-6M GPS module with the STM32
- Received NMEA GPS sentences through UART
- Parsed GPS latitude, longitude, fix status, and satellite count on the STM32
- Integrated the SSD1306 OLED display using I2C
- Displayed live GPS information on the OLED
- Formatted GPS coordinates into LoRa data packets
- Successfully transmitted live GPS coordinates from the STM32 field unit
- Successfully received LoRa GPS packets on an Arduino UNO R4 WiFi receiving node
- Verified continuous wireless GPS coordinate updates

## Field Unit Architecture

```text
NEO-6M GPS
     │
     │ UART4
     ▼
STM32 NUCLEO-F446RE
     │
     ├──── I2C1 ────► SSD1306 OLED
     │
     └──── USART1 ──► RYLR998 LoRa
                           │
                           │ Wireless LoRa
                           ▼
                      RYLR998 LoRa
                           │
                           ▼
                   Arduino UNO R4 WiFi
```

## Communication Interfaces

- **UART4** — NEO-6M GPS communication at 9600 baud
- **I2C1** — SSD1306 OLED communication at 100 kHz
- **USART1** — RYLR998 LoRa communication at 115200 baud
- **USART2** — debugging / PC serial communication at 115200 baud

## GPS Processing

The NEO-6M sends standard NMEA GPS sentences to the STM32.

The firmware identifies GGA sentences and extracts:

- Latitude
- Longitude
- GPS fix status
- Satellite count

The NMEA coordinates are converted from degrees/minutes format into decimal degrees before transmission.

Example processed coordinates:

```text
Latitude: 47.66768
Longitude: -122.31279
```

## OLED Display

After acquiring a valid GPS fix, the STM32 displays the current position and satellite information on the SSD1306 OLED.

Example:

```text
GPS FIX

LAT 47.66768
LON -122.31284
SAT 9
```

## LoRa Packet Format

During Milestone 4, the STM32 transmitted basic GPS payloads such as:

```text
GPS,47.66768,-122.31279
```

These basic packets were later replaced by the structured PECRN Protocol V1 format implemented during Milestone 5.

## Example Received Data

```text
+RCV=1,23,GPS,47.66768,-122.31279,-25,11
+RCV=1,23,GPS,47.66768,-122.31279,-23,12
+RCV=1,23,GPS,47.66768,-122.31279,-23,12
+RCV=1,23,GPS,47.66768,-122.31279,-22,11
+RCV=1,23,GPS,47.66768,-122.31279,-22,11
```

## Milestone 4 Evidence

### LoRa Module Verification

<img src="images/milestone4_lora_setup.png" width="700">

The RYLR998 LoRa module successfully responded to AT commands during initial testing.

Verified configuration included:

```text
+OK
+ADDRESS=0
+NETWORKID=18
+BAND=915000000
+IPR=115200
+PARAMETER=9,7,1,12
```

### STM32 Field Unit Prototype

<img src="images/milestone4_stm32_field_unit.png" width="600">

The STM32 NUCLEO-F446RE field unit integrates the NEO-6M GPS module, SSD1306 OLED display, and RYLR998 LoRa transceiver.

### Live GPS Display

<img src="images/milestone4_gps_oled.png" width="450">

The SSD1306 OLED displays live GPS information processed by the STM32, including GPS fix status, latitude, longitude, and satellite count.

### Wireless GPS Reception

<img src="images/milestone4_gps_lora_received.png" width="750">

Live GPS coordinates transmitted by the STM32 field unit were successfully received wirelessly by the Arduino UNO R4 WiFi receiving node through a second RYLR998 LoRa module.

## Milestone 4 Outcome

Milestone 4 established the initial embedded wireless communication path and provided the foundation for the complete three-node relay architecture implemented in Milestone 5.

---

# Milestone 5 - Three-Node Reliable Relay Network

## Objective

Extend the point-to-point LoRa system into a three-node communication network capable of reliably forwarding GPS telemetry, status information, and emergency SOS messages through an intermediate relay to a PC-based base station.

## Final Architecture

```text
FIELD NODE
STM32 NUCLEO-F446RE
LoRa Address 1
GPS + OLED + SOS
        │
        │ GPS / STATUS / SOS
        ▼
RELAY NODE
Arduino UNO R4 WiFi
LoRa Address 0
        │
        │ Forwarded Packet
        ▼
BASE STATION
RYLR998
LoRa Address 2
        │
        ▼
Python Base Station
```

## PECRN Protocol V1

Milestone 5 introduces a structured application-layer packet format:

```text
P1,<TYPE>,<NODE_ID>,<PACKET_ID>,<DATA...>
```

Supported packet types include:

```text
GPS
STATUS
SOS
RACK
BACK
```

### GPS

```text
P1,GPS,1,<packetID>,<latitude>,<longitude>,<satellites>
```

Example:

```text
P1,GPS,1,286,47.66769,-122.31281,6
```

### STATUS

```text
P1,STATUS,1,<packetID>,GPS_FIX,<satellites>
```

Example:

```text
P1,STATUS,1,285,GPS_FIX,6
```

Other status conditions include:

```text
GPS_LOST
NO_GPS
```

### SOS

The field unit can generate an emergency SOS packet containing:

- Current GPS position when a valid fix exists
- Last-known GPS position when the current fix has been lost
- `NO_GPS` when no valid position is available

---

# Reliable Packet Delivery

Milestone 5 implements acknowledgement-based delivery on both wireless stages.

## Field → Relay

```text
FIELD                               RELAY

  │                                   │
  │ GPS / STATUS / SOS                │
  ├──────────────────────────────────►│
  │                                   │
  │       P1,RACK,1,<packetID>        │
  │◄──────────────────────────────────┤
  │                                   │
```

`RACK` confirms that the Relay has accepted and stored the Field packet.

If the expected acknowledgement is not received, the Field Unit automatically retries the packet.

Current Field configuration:

```text
RACK timeout     = 2000 ms
Maximum attempts = 3
Retry delay      = 100 ms
```

USART1 reception on the STM32 uses interrupt-driven UART reception with a software ring buffer so incoming RYLR998 responses can be captured reliably.

---

## Relay → Base

```text
RELAY                                BASE

  │                                   │
  │ GPS / STATUS / SOS                │
  ├──────────────────────────────────►│
  │                                   │
  │       P1,BACK,1,<packetID>        │
  │◄──────────────────────────────────┤
  │                                   │
```

`BACK` confirms successful delivery to the Base Station.

Current Relay configuration:

```text
BACK timeout      = 2000 ms
Maximum attempts  = 3
Retry backoff     = 5000 ms
Queue size        = 10 packets
Completed history = 32 packets
```

Packets that do not receive `BACK` remain stored for later retry.

---

# Relay Queue

The Arduino Relay implements a 10-packet software queue.

Normal telemetry uses strict FIFO ordering:

```text
Oldest STATUS/GPS
        │
        ▼
      Base
```

SOS packets receive priority:

```text
Normal Packet
Normal Packet
SOS Packet       ← PRIORITY
Normal Packet
```

The Relay also implements a quiet period after Field traffic so Field ↔ Relay acknowledgement traffic is given priority before Relay → Base transmission begins.

---

# Duplicate Protection

Each application packet contains a packet ID.

The Relay checks incoming packets against:

1. Packets currently stored in the active queue
2. Recently completed packets

If a duplicate exists in the active queue, the Relay sends `RACK` again without storing another copy.

If the packet has already been delivered to the Base Station, the Relay also sends `RACK` again without forwarding the packet.

This protects the system against duplicate forwarding when a field-to-relay acknowledgement is lost.

---

# SOS Emergency Messaging

The STM32 field unit uses the NUCLEO B1 / PC13 button as the emergency input.

The button is handled using an external interrupt and software debounce.

SOS messages receive transmission priority over ordinary GPS and STATUS telemetry.

Depending on GPS state, the Field Unit transmits:

```text
CURRENT GPS POSITION
```

or:

```text
LAST KNOWN GPS POSITION
```

or:

```text
NO_GPS
```

The OLED also displays emergency transmission status locally.

---

# Base Station

The Base Station runs Python on a PC connected to an RYLR998 through a CP2102 USB-to-UART adapter.

The Base Station:

- Receives packets from the Relay
- Rejects direct Field transmissions
- Parses Protocol V1
- Displays packet IDs
- Displays STATUS information
- Displays GPS coordinates
- Displays satellite count
- Processes SOS messages
- Returns `BACK` acknowledgements

Example received STATUS packet:

```text
============================================================
Node 1 | Packet 285
TYPE       : STATUS
STATUS     : GPS_FIX
SATELLITES : 6
============================================================
```

Example received GPS packet:

```text
============================================================
Node 1 | Packet 286
TYPE       : GPS
LATITUDE   : 47.66769
LONGITUDE  : -122.31281
SATELLITES : 6
============================================================
```

After processing the packet, the Base Station responds:

```text
P1,BACK,1,286
```

---

# Milestone 5 Verification

The complete three-node communication path has been successfully demonstrated:

```text
NEO-6M GPS
     │
     ▼
STM32 FIELD NODE
     │
     │ GPS / STATUS / SOS
     ▼
RYLR998
     │
     │ LoRa
     ▼
ARDUINO RELAY
     │
     │ Queue + Duplicate Detection
     │
     │ RACK ─────────────► Field
     │
     │ Forward
     ▼
RYLR998 BASE
     │
     ▼
PYTHON BASE STATION
     │
     │ BACK
     ▼
ARDUINO RELAY
```

During testing, consecutive GPS and STATUS packets were successfully forwarded through the Relay and acknowledged by the Base Station.

Example:

```text
P1,STATUS,1,285,GPS_FIX,6
P1,GPS,1,286,47.66769,-122.31281,6
P1,GPS,1,287,47.66768,-122.31283,6
P1,STATUS,1,288,GPS_FIX,6
P1,GPS,1,289,47.66769,-122.31283,6
```

For each forwarded packet, the Base Station returned the corresponding `BACK`.

---

# Milestone 5 Evidence

The following images document the complete three-node prototype and the Protocol V1 communication observed at each stage of the network.

## Three-Node Hardware Prototype

<img src="images/milestone5_three_node_hardware.png" width="750">

The complete PECRN Milestone 5 prototype consists of the STM32 field unit, Arduino UNO R4 relay node, and PC-based base station. Three RYLR998 LoRa transceivers provide the wireless links between the nodes.

The laptop runs the Python base-station interface through a CP2102 USB-to-UART adapter connected to the base-station RYLR998.

### STM32 Field Node Protocol

<img src="images/milestone5_stm32_protocol.png" width="750">

The STM32CubeIDE debug console shows Protocol V1 operation from the field node. Packets are assigned unique packet IDs and transmitted to the relay while the field node waits for the corresponding `RACK`.

The screenshot also demonstrates emergency SOS generation. Packet 12 is generated as:

```text
P1,SOS,1,12,NO_GPS
```

The relay responds with:

```text
P1,RACK,1,12
```

confirming that the emergency packet was accepted.

### Arduino Relay Protocol

<img src="images/milestone5_relay_protocol.png" width="750">

The Arduino Serial Monitor demonstrates the intermediate relay operation. Incoming Field packets are accepted into the software queue, acknowledged with `RACK`, and forwarded toward the Base Station.

The screenshot also demonstrates:

- Relay queue operation
- Field packet acknowledgement
- Base Station forwarding
- `BACK` acknowledgement reception
- Completed-packet history
- SOS priority

For the SOS packet, the Relay identifies the emergency traffic and prioritizes it:

```text
[QUEUE] *** SOS PRIORITY ***
```

After forwarding the packet, the Base Station returns the corresponding `BACK`, confirming successful end-to-end delivery.

### PC Base Station SOS Reception

<img src="images/milestone5_base_station_sos.png" width="750">

The Python Base Station terminal demonstrates the final stage of the communication path.

The Base Station accepts packets forwarded by LoRa address `0` and rejects packets received directly from Field address `1`. This ensures that the tested application path follows the intended:

```text
Field → Relay → Base
```

topology.

The screenshot also demonstrates reception of emergency packet 12 and displays an SOS alert with:

```text
GPS : NO GPS FIX
```

The Base Station then returns:

```text
P1,BACK,1,12
```

to the Relay.

Together, these four images demonstrate the physical prototype and successful application-layer communication across all three PECRN nodes.

---

## Milestone 5 Results

- [x] Third RYLR998 configured
- [x] Unique LoRa addresses assigned
- [x] PECRN Protocol V1 defined
- [x] Field packet IDs implemented
- [x] Relay packet reception implemented
- [x] Relay packet forwarding implemented
- [x] Field → Relay RACK acknowledgement implemented
- [x] Relay → Base BACK acknowledgement implemented
- [x] Field retransmission implemented
- [x] Relay retransmission implemented
- [x] Retry backoff implemented
- [x] 10-packet Relay queue implemented
- [x] FIFO telemetry forwarding implemented
- [x] SOS priority implemented
- [x] Active duplicate detection implemented
- [x] Completed packet history implemented
- [x] Queue-full protection implemented
- [x] GPS coordinate forwarding verified
- [x] STATUS forwarding verified
- [x] PC Base Station implemented
- [x] Complete Field → Relay → Base path verified
- [x] Emergency SOS packet generation implemented

## Milestone 5 Outcome

Milestone 5 transforms PECRN from a point-to-point LoRa demonstration into a functional three-node emergency communication prototype.

The system can now acquire real-world GPS data, display it locally, generate structured telemetry and emergency messages, transfer those packets to an intermediate relay using acknowledgement-based delivery, buffer and forward them, detect duplicates, prioritize SOS traffic, and deliver the information to a PC-based Base Station.

---

# Milestone 6 - Custom Relay Node PCB Design (Rev A)

## Objective

Design a custom Arduino UNO R4 WiFi shield to replace the breadboard-based relay circuitry with a compact, integrated printed circuit board.

The custom PCB integrates LoRa communication, UART voltage translation, battery power distribution, protection circuitry, and external power connections while maintaining the intended interface compatibility with the existing PECRN relay firmware.

The PCB was designed using KiCad 10.0.6 and prepared for professional fabrication and assembly.

## Design Requirements

- Compatibility with Arduino UNO R4 WiFi
- Removable RYLR998 LoRa module
- 5V and 3.3V UART logic compatibility
- External 7.4V nominal battery input
- External 8.4V charging connection
- Overcurrent protection
- Reverse-current protection
- External power switch interface
- Compact two-layer PCB architecture
- Standard Arduino shield mounting geometry
- Preparation for professional PCB fabrication and assembly

## Electrical Schematic

<img src="images/milestone6_pcb_schematic.png" width="900">

The electrical schematic integrates the Arduino UNO R4 WiFi, RYLR998 LoRa module interface, voltage-level translator, power distribution circuitry, protection components, and power supply decoupling capacitors.

The schematic separates the design into three primary functional areas:

1. UART communication and voltage translation
2. Battery power distribution and circuit protection
3. Arduino and LoRa hardware interfaces

## Component Selection

| Reference | Component | Function |
|---|---|---|
| A1 | Arduino UNO R4 WiFi | Relay microcontroller |
| U1 | TXU0202DCUR | UART voltage-level translation |
| D1 | SS14 Schottky diode | Reverse-current protection |
| F1 | 750mA resettable PTC fuse | Overcurrent protection |
| C1 | 100nF ceramic capacitor | 5V supply decoupling |
| C2 | 100nF ceramic capacitor | 3.3V supply decoupling |
| C3 | 10uF ceramic capacitor | LoRa supply bulk decoupling |
| C4 | 100nF ceramic capacitor | LoRa supply bypass capacitor |
| J1 | 5-pin female header | Removable RYLR998 interface |
| J2 | 2-pin charging connector | External charging connection |
| J3 | 2-pin battery connector | 7.4V battery input |
| J6 | 2-pin male header | External power switch |
| H1-H4 | Male pin headers | Arduino shield connection |

## UART Voltage-Level Translation

The Arduino UNO R4 WiFi operates with 5V logic, while the RYLR998 LoRa module uses 3.3V logic.

Directly connecting incompatible logic voltage domains can expose the receiving device to voltages outside its intended operating range.

The TXU0202DCUR was selected to provide two fixed-direction voltage translation channels between the Arduino and RYLR998.

```text
Arduino UNO R4 WiFi                 RYLR998
      5V Logic                     3.3V Logic

D1 (TX) ───────► TXU0202 ───────► RXD

D0 (RX) ◄─────── TXU0202 ◄─────── TXD
```

The translator provides opposite-direction channels suitable for UART transmission and reception without requiring an external direction-control signal.

### TXU0202 Pin Mapping

| Pin | Function | PCB Connection |
|---|---|---|
| 1 | B2 | LORA_TX |
| 2 | GND | GND |
| 3 | VCCA | 5V |
| 4 | A2Y | UART_RX |
| 5 | A1 | UART_TX |
| 6 | OE | 3.3V |
| 7 | VCCB | 3.3V |
| 8 | B1Y | LORA_RX |

Dedicated 100nF decoupling capacitors are included on both supply domains.

Additional 10uF and 100nF capacitors provide local bulk and bypass decoupling near the LoRa module.

## RYLR998 Hardware Interface

The PCB uses a removable five-pin female header to connect the RYLR998 LoRa transceiver.

| Pin | RYLR998 Signal | Connection |
|---|---|---|
| 1 | VDD | 3.3V |
| 2 | NRST | Not connected |
| 3 | RXD | Level-shifted Arduino TX |
| 4 | TXD | Level-shifted Arduino RX |
| 5 | GND | Ground |

The removable module interface allows the LoRa transceiver to be installed or replaced without requiring PCB soldering or rework.

## Power Distribution and Protection

The custom PCB is designed to support an external protected two-cell lithium battery pack with a nominal voltage of 7.4V.

The power architecture incorporates a resettable PTC fuse, an external power switch, and a Schottky diode before supplying the Arduino VIN input.

```text
External 7.4V Battery
          │
          ▼
    J3 Battery Input
          │
          ▼
    750mA PTC Fuse
          │
          ├──── External 8.4V Charging Port
          │
          ▼
    External Power Switch
          │
          ▼
    SS14 Schottky Diode
          │
          ▼
      Arduino VIN
          │
          ▼
 Arduino Power Regulation
          │
          ├──── 5V Logic Supply
          │
          └──── 3.3V LoRa Supply
```

### Overcurrent Protection

A 750mA resettable PTC fuse is incorporated into the battery power path.

The fuse is intended to limit sustained overcurrent conditions by increasing its resistance when its trip conditions are reached.

Unlike a conventional single-use fuse, the PTC device can recover after the fault condition is removed and the device cools.

The actual trip behavior, temperature dependence, and suitability for the complete load require physical validation.

### Reverse-Current Protection

An SS14 Schottky diode is placed between the external power switch and Arduino VIN.

The diode is oriented to conduct from the switched battery supply toward Arduino VIN while limiting reverse current through that path.

A Schottky diode was selected to reduce forward voltage loss compared with a conventional silicon rectifier.

### External Power Switch

A two-pin connector provides an interface for an external power switch.

The switch controls the battery-to-Arduino power path while allowing the charging connector to remain connected to the battery circuit.

### Battery Charging Interface

The PCB includes a dedicated external charging connector intended for use with a compatible 8.4V two-cell lithium battery charger and protected battery pack.

The charging connector does not implement an independent charging controller, cell balancing, or battery management system.

Safe battery operation requires an appropriate protected battery pack, compatible charger, verified connector polarity, and validation of the complete charging and protection architecture.

### Power Supply Decoupling

The PCB incorporates four ceramic capacitors:

| Reference | Capacitance | Application |
|---|---|---|
| C1 | 100nF | 5V translator supply |
| C2 | 100nF | 3.3V translator supply |
| C3 | 10uF | LoRa bulk supply decoupling |
| C4 | 100nF | LoRa high-frequency bypass |

These capacitors are intended to reduce local supply fluctuations and provide transient current support.

The Arduino's onboard regulators provide the 5V and 3.3V supply rails.

Available regulator current, voltage stability during LoRa transmission, and battery runtime remain subject to experimental validation.

## PCB Layout

<img src="images/milestone6_pcb_layout.png" width="900">

The relay shield uses a two-layer PCB architecture with routed power and communication signals and a bottom-layer ground copper pour.

The layout was developed around the physical dimensions and connector geometry of the Arduino UNO R4 WiFi.

### PCB Specifications

| Parameter | Specification |
|---|---|
| Project | PECRN Relay Node |
| Revision | Rev A |
| Design software | KiCad 10.0.6 |
| PCB dimensions | 70.70 × 53.90 mm |
| Copper layers | 2 |
| PCB material | FR-4 (quoted) |
| PCB thickness | 1.6 mm (quoted) |
| Copper weight | 1 oz (quoted) |
| Surface finish | Lead-free HASL (quoted) |
| Track segments | 67 |
| Vias | 4 |
| Ground plane | Bottom copper pour |
| Assembly placements | 15 |
| Top-side placements | 11 |
| Bottom-side placements | 4 |
| Unique BOM items | 12 |
| Mounting configuration | Arduino UNO R4 WiFi shield |

### Layout Considerations

- Wider copper traces for battery power distribution
- Ground copper pour for current return paths
- Short UART signal routing
- Local power supply decoupling
- Separation of power and communication circuitry
- Arduino-compatible header positioning
- Removable LoRa transceiver connection
- Clearly labeled battery and charging polarity
- External power switch interface
- Mechanical mounting holes
- Component placement and orientation review

The layout places the battery input, charging connector, fuse, switch interface, and Schottky diode within the power distribution section.

The voltage translator, LoRa connector, and associated decoupling capacitors are grouped within the communication interface section.

## 3D PCB Visualization

### Top View

<img src="images/milestone6_pcb_3d_top.png" width="800">

The top-side PCB design contains:

- RYLR998 module interface
- TXU0202 voltage-level translation circuitry
- Power supply decoupling capacitors
- Battery input connector
- Charging connector
- External power switch connector
- Resettable PTC fuse footprint
- Schottky diode
- Component reference designators
- Connector polarity markings

### Bottom View

<img src="images/milestone6_pcb_3d_bottom.png" width="800">

The bottom-side visualization illustrates the PCB underside, through-hole connections, copper routing, mounting geometry, and Arduino header footprints.

Four male pin headers are intended to be installed on the underside, allowing the custom shield to connect directly to the Arduino UNO R4 WiFi.

| Header | Pins | Function |
|---|---|---|
| H1 | 10 | Digital and reference connections |
| H2 | 8 | Digital pins D0-D7 |
| H3 | 8 | Arduino power header |
| H4 | 6 | Analog pins A0-A5 |

The images are KiCad design renderings rather than photographs of manufactured hardware. Some selected components are not represented by 3D models.

## Engineering Verification

The Rev A design underwent schematic, PCB layout, connectivity, and manufacturing preparation checks.

The verification process included:

- Electrical Rule Check (ERC)
- Design Rule Check (DRC)
- Schematic-to-PCB connectivity review
- Component footprint and land-pattern review
- Power trace routing review
- Ground copper pour review
- Connector polarity review
- Diode orientation review
- Integrated circuit pin mapping review
- Arduino shield mechanical geometry review
- Manufacturing file generation
- BOM and component placement consistency review

### Reported Design Verification Results

| Verification | Result |
|---|---|
| ERC errors | 0 |
| ERC warnings | 0 |
| DRC errors | 0 |
| DRC warnings | 12 |
| Unconnected pads | 0 |
| Schematic-to-PCB consistency issues | 0 |
| Component placements | 15 |
| Physical hardware validation | Pending |

The remaining DRC warnings are associated with footprint courtyard geometry and a modified fuse footprint. These items require consideration during final manufacturing review.

Electrical Rule Check and Design Rule Check results do not independently establish functional performance, electrical safety, thermal suitability, or manufacturing readiness.

Physical electrical performance, current consumption, mechanical fit, and battery operation have not yet been experimentally validated.

## Manufacturing Preparation

The custom PCB was prepared for fabrication and component assembly.

The manufacturing package includes:

- Gerber files
- NC drill files
- Bill of Materials (BOM)
- Component Placement List (CPL)
- Top-side assembly drawing
- Bottom-side assembly drawing
- Electrical Rule Check report
- Design Rule Check report
- Engineering verification documentation

The PCB manufacturing package was submitted to JLCPCB's online engineering quotation and assembly configuration system.

### Manufacturing Configuration

| Parameter | Selected Configuration |
|---|---|
| Manufacturer | JLCPCB (quotation) |
| PCB layers | 2 |
| Material | FR-4 |
| Thickness | 1.6 mm |
| Copper weight | 1 oz |
| PCB color | Green |
| Silkscreen | White |
| Surface finish | Lead-free HASL |
| Assembly service | Standard PCBA |
| Assembly sides | Top and bottom |
| Component matching | 15 placements reviewed |
| Fabrication status | Not ordered |

The BOM and CPL files were uploaded and component matching was reviewed.

The assembly placement review included:

- TXU0202 pin 1 orientation
- SS14 diode cathode orientation
- Charging connector positioning
- Battery connector positioning
- LoRa module header alignment
- Power switch header alignment
- Bottom-side Arduino mating headers

The design reached the quotation and manufacturing preparation stage. Fabrication and physical assembly were deferred.

## Milestone 6 Results

- [x] Custom Arduino UNO R4 WiFi shield schematic completed
- [x] UART voltage translation circuit designed
- [x] RYLR998 removable module interface designed
- [x] Battery power distribution circuit designed
- [x] Overcurrent protection incorporated
- [x] Reverse-current protection incorporated
- [x] External power switch interface incorporated
- [x] External charging interface incorporated
- [x] Power supply decoupling incorporated
- [x] Component selection completed
- [x] Component footprints assigned
- [x] Two-layer PCB layout completed
- [x] Ground copper pour completed
- [x] 3D PCB visualization completed
- [x] Electrical Rule Check performed
- [x] Design Rule Check performed
- [x] Gerber and drill files generated
- [x] BOM and CPL generated
- [x] Assembly drawings generated
- [x] Manufacturing quotation obtained
- [x] Component matching reviewed
- [x] Assembly placement reviewed
- [ ] PCB fabrication and assembly
- [ ] Physical electrical validation
- [ ] Mechanical fit validation
- [ ] Battery-powered deployment
- [ ] Environmental and reliability testing

## Milestone 6 Outcome

Milestone 6 extends the functional PECRN development-board prototype into a custom PCB design.

The Rev A relay shield demonstrates electrical schematic capture, component selection, UART voltage translation, power distribution, circuit protection, PCB routing, design verification, and preparation for professional manufacturing.

The design consolidates the relay circuitry into an integrated Arduino-compatible shield while retaining a removable LoRa module interface.

The development-board-based three-node communication system remains the experimentally demonstrated prototype. The Rev A custom PCB represents the completed hardware design for a subsequent fabrication and validation stage.

---

# Current System Architecture

```text
                     PECRN

              ┌────────────────┐
              │   NEO-6M GPS   │
              └───────┬────────┘
                      │
                      ▼
              ┌────────────────┐
              │  STM32 FIELD   │
              │   Address 1    │
              │                │
              │ GPS Processing │
              │ OLED           │
              │ SOS            │
              └───────┬────────┘
                      │
                      │ LoRa
                      ▼
              ┌────────────────┐
              │ ARDUINO RELAY  │
              │   Address 0    │
              │                │
              │ Queue          │
              │ Retry          │
              │ Duplicates     │
              │ SOS Priority   │
              └───────┬────────┘
                      │
                      │ LoRa
                      ▼
              ┌────────────────┐
              │  BASE STATION  │
              │   Address 2    │
              │                │
              │ Python Parser  │
              │ Terminal UI    │
              └────────────────┘
```

The custom Rev A shield is designed to replace the discrete relay node circuitry shown in the middle stage of the system architecture.

The STM32 field node and PC-based base station retain their existing development-board configurations.

---

# Engineering Skills and Technologies

## Electrical Engineering

- Electrical schematic design
- Circuit analysis
- DC power distribution
- Overcurrent protection
- Diode-based reverse-current protection
- Logic voltage compatibility
- Voltage-level translation
- Power supply decoupling
- Component selection
- Datasheet interpretation
- Connector and pin mapping
- Hardware interface design

## PCB Engineering

- KiCad schematic capture
- Footprint selection and assignment
- Two-layer PCB design
- Copper trace routing
- Ground plane implementation
- Component placement
- Mechanical interface design
- Electrical Rule Check
- Design Rule Check
- Gerber and drill file generation
- Bill of Materials preparation
- Component Placement List preparation
- Manufacturing quotation
- Assembly orientation review

## Embedded Systems

- STM32 microcontroller integration
- Arduino UNO R4 WiFi integration
- UART communication
- I2C communication
- GPIO interfaces
- Interrupt-driven UART reception
- Software ring buffers
- External interrupts
- GPS data processing
- OLED display integration

## Communication Systems

- LoRa wireless communication
- Application-layer communication protocols
- Packet identification
- Acknowledgement-based communication
- Automatic retransmission
- Packet buffering
- FIFO queue management
- Duplicate packet detection
- Emergency message prioritization
- Three-node network architecture

## Software and Tools

- C
- Arduino C/C++
- Python
- STM32CubeIDE
- Arduino IDE
- KiCad
- Git
- GitHub

---

# Future Development

The current PECRN development stage concludes with a functionally demonstrated three-node emergency communication prototype and a completed Rev A custom relay node PCB design.

Potential future development includes the following areas.

## Custom Hardware

- Rev A relay PCB fabrication and assembly
- Electrical continuity and short-circuit testing
- Power rail validation
- Current consumption measurements
- UART signal verification
- LoRa communication testing on the custom PCB
- Mechanical fit and connector validation
- Custom STM32 field node PCB design
- PCB revisions based on physical test results

## Portable Deployment

- Protected battery pack integration
- Battery charging system validation
- Battery runtime measurements
- Portable enclosure development
- Internal component mounting
- Environmental protection

## Communication Performance

- Extended range testing
- Packet delivery ratio measurements
- Communication latency measurements
- RSSI/SNR characterization
- Communication reliability testing
- Failure and recovery testing
- Extended outdoor testing

## Network Expansion

- Multiple relay nodes
- Dynamic routing
- Automatic route discovery
- Larger emergency communication networks

The current implementation intentionally uses a fixed network topology:

```text
Field → Relay → Base
```

Dynamic multi-relay routing is not yet implemented.

The current system is an engineering prototype and is not a certified or deployment-qualified emergency communication device.

---

# Project Summary

The Portable Emergency Communication Relay Network demonstrates the development of an embedded wireless communication system from initial peripheral integration through system-level communication and custom PCB engineering.

The project progressed through six major milestones:

1. GPS integration and location tracking
2. OLED display integration
3. Combined GPS and OLED operation
4. STM32 field unit and LoRa wireless communication
5. Three-node acknowledgement-based relay network
6. Custom Arduino relay node PCB design and engineering verification

The functional prototype successfully demonstrates GPS telemetry, emergency SOS messaging, packet acknowledgements, retransmission, duplicate detection, relay buffering, and PC-based data reception.

The custom Rev A relay PCB extends this work into electrical hardware design, integrating voltage translation, battery power distribution, circuit protection, component interfaces, and a two-layer PCB layout.

The project establishes a foundation for future portable emergency communication hardware while demonstrating practical embedded systems integration, electrical engineering design, PCB development, system-level troubleshooting, and technical documentation.

---

# Author

Andrew Lee

Independent Electrical and Computer Engineering Project


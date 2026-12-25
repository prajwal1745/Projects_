# ST-01 · MQTT-Based Control & Monitoring of a Smart Assembly Line

| Field | Details |
| --- | --- |
| **Status** | `BUILT` |
| **My Role** | Team Lead (Academic Team Project) |
| **Scope** | Six-station, three-robot smart assembly cell (Local LAN Demo) |

## Problem Statement
Multi-station industrial assembly cells often expose status only on local panels, making centralized monitoring and coordinated remote control across different PLCs difficult during lab operation and testing.

## System Architecture

```text
Inputs:
  • Omron NX102, NJ501 & NX1P2 PLCs
  • SCARA i4, TM5-700, Viper 650, ASRS & Vision Stations
  • Operator Web Commands
          │
          ▼
Controller / Middleware:
  • EtherCAT + OPC UA → Mosquitto MQTT → Node.js + MySQL
          │
          ▼
Outputs:
  • Live Web Dashboard (Local LAN)
  • Station & Conveyor Monitoring
  • Fault Traceability & Event Logs
```

## Hardware & Software
- **Hardware**: Omron NX102 Master PLC, Omron NJ501 PLC, Omron NX1P2 PLC, SCARA i4, TM5-700 & Viper 650 Robot Stations, ASRS & Vision System.
- **Software**: Sysmac Studio, EtherCAT, OPC UA, MQTT (Mosquitto), Node.js, MySQL, Web Dashboard (Local LAN Demo).

## Challenge & Engineering Decision
- **Challenge**: Coordinating state updates across three separate Omron PLC controllers (`NX102`, `NJ501`, `NX1P2`) while keeping dashboard controls aligned with physical machine states.
- **How It Was Handled**: Used EtherCAT and OPC UA at the controller layer bridged through MQTT topics and a Node.js backend so the web dashboard reflects live PLC states on the local LAN.

## Observed Result
Demonstrated live monitoring and control of the six-station assembly line through a single web dashboard over a local LAN demo, with MySQL event logging to support review and fault tracing.

## Next Improvements
- Add automated fault logging metrics, TLS authentication on the MQTT broker, and a recorded video walkthrough of the local LAN demo.

---
← [Back to Showcase](../README.md) · Next: [ST-02 Autonomous AGV →](ST-02-autonomous-agv.md)

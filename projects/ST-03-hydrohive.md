# ST-03 · HydroHive Terrace Watering System

| Field | Details |
| --- | --- |
| **Status** | `BUILT` |
| **My Role** | Embedded (Electronics & Circuit Designing) |
| **Team Size** | Team of 5 (Mini Project) |
| **Duration** | Sept 2025 – Jan 2026 |

## Problem Statement
Terrace garden plants dry out unevenly across zones, and manual watering wastes water or gets missed—especially for users who prefer interacting in regional languages.

## System Architecture

```text
Inputs:
  • Two Capacitive Soil Sensors → ADC
  • Web Dashboard & Multilingual Voice Commands
          │
          ▼
Controller:
  • Raspberry Pi 5 + Database + Relay Driver
          │
          ▼
Outputs:
  • Water Pump & Solenoid Valves
  • Live Dashboard Telemetry
```

## Hardware & Software
- **Hardware**: Raspberry Pi 5, Two Capacitive Soil Moisture Sensors (v2.0.0), ADC, Relays, Water Pump, Solenoid Valves, Custom Acrylic Enclosure.
- **Software**: Web Dashboard with Database, Multilingual Voice Assistant (*Kannada, Hindi, Marathi, English*), SolidWorks CAD & Analysis.

## Design & Build Gallery

| SolidWorks Main Cabinet CAD | Final Acrylic Enclosure Prototype |
| :---: | :---: |
| ![HydroHive CAD](../assets/images/st-03/cad-model.jpg) | ![HydroHive Prototype](../assets/images/st-03/prototype.jpg) |

## Challenge & Engineering Decision
- **Challenge**: Reading analog capacitive soil moisture sensors directly on a Raspberry Pi 5 (which lacks onboard analog inputs) and isolating inductive pump/solenoid loads.
- **How It Was Handled**: Interfaced the two capacitive sensors through an external ADC module and isolated the pump and solenoid valves using relays inside the acrylic enclosure.

## Observed Result
Built working mini-project prototype with two-zone soil-moisture sensing, relay-controlled pump and solenoid valves, database-backed web dashboard, and voice assistant supporting Kannada, Hindi, Marathi, and English.

---
← [ST-02 Autonomous AGV](ST-02-autonomous-agv.md) · [Back to Showcase](../README.md) · Next: [ST-04 EV Charging →](ST-04-ev-charging-station.md)

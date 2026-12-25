# ST-04 · Wind-Powered EV Charging Station

| Field | Details |
| --- | --- |
| **Status** | `BUILT` |
| **My Role** | Team Lead & Electronics |
| **Team Size** | Team 02 (Design Thinking for Social Innovation) |
| **Duration** | March – June 2024 |

## Problem Statement
There is a lack of accessible EV charging units for both EV owners and EV dealers in Hubballi-Dharwad—leading to charging time inefficiency, high per-unit electricity costs, and continued dependence on petrol vehicles.

## System Architecture

```text
Inputs:
  • Wind Energy (Helical Archimedes Spiral Impeller)
  • User Need: Hubballi-Dharwad EV Owners & Dealers
          │
          ▼
Controller / Power Stage:
  • Generator + Electrical/Mechanical Safety + 3.7 V Li-ion Storage
          │
          ▼
Outputs:
  • 3.7 V Prototype Output (53% Generator / 70% Overall Efficiency)
  • Clean Local EV Charging Concept
```

## Prototype Specifications
| Parameter | Value |
| --- | --- |
| Turbine Type | Horizontal wind turbine — Helical (Archimedes' spiral) |
| Dimensions | 50 cm × 40 cm × 40 cm |
| Weight | ~200 grams |
| Body / Blade Material | Foam board body · 3 Polythene blades (20 cm diameter) |
| Starting & Safety | Self-starting · Electrical & Mechanical safety |
| Output Voltage & Battery | **3.7 V** · Lithium-ion battery (3.7 V) |
| Efficiency | Generator: **53%** · Overall: **70%** |

## Design Thinking Process & Gallery

### 1. Field Empathy Interview (Hubballi EV Dealer, 27/03/2024)
![Empathy Interview](../assets/images/st-04/empathy-interview.jpg)

### 2. Weighted Idea Evaluation Matrix *(Wind Turbine Selected: 80/100)*
![Idea Evaluation](../assets/images/st-04/idea-evaluation.jpg)

### 3. 3D CAD Model & Final Prototype
| 3D CAD Model | Final Prototype & Specifications |
| :---: | :---: |
| ![CAD Model](../assets/images/st-04/cad-model.jpg) | ![Prototype Specs](../assets/images/st-04/prototype-specs.jpg) |

### 4. Business Model Canvas (Team 02, 02/06/2024)
![Business Model Canvas](../assets/images/st-04/bmc.png)

## Challenge & Engineering Decision
- **Challenge**: Selecting a compact turbine geometry capable of self-starting reliably at low wind speeds while keeping weight low (~200 g) and regulating output into a 3.7 V Li-ion battery.
- **How It Was Handled**: Evaluated five concepts with a weighted suitability matrix (wind turbines scored highest at **80** vs Battery Swapping **74**, Street Lamp **69**, Increase of Sockets **66**, Charging Bots **61**), modeled a 3-blade helical Archimedes' spiral impeller in CAD, and integrated electrical/mechanical safety with 3.7 V Li-ion storage.

## Observed Result
Successfully built the helical wind-turbine EV charging prototype delivering **3.7 V** output at **53% generator efficiency** and **70% overall efficiency** into a 3.7 V Lithium-ion battery, alongside a complete Business Model Canvas.

## Next Improvements
Scale the generator and power electronics from the 3.7 V bench prototype to higher-wattage Level 2 / DC EV charging output with hybrid wind-grid regulation.

---
← [ST-03 HydroHive](ST-03-hydrohive.md) · [Back to Showcase](../README.md)

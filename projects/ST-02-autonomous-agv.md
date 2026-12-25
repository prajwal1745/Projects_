# ST-02 · Marker-Based Autonomous Navigation for AGVs

| Field | Details |
| --- | --- |
| **Status** | `SIMULATED` |
| **My Role** | Individual · Final-Year Research Project |
| **Duration** | In progress |

## Problem Statement
AGVs in structured factory environments require reliable visual marker localization, odometry-drift characterization, and safe deterministic navigation—plus validated simulation before deploying onto a ~600 × 400 mm (15 kg payload) physical chassis.

## System Architecture

```text
Inputs:
  • Camera (ArUco Markers) + LiDAR + IMU
  • Ollama / Qwen Mission Goal (Validated)
          │
          ▼
Controller / Logic:
  • Python + ZeroMQ Remote API → Deterministic Control Layer
          │
          ▼
Outputs:
  • CoppeliaSim 4.10 AGV Navigation
  • Pose Estimation & Station Localization
```

## Hardware & Software
- **Planned Physical Platform (In Progress)**: ~600 × 400 mm chassis (15 kg target payload), Raspberry Pi 5, LiDAR, camera, IMU.
- **Software**: CoppeliaSim 4.10, Python, ZeroMQ Remote API, ArUco Marker Detection, Ollama / Qwen.

## Demo Video
- **1080p CoppeliaSim AGV Simulation**: [assets/videos/agv-demo.mp4](../assets/videos/agv-demo.mp4) *(download or play directly from GitHub)*

## Safety & Design Approach
Enforced structured mission validation so local AI (`Ollama / Qwen`) output is limited to approved goals and cannot issue unrestricted low-level motor commands; navigation and safety decisions stay in a deterministic control layer.

## Observed Result
Marker-based navigation and LiDAR-assisted movement tested inside the CoppeliaSim 4.10 factory simulation.

## Next Improvements
Transfer the validated Python navigation and marker-localization pipeline from CoppeliaSim onto the physical AGV hardware platform.

---
← [ST-01 Smart Assembly Line](ST-01-smart-assembly-line.md) · [Back to Showcase](../README.md) · Next: [ST-03 HydroHive →](ST-03-hydrohive.md)

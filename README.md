<div align="center">

<img src="assets/header_latest.jpeg" alt="KKMM4833: Manufacturing Automation - Group 6 Project" width=100%>

</div>


<div align="center">
    
![Platform](https://img.shields.io/badge/CoppeliaSim-v4.10.0-0D9488?style=for-the-badge)
![Robot](https://img.shields.io/badge/Robot-UR5_(6--DOF)-2563EB?style=for-the-badge)
![Gripper](https://img.shields.io/badge/Gripper-OnRobot_RG2-4F46E5?style=for-the-badge)
![Physics](https://img.shields.io/badge/Bullet_2.78-20_Hz_(dt%3D0.05s)-334155?style=for-the-badge)
![Result](https://img.shields.io/badge/Transfers-3%2F3_Boxes-10B981?style=for-the-badge)
![Collisions](https://img.shields.io/badge/Collisions-0-16A34A?style=for-the-badge)

</div>

<div align="center">

### Prepared by

| Name | Matric No. |
| :--- | :---: |
| **AHMAD RAZIQ IMRAN BIN KAMARUL AZMAN** | `A203514` |
| **TEO CHII HERNG** | `A201447` |
| **FARAH SYAMIMI BINTI ZULKEFLEE** | `A202870` |

</div>

---

## Table of Contents

- [Declaration of AI](#declaration-of-ai)
- [Introduction](#introduction)
- [Problem Statement & Case Study](#problem-statement--case-study)
- [Calculations](#calculations)
- [Full Simulation Video](#full-simulation-video)
- [Results](#results)
- [Discussion](#discussion)
- [Advantages, Disadvantages & Key Issues](#advantages-disadvantages--key-issues)
- [Conclusion](#conclusion)
- [References](#references)

---

## Declaration of AI

> **This project utilized Gemini AI and Google Antigravity to assist with the creation and structuring of the GitHub repository, Markdown formatting, visual chart styling, and refining writing clarity. All CoppeliaSim v4.10.0 simulation modeling, scene configuration, parameter selection, Denavit-Hartenberg (DH) and kinematic calculations, and final verification were independently completed and reviewed by Group 6.

---

## Introduction

In the semiconductor manufacturing industry, the environment is ultra-clean room, meaning that even the smallest vibrations, tilted grips and the smallest particles in the air can affect wafer yield. To move sensitive silicon substrates from one process station to another, and from one assembly bay to another, semiconductor wafer transport boxes (e.g., carrier pods and wafer boxes) are used. The manual handling of these boxes caused human operators to suffer from repetitive-motion fatigue, and also provided inconsistent transfer speed, misalignment, and impact shock which could harm fragile wafer batches and lead to box fractures.

Modern automatic assembly lines use 6-axis articulated collaborative robotic arms, like the Universal Robots UR5 with OnRobot RG2 gripper, to counterbalance these drawbacks. With 6 Degrees of Freedom, the robot can perform smooth and exact pick and place trajectories with a complete perpendicular movement. This removes human interaction in the critical clean area, ensures horizontal stability with minimal box tilt and allows for highly repeatable cycle times and throughputs to be maintained.

The implementation and evaluation of an automatic pick-and-place simulation with the physics engine Bullet 2.78 in `CoppeliaSim v4.10.0`. The workcell combines a 6-axis UR5 arm with an input conveyor belt, an optical presence sensor and an output sorting station. The simulation highlights the system's precision, the compliance of the joint speeds, and the structural efficiency of the system for semiconductor logistics through rigorous modeling using Denavit-Hartenberg (DH) parameters, forward/inverse kinematic analysis, and trajectory optimization.


| Component | Specification | Key Simulation Settings |
| :--- | :--- | :--- |
| **Robotic Arm** | **Universal Robots UR5** (6-DOF articulated cobot) | Base `[0, 0, 0.8200] m`, `±360°` joint limits, `60°/s` max speed |
| **End-Effector** | **OnRobot RG2** electric parallel-jaw gripper | `20 N` force, `~90 mm` open / `40.7 mm` closed, `0.08 m/s` jaw speed |
| **Simulator** | **CoppeliaSim v4.10.0** (`UR5_wafer_box_gripper.ttt`) | **Bullet 2.78**, fixed `dt = 0.05 s` (`20 Hz`), quintic S-curve trajectory |

<div align="center">

![Universal Robots UR5 with OnRobot RG2 Gripper (Annotated Close-Up)](assets/ur5_rg2_closeup.png)

<sub>Close-up of the simulated <strong>Universal Robots UR5 (6-DOF)</strong> arm and <strong>OnRobot RG2</strong> parallel-jaw gripper handling a wafer box above the conveyor and output bays.</sub>

</div>

```mermaid
flowchart LR
    A["Input Conveyor<br/>(0.16 m/s, +X)"] --> B{"Optical Sensor<br/>X ≥ 0.044 m"}
    B -->|Belt Halts| C["Approach<br/>(0.90 s)"]
    C --> D["Descend & Grip<br/>(1.00 + 0.85 s)"]
    D --> E["Lift & Transfer<br/>(1.10 + 2.00 s)"]
    E --> F["Place & Release<br/>(1.30 + 0.85 s)"]
    F --> G["Output Bays 1–3<br/>X = 0.540 m"]
    G -.->|Next Box| A

    style A fill:#E0F2FE,stroke:#0284C7,color:#0F172A
    style B fill:#FEF3C7,stroke:#D97706,color:#0F172A
    style D fill:#D1FAE5,stroke:#059669,color:#0F172A
    style E fill:#E0E7FF,stroke:#4F46E5,color:#0F172A
    style G fill:#CCFBF1,stroke:#0D9488,color:#0F172A
```

---

## Problem Statement & Case Study

**Problem Statement**  
Manually transferring 0.45 kg semiconductor wafer boxes exposes delicate silicon substrates to micro-vibrations, excessive tilt, and particle contamination, while human fatigue creates inconsistent cycle times. Because even minor shocks or misalignments can reduce wafer yield, the line requires a smooth, repeatable handling method that maintains a strictly level grip and predictable throughput.

**Case Study**  
This project models an automated workcell in `CoppeliaSim v4.10.0` to sequentially transfer **three wafer boxes** (`0.140 × 0.140 × 0.100 m`, with a `0.040 m`-wide top handle) from a motorized input conveyor (`0.16 m/s` in `+X`, halted by an optical sensor at `X ≥ 0.044 m`) to **three dedicated output bays** (`0.160 × 0.160 m` each, located at `X = 0.540 m`, `Y = +0.2, 0, −0.2 m`)[cite: 2, 3]. Using a **6-axis Universal Robots UR5** fitted with an **OnRobot RG2 gripper**, the system executes top-down pick-and-place transfers while keeping box tilt under `0.50°` and avoiding collisions[cite: 2, 3].

| Workcell Object | Dimensions (m) | Position `(X, Y, Z)` m | Operational Note |
| :--- | :--- | :--- | :--- |
| **Input Conveyor** | `L 2.000 × W 0.200` | `(−0.250, 0.550, 0.825)` | `0.16 m/s` in `+X` |
| **Conveyor Sensor** | Range `0.220` | `(0.050, 0.698, 0.875)` | Stops belt at `X ≥ 0.044 m` |
| **Wafer Boxes (×3)** | `0.140 × 0.140 × 0.100` | `X = −0.15, −0.45, −0.75` | `0.45 kg`, `Y = 0.550`, `Z = 0.876 m` |
| **Output Bays 1–3** | `0.160 × 0.160 × 0.002` | `X = 0.540; Y = +0.2, 0, −0.2` | Placed box center `Z = 0.8505 m` |

### Workcell Views & Short Clips

| Top View | Front View | Isometric View |
| :---: | :---: | :---: |
| ![Top View](assets/cell_top_view.png) | ![Front View](assets/cell_front_view.png) | ![Isometric View](assets/cell_iso_view.png) |
| **`assets/cell_top_view.png`** | **`assets/cell_front_view.png`** | **`assets/cell_iso_view.png`** |

| Top View Simulation  | Front View Simulation  |
| :---: | :---: |
| [![Top View Simulation](assets/top_view_clip.gif)](assets/top_view_clip.mp4) | [![Front View Simulation](assets/front_view_clip.gif)](assets/front_view_clip.mp4) |
| [Open 1080p MP4 (`assets/top_view_clip.mp4`)](assets/top_view_clip.mp4) | [Open 1080p MP4 (`assets/front_view_clip.mp4`)](assets/front_view_clip.mp4) |

<details>
<summary><strong>View All 6 Camera Angles Combined</strong></summary>

<br>

![All 6 Camera Angles Overview](assets/all_6_angles_overview.png)

</details>

---

## Calculations

Click any section below to expand the kinematic parameters, waypoint solutions, and quick engineering checks.

<details>
<summary><strong>1. Standard DH Parameters Table (UR5)</strong></summary>

<br>

- **UR5 Base Position:** `[0, 0, 0.8200] m` (rotation `[0, 0, 0] rad`)
- **Flange-to-TCP Offset:** `[0, 0, +0.1916] m` (zero relative rotation)
- **Joint Limits & Rating:** `±360°`, max torque rating `300 N·m`, configured max speed `60°/s`

| Joint | Link Offset $d_i$ (m) | Link Length $a_i$ (m) | Link Twist $\alpha_i$ | Joint Offset |
| :---: | :---: | :---: | :---: | :---: |
| **J1** | `0.074550` | `0` | `+90°` | `−90°` |
| **J2** | `0` | `0.425100` | `0°` | `+90°` |
| **J3** | `0` | `0.392150` | `0°` | `0°` |
| **J4** | `0.110000` | `0` | `−90°` | `−90°` |
| **J5** | `0.094750` | `0` | `+90°` | `0°` |
| **J6** | `0.074950` | `0` | `0°` | `+90°` |

> *Note:* Apply the joint offsets strictly under the **Standard DH** convention; do not mix Standard and Modified DH formulas.

</details>

<details>
<summary><strong>2. Forward Kinematics (FK)</strong></summary>

<br>

Each standard DH link transform $T_{i-1,i}$ maps frame $i-1$ to frame $i$, where $\theta_i$ includes the constant joint offset. The full world-to-TCP pose chains the base mounting offset and gripper TCP offset:

$$T_{\text{world,TCP}} = T_{\text{world,base}} \times T_{\text{base,flange}} \times T_{\text{flange,TCP}}$$

where $T_{\text{base,flange}} = T_{0,1} T_{1,2} T_{2,3} T_{3,4} T_{4,5} T_{5,6}$, $T_{\text{world,base}}$ translates `+0.8200 m` in world $Z$, and $T_{\text{flange,TCP}}$ translates `+0.1916 m` along flange $Z$.

| Waypoint | Target TCP Position `(X, Y, Z)` m |
| :--- | :---: |
| **Standby** | `[0.050, 0.550, 1.1500]` |
| **Pickup** | `[0.050, 0.550, 0.9390]` |
| **Bay 1 Place** | `[0.540, 0.200, 0.9160]` |
| **Bay 2 Place** | `[0.540, 0.000, 0.9160]` |
| **Bay 3 Place** | `[0.540, −0.200, 0.9160]` |

</details>

<details>
<summary><strong>3. Inverse Kinematics (IK) & 7 Waypoint Joint Angles</strong></summary>

<br>

- **Solver:** Damped Least-Squares (DLS), damping factor `λ = 0.02`, max `40` iterations per 6-DOF pose query.
- **Top-Down Grip Constraint:** Quaternion `[1, 0, 0, 0]` keeps wrist joint **`J5 = −90.00°`** constant across all waypoints.
- **Reported IK Error:** `< 0.00041 mm`.
- **Key Vertical Travel:** Approach → Pickup `Δz = 0.1400 m` downward; Bay 1 Transit → Place `Δz = 0.2340 m` downward.

| # | Waypoint | TCP `(X, Y, Z)` m | J1 | J2 | J3 | J4 | J5 | J6 |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | **Standby** | `(0.050, 0.550, 1.1500)` | `−16.68°` | `+9.19°` | `+65.68°` | `+15.13°` | `−90.00°` | `+73.32°` |
| 2 | **Approach** | `(0.050, 0.550, 1.0790)` | `−16.68°` | `+7.48°` | `+78.21°` | `+4.31°` | `−90.00°` | `+73.32°` |
| 3 | **Pickup** | `(0.050, 0.550, 0.9390)` | `−16.68°` | `+9.42°` | `+96.62°` | `−16.04°` | `−90.00°` | `+73.32°` |
| 4 | **Bay 1 Transit** | `(0.540, 0.200, 1.1500)` | `−80.69°` | `+12.67°` | `+61.46°` | `+15.87°` | `−90.00°` | `+9.31°` |
| 5 | **Bay 1 Place** | `(0.540, 0.200, 0.9160)` | `−80.69°` | `+13.45°` | `+95.21°` | `−18.66°` | `−90.00°` | `+9.31°` |
| 6 | **Bay 2 Place** | `(0.540, 0.000, 0.9160)` | `−101.75°` | `+8.75°` | `+100.94°` | `−19.69°` | `−90.00°` | `−11.75°` |
| 7 | **Bay 3 Place** | `(0.540, −0.200, 0.9160)` | `−121.34°` | `+13.46°` | `+95.20°` | `−18.65°` | `−90.00°` | `−31.34°` |

</details>

<details>
<summary><strong>4. Quick Engineering Checks (Payload, Conveyor & Joint Speed)</strong></summary>

<br>

- **Box Weight & Grip Ratio**
  - Weight: $0.45\ \text{kg} \times 9.81\ \text{m/s}^2 = 4.4145\ \text{N} \approx \mathbf{4.41\ \text{N}}$
  - Nominal gripper-force-to-weight ratio: $20\ \text{N} / 4.4145\ \text{N} \approx \mathbf{4.53}$ *(initial static comparison, not a verified safety factor)*
- **Ideal Conveyor Travel Times** (`v = 0.16 m/s`, stop at `X ≥ 0.044 m`)
  - **Box 1** (`X₀ = −0.150 m`, `d = 0.194 m`): **`1.21 s`**
  - **Box 2** (`X₀ = −0.450 m`, `d = 0.494 m`): **`3.09 s`**
  - **Box 3** (`X₀ = −0.750 m`, `d = 0.794 m`): **`4.96 s`**
  - *Excludes belt acceleration, sensor polling latency, and indexing pauses.*
- **Fastest Joint — Standby → Approach (`Δt = 0.90 s`)**

| Joint | Initial | Final | Displacement `Δθ` | Avg Speed `ω_avg` |
| :---: | :---: | :---: | :---: | :---: |
| **J1** | `−16.68°` | `−16.68°` | `0.00°` | `0.00 °/s` |
| **J2** | `+9.19°` | `+7.48°` | `−1.71°` | `−1.90 °/s` |
| **J3** *(fastest)* | `+65.68°` | `+78.21°` | **`+12.53°`** | **`+13.92 °/s`** |
| **J4** | `+15.13°` | `+4.31°` | `−10.82°` | `−12.02 °/s` |
| **J5** | `−90.00°` | `−90.00°` | `0.00°` | `0.00 °/s` |
| **J6** | `+73.32°` | `+73.32°` | `0.00°` | `0.00 °/s` |

</details>

---

## Full Simulation Video

<div align="center">

[![Full Synchronized Simulation (Auto-Playing)](assets/full_simulation.gif)](assets/full_simulation.mp4)

**1080p MP4:** [`assets/full_simulation.mp4`](assets/full_simulation.mp4) &nbsp;|&nbsp; **Fallback Mirror:** [Google Drive *(add link)*](#) &nbsp;·&nbsp; [YouTube *(add link)*](#)

<sub>Auto-plays and loops inline on GitHub with no start button (optimized 960×540 GIF, 10 fps, 49.3 s). Click the animation anytime to open or download the full 1080p MP4.</sub>

</div>

---

## Results

### Efficiency & Speed

![Efficiency and Speed Summary](assets/chart_efficiency.png)

### Kinematic & Dynamic Precision (mm)

![Kinematic and Dynamic Precision Comparison](assets/chart_precision.png)

### Safety & Operating Limit Utilization (%)

![Safety and Operating Limit Utilization](assets/chart_limits.png)

### Verified Metrics Summary

| Category | Metric | Reported Result | Limit / Evaluation |
| :--- | :--- | :---: | :--- |
| **Efficiency** | Boxes Transferred | **`3 / 3`** | 100% completion |
| **Efficiency** | Total Simulation Time | **`48.25 s`** | Full 3-box cycle |
| **Efficiency** | Average Cycle Time | **`16.08 s/box`** | `48.25 s ÷ 3` |
| **Efficiency** | Theoretical Throughput | **`223.83 boxes/hr`** | `3600 ÷ 16.0833` *(ideal continuous)* |
| **Safety** | Collisions Detected | **`0`** | Clean clearance throughout |
| **Precision** | Static FK Error | **`0.0005 mm`** | Sub-micron DH model agreement |
| **Precision** | Dynamic FK Mean Error | **`0.430 mm`** | Expected under 20 Hz physics stepping |
| **Precision** | IK Solver Error | **`< 0.00041 mm`** | DLS solver converged cleanly |
| **Utilization** | Max Box Tilt | **`0.235°`** | `47.0%` of `0.50°` limit (safe margin) |
| **Utilization** | Peak Joint Speed | **`59.7 °/s`** | `99.5%` of `60.0 °/s` limit (near ceiling) |
| **Kinematics** | Min. Manipulability `w(q)` | **`0.0816`** | Clear of singularities |

<details>
<summary><strong>Interactive Mermaid Charts (Motion Segments & Ideal Conveyor Times)</strong></summary>

<br>

```mermaid
xychart-beta
    title "Active Motion Segment Durations (s) — 8.00 s per Transfer"
    x-axis ["Approach", "Descend", "Grip", "Lift", "Transfer", "Place", "Release"]
    y-axis "Duration (s)" 0 --> 2.4
    bar [0.90, 1.00, 0.85, 1.10, 2.00, 1.30, 0.85]
```

```mermaid
xychart-beta
    title "Ideal Conveyor Travel Time to Optical Sensor (s)"
    x-axis ["Box 1 (-0.15 m)", "Box 2 (-0.45 m)", "Box 3 (-0.75 m)"]
    y-axis "Travel Time (s)" 0 --> 5.5
    bar [1.21, 3.09, 4.96]
```

</details>

---

## Discussion

- **Sub-Millimeter Static Accuracy:** Static FK error (`0.0005 mm`) and IK solver error (`< 0.00041 mm`) confirm close agreement between the Standard DH kinematic model and CoppeliaSim's internal joint frames across all waypoints.
- **Why Dynamic FK Mean Error Is `0.430 mm`:** The gap between static (`0.0005 mm`) and dynamic (`0.430 mm`) error stems from discrete physics stepping in Bullet 2.78 at **`dt = 0.05 s` (`20 Hz`)**, where joint positions and dynamic contact forces update in finite steps rather than continuously.
- **Operating Near the Speed Ceiling (`99.5%`):** Reaching `59.7 °/s` against a `60.0 °/s` cap leaves almost no actuator headroom (`0.3 °/s` margin). On real hardware, a small safety buffer (e.g., capping trajectories at `80–90%` speed or lengthening the transfer segment) prevents saturation and overshoot.
- **Payload Stability:** Quintic S-curve trajectories kept maximum box tilt at `0.235°` (`47%` of the `0.50°` limit), demonstrating smooth acceleration transitions during pickup, transit, and placement.

---

## Advantages, Disadvantages & Key Issues

| Advantages | Disadvantages | Issues to Watch |
| :--- | :--- | :--- |
| **High Repeatability:** Sub-millimeter placement into tight `0.160 × 0.160 m` output bays. | **High Upfront Cost:** Significant investment for the UR5 arm, RG2 gripper, sensors, and PLC integration. | **Singularity Margin:** Monitor trajectories around `Min w(q) = 0.0816` when adding new waypoints. |
| **Zero Collisions:** Controlled top-down paths kept all 3 transfers collision-free. | **Lower Payload / Speed:** Cobot ratings are lower than large fenced industrial arms. | **Joint Speed Saturation:** Peak speed hits `99.5%` (`59.7 / 60 °/s`), risking saturation if sped up. |
| **Compact Collaborative Footprint:** Safe pedestal layout beside conveyors with minimal floor space. | **Skill & Maintenance Demands:** Requires engineers trained in IK, safety interlocks, and calibration. | **Real-World Grip Friction & Slip:** The `4.53×` nominal ratio ignores jaw friction, acceleration, and handle wear. |
| **Less Contamination & Fatigue:** Electric gripper removes pneumatic exhaust and replaces repetitive manual lifting. | **Simulation-to-Reality Gap:** Idealized conveyor timing omits real ramp-up, wear, and downtime. | **Sensor Delays:** Optical polling latency, bounce, and belt slip can offset the `X ≥ 0.044 m` stop point. |

---

## Conclusion

The simulated Universal Robots UR5 and OnRobot RG2 pick-and-place workcell successfully transferred all three `0.45 kg` semiconductor wafer boxes from the input conveyor to their dedicated output bays in `48.25 s` with zero collisions. Smooth quintic S-curve trajectories held maximum box tilt to `0.235°` (`47%` of the `0.50°` limit) while maintaining singularity clearance (`Min w(q) = 0.0816`). Both static kinematic errors (`0.0005 mm` FK, `< 0.00041 mm` IK) and dynamic tracking error (`0.430 mm`) stayed well within sub-millimeter precision, confirming the cell's suitability pending physical speed-margin buffering and friction validation.

---

## References

1. Coppelia Robotics — CoppeliaSim (`https://www.coppeliarobotics.com/`)
2. ROS 2 Humble & Webots Tutorials (`https://docs.ros.org/en/humble/Tutorials/Advanced/Simulators/Webots/Installation-Windows.html`)
3. MathWorks ROS 2 Getting Started (`https://www.mathworks.com/help/ros/ug/get-started-with-ros-2.html`)
4. Cyberbotics (`https://cyberbotics.com/`)
5. KKMM4833 Manufacturing Automation, *Topic 6: Robotic Arm Position Analysis*, lecture slides.
6. KKMM4833 Manufacturing Automation, *Topic 7-1: Introduction to Robot Arm Kinematics*, lecture slides.
7. KKMM4833 Manufacturing Automation, *Topic 8-1b: Forward Kinematics*, lecture slides.
8. KKMM4833 Manufacturing Automation, *Topic 8-2: Denavit–Hartenberg Algorithms*, lecture slides.
9. KKMM4833 Manufacturing Automation, *Topic 8-5: Example of Robot Kinematics*, lecture slides.

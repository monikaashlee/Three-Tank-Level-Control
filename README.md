
# Three-Tank Level Control and Pump Sequencing System

An Industrial Automation project implementing a three-tank level monitoring and pump sequencing system using Factory I/O and Control I/O.

## Project Overview

This project focuses on automating water-level management across a three-tank system using PLC-based control logic. The system uses level monitoring, comparator blocks, memory elements and pump sequencing to regulate the transfer of water between tanks.

The control logic incorporates hysteresis-based switching to reduce frequent ON/OFF operations and improve system stability.

## Objectives

- Develop an automated three-tank level control system.
- Implement sequential pump operation based on tank-level conditions.
- Monitor tank levels using simulated level sensors.
- Apply comparator and Set-Reset (SR) logic for control decisions.
- Implement interlocking and dry-run protection logic.

## Software and Tools

- Factory I/O – Industrial process simulation
- Control I/O – Control logic development
- PLC Logic – Comparator, SR, AND and Assign function blocks

## Control Strategy

The system uses level-based control with two switching thresholds:

| Parameter | Value |
|---|---:|
| Lower threshold | 3 units |
| Upper threshold | 8 units |
| Control method | Hysteresis |

The comparator blocks evaluate tank-level measurements against the configured thresholds. SR logic blocks maintain control states, while assignment blocks generate the corresponding output signals.

## System Implementation

The project includes:

- Three-tank level monitoring.
- Simulated water transfer and pump sequencing.
- Comparator-based level detection.
- SR latch-based control logic.
- Interlocking and dry-run protection considerations.

## Repository Structure

```text
Three-Tank-Level-Control/
│
├── Factory-IO/
│   ├── Level Control.factoryio
│   └── TANK.factoryio
│
├── Control-IO/
│   ├── tank.controlio
│   └── Diagram1.controlio
│
├── Documentation/
│   └── control-logic-notes.md
│
├── Demo/
│   └── three-tank-demo.mp4
│
└── README.md
```

## Simulation Demonstration

A recorded demonstration of the three-tank simulation is available in the `Demo` folder.

[View Simulation Demonstration](Demo/three-tank-demo.mp4)

## Future Improvements

- Implement and validate the complete PLC control sequence.
- Extend fault detection and safety monitoring.
- Analyse system response under different operating conditions.
- Explore real-time hardware integration.

## Project Status

Simulation and control logic developed and documented using Factory I/O and Control I/O.

The native project files are included for reference and can be opened using compatible Windows installations.

---

**Domain:** Industrial Automation | PLC Programming | Process Control


## Project Visualisation

### 1. Three-Tank System Simulation – Factory I/O

The simulation represents water transfer from a source sump to an intermediate tank and subsequently to an overhead tank.

![Three-Tank Factory I/O Simulation](Documentation/Images/factory-io-three-tank.png)

### 2. Control Logic Implementation – Control I/O

The control logic coordinates tank-level conditions and pump operation through programmed function blocks.

![Control I/O Logic Diagram](Documentation/Images/control-io-logic.png)

## Demonstration

Watch the recorded simulation:

[Three-Tank Level Control – Demo](Demo/three-tank-demo.mp4)


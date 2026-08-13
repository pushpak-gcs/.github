# PUSHPAK

### Engineering Intelligent Machines

PUSHPAK is an engineering initiative focused on building intelligent
machines through the integration of robotics, autonomous systems,
AI, sensing, imaging, and software.

Our current work is centered around **PUSHPAK GCS — a modular
Ground Control Station for autonomous vehicles.**

---

## 🚀 PUSHPAK GCS

PUSHPAK GCS is a modular ground-control platform designed to provide
mission planning, vehicle communication, telemetry, vehicle-state
management, and operator-facing control through a unified system.

### System Architecture

<p align="center">
  <img
    src="./profile/pushpak-gcs-dark.svg"
    alt="PUSHPAK GCS System Architecture"
  />
</p>

The system is divided into independent components so that core
capabilities can evolve independently while maintaining clear
interfaces between mission management, communication, telemetry,
vehicle services, and the desktop application.

---

## 🧩 The PUSHPAK GCS Ecosystem

| Repository | Purpose |
|------------|---------|
| [`pushpak-core`](https://github.com/PUSHPAK/pushpak-core) | Core runtime providing MAVLink communication, telemetry, mission management, and vehicle services |
| [`pushpak-mavlink`](https://github.com/PUSHPAK/pushpak-mavlink) | MAVLink core and transport layer for PUSHPAK GCS |
| [`pushpak-mission`](https://github.com/PUSHPAK/pushpak-mission) | Mission planning and intelligence engine |
| [`pushpak-telemetry`](https://github.com/PUSHPAK/pushpak-telemetry) | Telemetry engine and vehicle-state management |
| [`pushpak-desktop`](https://github.com/PUSHPAK/pushpak-desktop) | Desktop Ground Control Station built with Electron and React |
| [`pushpak-ui`](https://github.com/PUSHPAK/pushpak-ui) | Reusable UI components and design system |
| [`pushpak-docs`](https://github.com/PUSHPAK/pushpak-docs) | Architecture, roadmap, and contributor documentation |

---

## ⚙️ Core Capabilities

### Mission Management
Plan, manage, and execute missions through a dedicated mission
system designed to support multiple missions and mission workflows.

### MAVLink Communication
Communication infrastructure for interacting with vehicles and
autopilot systems through MAVLink.

### Telemetry & Vehicle State
A dedicated telemetry layer responsible for processing and managing
vehicle state and real-time information.

### Vehicle Services
Core services that provide a consistent interface between the
ground-control system and connected vehicles.

### Desktop Ground Control
A dedicated desktop application providing the operator-facing
interface for interacting with the system.

### Modular UI
A reusable component library and design system shared across the
PUSHPAK ecosystem.

---

## 🏗️ Engineering Approach

PUSHPAK is being developed around a modular architecture where
individual capabilities are separated into focused components.

This allows us to:

- Develop subsystems independently
- Keep communication interfaces well-defined
- Reuse core components across applications
- Support different vehicles and hardware
- Evolve the platform without tightly coupling every subsystem

The goal is not simply to build another drone application, but to
develop a foundation that can support increasingly capable
intelligent machines.

---

## 🔬 Current Focus

### Built / In Active Development

- Ground Control Station
- MAVLink communication
- Mission planning
- Telemetry and vehicle-state management
- Vehicle services
- Desktop application
- Reusable UI system
- Technical architecture and documentation

### Expanding Toward

- Autonomous systems
- AI-assisted operations
- Computer vision
- Advanced sensing
- Imaging and camera systems
- Broader robotics applications

---

## 🌱 Long-Term Vision

PUSHPAK aims to grow from a ground-control platform into a broader
ecosystem for intelligent physical systems.

Our long-term interests span:

**Robotics · Autonomous Flight · AI · Imaging · Cameras · Sensors ·
Edge Computing · Software · Intelligent Machines**

We believe the most capable machines will come from tightly
integrated hardware, software, sensing, and intelligence.

---

## 🛠️ Technology

Our current engineering work spans technologies including:

**Python · TypeScript · React · Electron · MAVLink · ArduPilot ·
Linux**

The technology stack will evolve with the requirements of the
systems we build.

---

## 📚 Documentation

Architecture, development notes, roadmap, and contributor
documentation are available in:

**[`pushpak-docs`](https://github.com/PUSHPAK/pushpak-docs)**

---

## 🤝 Contributing

PUSHPAK is being developed as an open engineering project.

If you're interested in robotics, autonomous systems, AI,
embedded systems, software engineering, or intelligent machines,
explore the repositories and join the development.

---

<p align="center">
  <strong>PUSHPAK</strong><br>
  Engineering Intelligent Machines
</p>

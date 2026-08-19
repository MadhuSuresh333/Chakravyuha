# CHAKRAVYUHA — VEGA Autopilot

## NIDAR VEGAPilot Project

CHAKRAVYUHA is developing an indigenous multirotor flight-controller and autopilot system using the **ARIES v3 VEGA Processor Board** for the NIDAR VEGAPilot challenge.

Our goal is to integrate the organiser-prescribed multirotor components with a VEGA-based autopilot that can:

- Read and validate flight sensors
- Estimate attitude and vehicle state
- Stabilise the multirotor using PID control
- Generate safe PWM signals for ESCs and motors
- Communicate with Mission Planner through telemetry
- Support altitude hold and position hold
- Execute waypoint missions
- Perform Return-to-Launch / Return-to-Home (RTL)
- Record logs and react safely to faults

> We intentionally avoid over-engineering—on VEGA ET1031, flight-proven reliability beats feature breadth.

---

## Team

| Member | Role | Main Ownership |
|---|---|---|
| Member 1 | Team Lead & Platform Engineer | VEGA board bring-up, scheduler, watchdog, integration, releases |
| Member 2 | Sensor & Estimation Engineer | IMU/GNSS drivers, calibration, complementary filter, sensor health |
| Member 3 | Flight-Control Engineer | PID loops, motor mixer, ESC/PWM output, arming and motor safety |
| Member 4 | Navigation & Mission Engineer | Altitude/position hold, waypoints, RTL, mission state machine |
| Member 5 | GCS & Telemetry Engineer | MAVLink, Mission Planner, UART/telemetry, mission upload/read-back |
| Member 6 | Hardware, Power & CATIA Engineer | Airframe integration, wiring, power, mounts, CATIA assembly |

Replace `Member 1` through `Member 6` with actual team-member names.

---

## System Overview

```text
                    ┌─────────────────────────┐
                    │ Mission Planner / GCS   │
                    └───────────┬─────────────┘
                                │ MAVLink telemetry
                                ▼
┌─────────────┐          ┌───────────────┐          ┌────────────┐
│ IMU / GNSS /│ ───────► │ ARIES v3      │ ───────► │ ESCs       │
│ Barometer   │          │ VEGA Autopilot│          │ + Motors   │
└─────────────┘          │               │          └─────┬──────┘
                         │ - Estimation  │                │
                         │ - PID control │                ▼
                         │ - Navigation  │          Multirotor
                         │ - Safety      │
                         └───────────────┘
```

### Flight-control data flow

```text
Sensors
   ↓
Sensor drivers and calibration
   ↓
Attitude / position estimate
   ↓
Navigation or pilot setpoint
   ↓
PID flight controller
   ↓
Motor mixer
   ↓
PWM output → ESCs → motors
```

---

## Repository Structure

```text
chakravyuha-vega-autopilot/
│
├── README.md
├── .gitignore
│
├── firmware/
│   ├── platform/        # Board startup, scheduler, watchdog
│   ├── drivers/         # IMU, GNSS, barometer, UART, SPI, I2C, PWM
│   ├── estimation/      # Calibration and complementary filter
│   ├── control/         # PID loops, motor mixer, ESC/PWM output
│   ├── navigation/      # Hold modes, waypoints, RTL, mission states
│   ├── telemetry/       # MAVLink, UART and telemetry communication
│   ├── safety/          # Arming, failsafes, limits, health checks
│   ├── config/          # Parameters and vehicle configuration
│   └── tests/           # Unit, bench and integration tests
│
├── hardware/
│   ├── bom/             # Bill of materials and component evidence
│   ├── wiring/          # Wiring diagrams and harness documentation
│   ├── pinmaps/         # VEGA pin maps and signal interfaces
│   └── power/           # Power architecture and battery monitoring
│
├── catia/
│   ├── assemblies/      # CATIA drone assembly files
│   ├── parts/           # Custom mounts, plates and brackets
│   ├── drawings/        # Dimensioned fabrication drawings
│   └── exports/         # PDF, STEP and image exports
│
├── simulation/          # Controller and mission simulations
│
├── docs/
│   ├── architecture/    # Block diagrams and interface documents
│   ├── requirements/    # Rules, requirements and traceability matrix
│   ├── test-plans/      # Bench/flight test cards and checklists
│   ├── flight-logs/     # Flight records and post-flight notes
│   ├── presentations/   # Proposal, design review and pitch decks
│   └── meeting-notes/   # Weekly meeting notes and action items
│
└── tools/
    ├── scripts/         # Build, flashing and helper scripts
    └── log-parsers/     # Telemetry and flight-log analysis tools
```

---

## Development Principles

1. **Safety before features**  
   No feature reaches flight testing until it has passed the relevant bench test.

2. **No motor bypass**  
   Only the flight-control module may generate final motor/ESC PWM commands.

3. **One feature at a time**  
   Implement, test, log, review and merge one small change before adding another.

4. **Version every flight**  
   Every bench or flight test must record the firmware version, parameter version, hardware configuration and result.

5. **No unapproved hardware substitutions**  
   Hardware must match the organiser-prescribed list and the current BOM.

6. **No direct changes to `main`**  
   All changes are developed in a feature branch and merged through a pull request.

7. **No unverified claims**  
   A feature is only called “working” when supported by a log, test result, screenshot, video, or repeatable bench demonstration.

---

## Git Workflow

### Branch naming

```text
feature/imu-driver
feature/complementary-filter
feature/pid-rate-loop
feature/motor-mixer
feature/rtl-state-machine
feature/mavlink-heartbeat
feature/catia-battery-mount
fix/gps-parser-timeout
docs/bom-revision-01
```

### Commit-message format

```text
feat: add IMU SPI read function
feat: publish MAVLink heartbeat
fix: limit PWM output to safe range
test: add RTL timeout test
docs: update VEGA pin map
cad: add ARIES v3 mounting plate
```

### Pull-request rule

Every pull request must include:

- What changed
- Which module is affected
- How it was tested
- Test result or evidence location
- Known limitations, if any

---

## Development Milestones

| Milestone | Target Deliverable | Minimum Proof |
|---|---|---|
| M1 — Platform bring-up | VEGA SDK, firmware build, serial console, scheduler | Boot log and timer test |
| M2 — Sensor bring-up | IMU/GNSS data and calibration | Sensor values and orientation test |
| M3 — Motor-output bench test | PWM, ESC interface and motor mapping | Props-off motor test record |
| M4 — GCS integration | Mission Planner connection and telemetry | Heartbeat and live telemetry screenshot |
| M5 — Stabilised flight | Attitude control and controlled hover | Flight log and test record |
| M6 — Hold modes | Altitude and position hold | Repeatable controlled test |
| M7 — RTL and failsafes | Return-to-home and triggered failsafe response | Failsafe matrix and logs |
| M8 — Waypoint mission | Mission upload, execution and completion | Mission log and GCS evidence |
| M9 — Competition release | Frozen firmware, parameters, BOM and test records | Full rehearsal |

---

## Flight-Test Progression

```text
Board boot
    ↓
Sensor readout
    ↓
Motor PWM test with propellers removed
    ↓
Motor order and direction verification
    ↓
Mission Planner heartbeat and telemetry
    ↓
Controlled manual stabilisation
    ↓
Altitude hold
    ↓
Position hold
    ↓
RTL and failsafe testing
    ↓
Waypoint mission
    ↓
Full mission rehearsal
```

Do not skip stages.

---

## Test Evidence

Each feature owner must save evidence in the correct location.

| Evidence | Location |
|---|---|
| Firmware test results | `firmware/tests/` |
| Wiring diagrams and pin maps | `hardware/wiring/` and `hardware/pinmaps/` |
| CATIA exports and drawings | `catia/exports/` and `catia/drawings/` |
| Bench-test cards | `docs/test-plans/` |
| Flight logs and reports | `docs/flight-logs/` |
| BOM and compliance documents | `hardware/bom/` |
| Architecture diagrams | `docs/architecture/` |
| Presentation files | `docs/presentations/` |

---

## Firmware Release Tags

Use tags before important test stages:

```text
v0.1-board-boot
v0.2-sensors
v0.3-pwm-bench
v0.4-gcs-connected
v0.5-manual-stable
v0.6-hold-modes
v0.7-rtl-tested
v0.8-waypoint-mission
v1.0-competition-candidate
```

---

## Pre-Flight Rule

No outdoor flight occurs unless:

- The correct firmware version is recorded
- The correct parameter/configuration version is recorded
- Battery, power wiring and connectors are checked
- Motor order and propeller direction are verified
- Sensor health is acceptable
- Telemetry/GCS link is verified
- The flight objective and abort condition are written down
- The required team members agree that the aircraft is safe to fly

---

## Contact and Ownership

For module-specific work, contact the module owner listed in the team table.

For integration, release approval, changes to shared interfaces, or changes affecting more than one module, contact the **Team Lead & Platform Engineer**.

---

## Status

**Current Stage:** Concept proposal and system planning  
**Next Target:** VEGA development environment setup, repository initialisation, and board boot test  

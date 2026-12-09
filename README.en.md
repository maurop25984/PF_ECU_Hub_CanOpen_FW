# ECU Hub CANopen — Precision Seeding Control (LPC1769)

[🇪🇸 Español](README.md) · **🇬🇧 English**

![Language](https://img.shields.io/badge/Language-C%20(C99)-00599C?logo=c&logoColor=white)
![Core](https://img.shields.io/badge/Core-ARM%20Cortex--M3-0091BD?logo=arm&logoColor=white)
![MCU](https://img.shields.io/badge/MCU-NXP%20LPC1769-0080C6)
![Fieldbus](https://img.shields.io/badge/Fieldbus-CANopen%20CiA--301-FF6B00)
![CAN](https://img.shields.io/badge/CAN-J1939--style-2E7D32)
![Build](https://img.shields.io/badge/Build-MCUXpresso%20%2B%20Docker-4A154B)
![Debug](https://img.shields.io/badge/Debug-J--Link%20SWD-1F425F)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-Proprietary-red)

> **Bare-metal** embedded firmware that coordinates up to **20 CANopen electric motor nodes**
> for precision seeding dosage and section control in agricultural machinery, running on an
> **NXP LPC1769 (ARM Cortex-M3)**.

---

## What is this?

The **ECU Hub** is the central control unit of a precision seeding network. It acts as the
**CANopen master** of a motor-drive bus, computes per-product and per-section dosage, runs
closed-loop control of every motor (PID), and supervises overall system health through an alarm
engine, diagnostics and persistent configuration stored in flash.

The firmware runs on a deterministic cooperative loop with strict timing (watchdog fed on every
iteration), designed for the electrical and vibration environment of a field machine.

## Key features

- **CANopen master (CiA-301):** SDO, PDO/TPDO3, NMT, heartbeat and Node-ID assignment.
- **Up to 20 electric motor nodes** — profiles for **DOGA 31xE** and **ROJ DMD-0** drives.
- **J1939-style messaging** (PGN, source address, 64-bit NAME) for the virtual terminal (VT) and
  the rest of the ECU network.
- **ISO-TP transport** (vendored isotp-c) plus Fast-Packet and multi-packet.
- **Closed-loop motor control** with PID and Kalman / median / run-average filters + debounce.
- **Per-product dosage and section/row control:** row masks, overlap, GPS-based ON/OFF timing and
  row-status feedback.
- **Motor fault handling** (dosage not reached, blocked RPM, disconnection, out-of-range current)
  with automatic recovery and node restart.
- **Alarm engine:** 23 alarms with groups, notification, causes, latching and clearing.
- **Configuration persistence** in internal flash and external SPI flash, with **CRC32** and IAP.
- **Field robustness:** watchdog, reset-cause detection, UART diagnostics and I/O manager.

## Architecture

```
                         ┌────────────────────────────────────────────┐
   CAN bus (J1939-style) │            ECU Hub  (LPC1769)              │
   PGN · Source Address  │                                            │
  ◄─────────────────────►│  main.c  ──  cooperative loop + WDT         │
                         │      │                                     │
                         │  ecuNetworkManager  ◄──► CANopen (CiA-301) │
                         │      │      SDO · PDO · NMT · Heartbeat    │
                         │  processManager (20 ms tick)               │
                         │   ├── Motor control (PID)                  │
                         │   ├── Dosage / sections                    │
                         │   ├── Alarm management                     │
                         │   ├── I/O and calibration                  │
                         │   └── Flash persistence + CRC32            │
                         │      │                                     │
                         │  LPC1769 drivers: CAN · SPI · ADC · PWM ·  │
                         │                   UART · Timers · WDT · IAP │
                         └───────────────┬────────────────────────────┘
                                         │ CANopen
                          ┌──────────────┴───────────────┐
                          │  20 electric motor nodes      │
                          │  DOGA 31xE  ·  ROJ DMD-0      │
                          └──────────────────────────────┘
```

`main.c` initializes all subsystems (clock, UART, timers, memory, I/O, CAN network, signal
dictionary), starts the watchdog and enters a loop that serves CAN RX/TX, I/O, alarms and the
fixed-step `processManager`.

## Tech stack

| Area | Detail |
|---|---|
| Language | C (C99) — ~157 source files |
| MCU | NXP LPC1769 · ARM Cortex-M3 · 120 MHz |
| Toolchain | MCUXpresso IDE / Code Red · GNU ARM |
| Build | AWS CodeBuild + Docker (headless), `version.h` auto-generated from `git describe` |
| Fieldbus | CANopen CiA-301 (SDO, PDO/TPDO3, NMT, heartbeat, node-ID assignment) |
| Network | J1939-style messaging (PGN, source address, 64-bit NAME) |
| Transport | ISO-TP (isotp-c), Fast-Packet, multi-packet |
| Control | PID, Kalman / median / run-average filters, debounce |
| Persistence | Internal flash + external SPI flash, CRC32, IAP |
| Robustness | Watchdog, diagnostics, UART debug |
| Debug HW | J-Link · SWD |

## Repository layout

```
ECU_Hub_CANOpen/
├── App/                  # Application logic
│   ├── AppFunctions/      # Dosage, motor control, removers
│   ├── AppProcess/        # Processes: seeding, calibration, outputs, flash
│   ├── MotorDrivers/      # CANopen profiles for DOGA / ROJ
│   └── Admin/             # Auto-generated tables: CAN, alarms, I/O, variables
├── Commons/              # Reusable layers
│   ├── Communication/     # CANopen, J1939-like, ISO-TP, PDU, message manager
│   ├── AlarmManager/      # Alarm engine
│   ├── Processes/         # Process framework
│   ├── Dictionary/        # Signal/variable dictionary + diagnostics
│   ├── SpecificFunctions/ # PID, filters, DC motor
│   └── ...
├── Drivers/              # LPC1769 BSP: CAN, SPI, UART, timers, ADC, PWM, WDT, IAP
├── libslpc1769/          # Submodule: LPCOpen (chip + board)
├── 3rd-party/            # Ceedling (Unity) · isotp-c
├── codebuild/            # Buildspec and CI tooling (AWS CodeBuild)
├── build.sh              # Docker-based headless build
└── App/version.h         # Generated at build time (do not edit by hand)
```

## Build & flash

**Requirements:** Docker (for the containerized build) or MCUXpresso IDE. The build tooling uses a
CI image with the GNU ARM toolchain preinstalled.

```bash
# 1) Clone with the library submodule (LPCOpen)
git clone --recurse-submodules https://github.com/LeafAgrotronic/FW_ECU_Hub_CANOpen.git

# 2) Build (headless, via Docker/AWS CodeBuild)
./build.sh
# → produces artifacts/ECU_Hub_CANOpen.hex
```

**IDE alternative:** import the project into MCUXpresso, build the `ECU_Hub_CANOpen/Debug`
configuration and flash the `.hex` over **J-Link (SWD)**.

> `App/version.h` is regenerated automatically from `git describe` on every build
> (major/minor/patch/build + short hash). It is never edited manually.

## Project status

- **Version:** `1.1.1` (actively developed).
- **Platform:** Leaf Agrotronic seeder controller family.
- Tagged releases with ongoing work on motor control, alarms and multi-product compatibility.

## About Leaf Agrotronic

[Leaf Agrotronic](https://github.com/LeafAgrotronic) builds precision-agriculture technology:
seeder controllers, variable-rate dosing and machine electronics. This firmware is part of its
embedded control platform.

## Contact

Looking to bring embedded firmware, CANopen/CAN and motor-control expertise to your team?
Let's talk!

- **Email:** [your email]
- **LinkedIn:** [your LinkedIn]
- **GitHub:** [your GitHub]
- **Freelance / availability:** [your brand or link]

## License

**Proprietary** software of **Leaf Agrotronic SRL** — All rights reserved.
This repository and its documentation are shared for **technical portfolio** purposes only;
use, copying or distribution of the code requires express authorization from the owner.

# ECU Hub CANopen — Control de Siembra de Precisión (LPC1769)

**🇪🇸 Español** · [🇬🇧 English](README.en.md)

![Language](https://img.shields.io/badge/Language-C%20(C99)-00599C?logo=c&logoColor=white)
![Core](https://img.shields.io/badge/Core-ARM%20Cortex--M3-0091BD?logo=arm&logoColor=white)
![MCU](https://img.shields.io/badge/MCU-NXP%20LPC1769-0080C6)
![Fieldbus](https://img.shields.io/badge/Fieldbus-CANopen%20CiA--301-FF6B00)
![CAN](https://img.shields.io/badge/CAN-J1939--style-2E7D32)
![Build](https://img.shields.io/badge/Build-MCUXpresso%20%2B%20Docker-4A154B)
![Debug](https://img.shields.io/badge/Debug-J--Link%20SWD-1F425F)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-Proprietary-red)

> Firmware embebido **bare-metal** que coordina hasta **20 motores eléctricos CANopen** para
> dosificación de siembra y control de secciones en maquinaria agrícola, sobre un
> **NXP LPC1769 (ARM Cortex-M3)**.

---

## ¿Qué es esto?

El **ECU Hub** es la unidad central de control de una red de siembra de precisión. Actúa como
**maestro CANopen** de una red de drivers de motor, calcula la dosificación por producto y por
sección, ejecuta el control en lazo cerrado de cada motor (PID) y supervisa el estado completo del
sistema mediante un motor de alarmas, diagnóstico y persistencia de configuración en flash.

El firmware corre sobre un lazo cooperativo determinístico con temporización estricta (watchdog
alimentado en cada iteración), pensado para operar en el entorno eléctrico y de vibración de una
máquina agrícola en campo.

## Características principales

- **Maestro CANopen (CiA-301):** SDO, PDO/TPDO3, NMT, heartbeat y asignación de Node-ID.
- **Hasta 20 nodos de motor eléctrico** — perfiles para variadores **DOGA 31xE** y **ROJ DMD-0**.
- **Mensajería estilo J1939** (PGN, source address, NAME de 64 bits) para comunicación con la consola
  virtual (VT) y el resto de ECUs de la red.
- **Transporte ISO-TP** (isotp-c vendorizado) + Fast-Packet y multi-packet.
- **Control de motores en lazo cerrado** con PID y filtros Kalman / mediana / run-average + debounce.
- **Dosificación por producto y control de secciones/surcos:** máscaras de líneas, solapamiento,
  tiempos de ON/OFF con base GPS y respuesta de estado de surcos.
- **Compensación de errores de motor** (dosificación no alcanzada, RPM bloqueado, desconexión,
  corriente fuera de rango) con recuperación automática y reinicio de nodos.
- **Motor de alarmas:** 23 alarmas con grupos, notificación, causas, latcheo y limpieza.
- **Persistencia de configuración** en flash interna y flash SPI externa, con **CRC32** e IAP.
- **Robustez en campo:** watchdog, detección de resets, diagnóstico por UART y gestor de E/S.

## Arquitectura

```
                         ┌────────────────────────────────────────────┐
   Bus CAN (J1939-like)  │            ECU Hub  (LPC1769)              │
   PGN · Source Address  │                                            │
  ◄─────────────────────►│  main.c  ──  lazo cooperativo + WDT         │
                         │      │                                     │
                         │  ecuNetworkManager  ◄──► CANopen (CiA-301) │
                         │      │      SDO · PDO · NMT · Heartbeat    │
                         │  processManager (tick 20 ms)               │
                         │   ├── Control de motores (PID)             │
                         │   ├── Dosificación / secciones             │
                         │   ├── Gestión de alarmas                   │
                         │   ├── E/S y calibraciones                  │
                         │   └── Persistencia flash + CRC32           │
                         │      │                                     │
                         │  Drivers LPC1769: CAN · SPI · ADC · PWM ·  │
                         │                   UART · Timers · WDT · IAP │
                         └───────────────┬────────────────────────────┘
                                         │ CANopen
                          ┌──────────────┴───────────────┐
                          │  20 nodos de motor eléctrico  │
                          │  DOGA 31xE  ·  ROJ DMD-0      │
                          └──────────────────────────────┘
```

El `main.c` inicializa subsistemas (clock, UART, timers, memoria, I/O, red CAN, diccionario de
señales), arranca el watchdog y entra en un lazo que atiende RX/TX de CAN, E/S, alarmas y el
`processManager` a paso fijo.

## Stack tecnológico

| Área | Detalle |
|---|---|
| Lenguaje | C (C99) — ~157 archivos fuente |
| MCU | NXP LPC1769 · ARM Cortex-M3 · 120 MHz |
| Toolchain | MCUXpresso IDE / Code Red · GNU ARM |
| Build | AWS CodeBuild + Docker (headless), `version.h` autogenerado desde `git describe` |
| Fieldbus | CANopen CiA-301 (SDO, PDO/TPDO3, NMT, heartbeat, node-ID assignment) |
| Red | Mensajería estilo J1939 (PGN, source address, NAME de 64 bits) |
| Transporte | ISO-TP (isotp-c), Fast-Packet, multi-packet |
| Control | PID, filtros Kalman / mediana / run-average, debounce |
| Persistencia | Flash interna + SPI externa, CRC32, IAP |
| Robustez | Watchdog, diagnóstico, UART debug |
| Debug HW | J-Link · SWD |

## Estructura del repositorio

```
ECU_Hub_CANOpen/
├── App/                  # Lógica de aplicación
│   ├── AppFunctions/      # Dosificación, control de motores, removedores
│   ├── AppProcess/        # Procesos: siembra, calibración, salidas, flash
│   ├── MotorDrivers/      # Perfiles CANopen DOGA / ROJ
│   └── Admin/             # Tablas autogeneradas: CAN, alarmas, E/S, variables
├── Commons/              # Capas reutilizables
│   ├── Communication/     # CANopen, J1939-like, ISO-TP, PDU, message manager
│   ├── AlarmManager/      # Motor de alarmas
│   ├── Processes/         # Framework de procesos
│   ├── Dictionary/        # Diccionario de señales/variables + diagnóstico
│   ├── SpecificFunctions/ # PID, filtros, motor DC
│   └── ...
├── Drivers/              # BSP LPC1769: CAN, SPI, UART, timers, ADC, PWM, WDT, IAP
├── libslpc1769/          # Submódulo: LPCOpen (chip + board)
├── 3rd-party/            # Ceedling (Unity) · isotp-c
├── codebuild/            # Buildspec y herramientas de CI (AWS CodeBuild)
├── build.sh              # Build headless vía Docker
└── App/version.h         # Generado en build (no editar a mano)
```

## Compilación y flasheo

**Requisitos:** Docker (para el build por contenedor) o MCUXpresso IDE. La herramienta de build
usa una imagen de CI con el toolchain GNU ARM preinstalado.

```bash
# 1) Clonar con el submódulo de librerías (LPCOpen)
git clone --recurse-submodules https://github.com/LeafAgrotronic/FW_ECU_Hub_CANOpen.git

# 2) Compilar (headless, vía Docker/AWS CodeBuild)
./build.sh
# → genera artifacts/ECU_Hub_CANOpen.hex
```

**Alternativa IDE:** importar el proyecto en MCUXpresso, compilar la configuración
`ECU_Hub_CANOpen/Debug` y flashear el `.hex` por **J-Link (SWD)**.

> `App/version.h` se regenera automáticamente a partir de `git describe` en cada build
> (major/minor/patch/build + hash corto). No se edita manualmente.

## Estado del proyecto

- **Versión:** `1.1.1` (desarrollo activo).
- **Plataforma:** familia de controladores de siembra de Leaf Agrotronic.
- Historial con releases etiquetadas y trabajo continuo sobre control de motores, alarmas y
  compatibilidad multi-producto.

## Sobre Leaf Agrotronic

[Leaf Agrotronic](https://github.com/LeafAgrotronic) desarrolla tecnología de agricultura de
precisión: controladores de siembra, dosificación variable y electrónica de máquina. Este firmware
es parte de su plataforma de control embebido.

## Contacto

¿Buscás incorporar experiencia en firmware embebido, CANopen/CAN y control de motores?
¡Hablemos!

**Mauro Pivetta** — Desarrollador de software embebido

- GitHub: [@maurop25984](https://github.com/maurop25984)
- Email: [maurofpivetta@gmail.com](mailto:maurofpivetta@gmail.com)
- **GitHub:** [maurop25984](https://github.com/maurop25984)

## Licencia

Software **propietario** de **Leaf Agrotronic SRL** — Todos los derechos reservados.
Este repositorio y su documentación se comparten únicamente con fines de **portafolio técnico**;
el uso, copia o distribución del código requiere autorización expresa del titular.

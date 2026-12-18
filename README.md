<div align="center">

# Arduino Logic Calculator

**A low-cost, handheld multi-mode calculator powered by Arduino UNO R3 with a custom 3D-printed enclosure.**

[![Platform](https://img.shields.io/badge/Platform-Arduino%20UNO%20R3-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Language](https://img.shields.io/badge/Firmware-C%2B%2B%20%28Arduino%29-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](firmware/Logic_Calculator/Logic_Calculator.ino)
[![CAD](https://img.shields.io/badge/Enclosure-SolidWorks%20%2B%20PLA-E32219?style=for-the-badge)](images/cad-enclosure-closed.jpg)

<br />

<img src="images/final-device.jpg" alt="Assembled Arduino Logic Calculator in its 3D-printed enclosure" width="460" />

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement & Objectives](#problem-statement--objectives)
- [Key Features](#key-features)
- [Technology Stack & Hardware](#technology-stack--hardware)
- [System Architecture](#system-architecture)
- [Firmware Workflow & State Machine](#firmware-workflow--state-machine)
- [Core Technical Implementation](#core-technical-implementation)
- [Hardware Pin Mapping & Controls](#hardware-pin-mapping--controls)
- [Mechanical Design & Physical Build](#mechanical-design--physical-build)
- [Role & Contributions](#role--contributions)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Usage Instructions](#usage-instructions)
- [Known Limitations & Future Improvements](#known-limitations--future-improvements)
- [Author & Contact](#author--contact)

---

## Project Overview

**Arduino Logic Calculator** is a standalone, battery-powered embedded calculator built around an **Arduino UNO R3**, a **16x2 parallel character LCD**, and a **5x4 membrane keypad**, housed inside a custom **SolidWorks-designed 3D-printed PLA enclosure**.

Developed as a collaborative team project for the **Digital Logic Design** course at the **Egyptian Chinese University (ECU)**, Faculty of Computer & Information Systems, the device goes beyond standard arithmetic by integrating five selectable operating modes—Basic Arithmetic, Scientific Mode, Unit Converter, Currency Converter, and an interactive Math Game—into a single 744-line embedded C++ state machine.

---

## Problem Statement & Objectives

Branded scientific calculators in the Egyptian market typically cost between **1,000 and 2,000 EGP**, creating a financial barrier for students. This project set out to engineer a practical, self-contained alternative using accessible off-the-shelf hardware.

**Core Objectives:**
- **Cost Efficiency:** Build a functional handheld calculator from simple components with a target bill-of-materials under **600 EGP**.
- **Multi-Mode Utility:** Support everyday arithmetic, unit conversions, currency conversions to EGP, and mental-math practice on a single microcontroller.
- **Ergonomic Packaging:** Design and 3D-print a compact enclosure capable of housing the Arduino UNO R3, dual 18650 Li-ion cells, parallel LCD, keypad, and an external contrast adjustment knob.
- **Reliable Key Mapping:** Resolve key-mapping conflicts across a 20-key membrane matrix by assigning explicit, mode-dependent behavior to shared keys.

---

## Key Features

| Mode | Capabilities | Implementation Status |
| :--- | :--- | :--- |
| **1. Basic Mode** | Addition (`+`), subtraction (`-`), multiplication (`*`), division (`/`), decimal input, and division-by-zero protection | Implemented |
| **2. Scientific Mode** | Multi-term expression entry with `+`, `-`, `*`, `/` and evaluator support for exponentiation (`^` via `pow()`) | Partially implemented (`^` trigger is currently unreachable; see [Known Limitations](#known-limitations--future-improvements)) |
| **3. Unit Converter** | Bidirectional conversions: `Kg <-> g`, `Km <-> m`, and `°C <-> °F` | Implemented |
| **4. Currency Converter** | Fixed-rate conversions to Egyptian Pound (`EGP`): `USD`, `EUR`, `GBP`, and `SAR` | Implemented |
| **5. Math Game** | Randomly generated `+`, `-`, `*`, `/` quizzes with 3 attempts, live score tracking, and clean integer division | Implemented |
| **Global Navigation** | Non-blocking double-press `#` (`< 500 ms`) to return to the mode selection menu from any active mode | Implemented |
| **Serial Diagnostics** | Live keypress, expression buffer, display state, and error logging over UART at `9600` baud | Implemented |

---

## Technology Stack & Hardware

### Software & Firmware
| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Firmware Language** | C++ (Arduino Sketch) | Event loop, finite-state machine, expression evaluator, and mode handlers |
| **Keypad Driver** | `Keypad` Library (Mark Stanley & Alexander Brevig) | 5x4 matrix scanning and debounced key event retrieval |
| **Display Driver** | `LiquidCrystal` (Arduino Standard Library) | 4-bit parallel control of the 16x2 character LCD |
| **Math Utilities** | `<math.h>` | Floating-point exponentiation via `pow()` |
| **Mechanical CAD** | SolidWorks | 3D enclosure modeling, component clearance checks, and assembly layout |

### Hardware Bill of Materials
- **Microcontroller:** Arduino UNO R3
- **Display:** 16x2 character LCD (4-bit parallel interface, no I2C backpack)
- **Input:** 5x4 membrane keypad (20 keys)
- **Contrast & Backlight:** 10 kOhm side-mounted potentiometer (`VO` contrast) and 220 Ohm current-limiting resistor (backlight anode `A`)
- **Power Supply:** 2 x 18650 Li-ion cells (3.7 V, 3800 mAh) with battery holders
- **Enclosure:** Custom 3D-printed PLA shell

---

## System Architecture

The firmware follows a single-loop, event-driven **Finite-State Machine (FSM)** running on the Arduino UNO R3. Hardware inputs from the 5x4 keypad matrix are polled continuously in `loop()` and routed through a central dispatcher (`handleKeyPress`) to the handler corresponding to `currentMode`, which updates shared state buffers and refreshes the 16x2 LCD.

```mermaid
flowchart LR
    subgraph Hardware_Inputs["Hardware Inputs"]
        KP["5x4 Membrane Keypad\n(Rows: 10,9,8,7,6 | Cols: 13,A4,A5,A3)"]
        POT["10 kOhm Potentiometer\n(LCD Contrast VO)"]
    end

    subgraph Firmware["Arduino UNO R3 Firmware (Logic_Calculator.ino)"]
        LOOP["loop(): keypad.getKey()"]
        DISP["handleKeyPress(key)\nMode Dispatcher"]
        FSM["Mode Handlers\nBasic | Scientific | Unit | Currency | Game"]
        EVAL["Expression Evaluator &\nConversion Engines"]
        DBL["checkDoublePress()\n500 ms millis() Window"]
        UI["updateDisplay() /\nshowError()"]
    end

    subgraph Outputs["Outputs"]
        LCD["16x2 Character LCD\n(4-bit Parallel: 12,11,5,4,3,2)"]
        SER["USB Serial Monitor\n(9600 baud Debug Logs)"]
    end

    KP --> LOOP
    LOOP --> DISP
    LOOP --> SER
    DISP --> FSM
    FSM --> DBL
    FSM --> EVAL
    EVAL --> UI
    UI --> LCD
    POT --> LCD
```

---

## Firmware Workflow & State Machine

On power-up, `setup()` initializes the 9600-baud serial interface and 16x2 LCD, displays the `"Advanced Calc 5x4 / Ver 3.0"` splash screen for 2 seconds, and enters `MODE_SELECTION`. From any active mode, pressing `#` twice within `500 ms` returns the device to the main menu.

```mermaid
stateDiagram-v2
    [*] --> Boot: Power On
    Boot --> MODE_SELECTION: Splash Screen (2000 ms)

    MODE_SELECTION --> BASIC: Select 1 + Ent/#
    MODE_SELECTION --> SCIENTIFIC: Select 2 + Ent/#
    MODE_SELECTION --> UNIT_CONVERTER: Select 3 + Ent/#
    MODE_SELECTION --> CURRENCY_CONVERTER: Select 4 + Ent/#
    MODE_SELECTION --> GAME: Select 5 + Ent/#

    BASIC --> MODE_SELECTION: Double-press # (< 500 ms)
    SCIENTIFIC --> MODE_SELECTION: Double-press # (< 500 ms)
    UNIT_CONVERTER --> MODE_SELECTION: Double-press # (< 500 ms)
    CURRENCY_CONVERTER --> MODE_SELECTION: Double-press # (< 500 ms)
    GAME --> MODE_SELECTION: Double-press # or Game Over (0 attempts)
```

---

## Core Technical Implementation

All embedded logic resides in [Logic_Calculator.ino](firmware/Logic_Calculator/Logic_Calculator.ino) and is organized into cleanly separated functional sections:

- **Context-Aware Key Remapping:** Early hardware testing revealed that several keys on the 5x4 membrane keypad triggered conflicting actions. Each mode handler (`handleBasicMode`, `handleScientificMode`, `handleUnitConverterMode`, `handleCurrencyConverterMode`, `handleGameMode`) explicitly maps physical key tokens (`F`, `G`, `*`, `#`, `U`, `D`, `L`, `E`, `N`) to mode-specific operations.
- **Non-Blocking Menu Escape (`checkDoublePress`):** Uses `millis()` timestamp comparison (`currentTime - lastPress < 500`) to distinguish a single `#` press (division in arithmetic modes) from a rapid double-press (return to `MODE_SELECTION`) without blocking keypad scanning.
- **Two-Stage Expression Evaluation (`calculate` & `evaluateExpression`):**
  1. Scans the space-delimited `expression` string for any `^` tokens and reduces them in place using `pow(left, right)`.
  2. Iterates sequentially through the remaining operands and operators (`+`, `-`, `*`, `/`), validating division against zero before updating the LCD via `showError("Div by Zero")`.
- **Conversion Tables (`convertUnits` & `convertCurrency`):** Enum-driven state cycling (`UnitType`, `CurrencyType`) allows `Up`/`Down` keys to rotate through conversion formulas and apply floating-point transformations directly on the input buffer.
- **Integer-Safe Division in Math Game (`generateProblem`):** When generating division questions (`op == 3`), the firmware generates a divisor `b = random(1, 5)` and sets the dividend `a = a * b`, guaranteeing exact whole-number answers suitable for integer keypad entry.

---

## Hardware Pin Mapping & Controls

### LCD Parallel Interface (`LiquidCrystal`, 4-bit Mode)

| LCD Pin | Arduino Pin / Connection | Purpose |
| :--- | :--- | :--- |
| `RS` | Digital `12` | Register Select |
| `EN` | Digital `11` | Enable |
| `D4` – `D7` | Digital `5`, `4`, `3`, `2` | 4-bit Data Bus |
| `VSS`, `RW`, `K` | `GND` | Ground, Write Mode, Backlight Cathode |
| `VDD` | `5V` | Logic Power |
| `VO` | 10 kOhm Potentiometer Wiper | Display Contrast (outer pins to `5V` and `GND`) |
| `A` | `5V` via 220 Ohm Resistor | Backlight Anode |

### 5x4 Membrane Keypad Matrix (`Keypad`)

| Matrix Group | Arduino Pins | Notes |
| :--- | :--- | :--- |
| **Rows `R1`–`R5`** (top to bottom) | `10`, `9`, `8`, `7`, `6` | Digital I/O |
| **Columns `C1`–`C4`** (left to right) | `13`, `18` (`A4`), `19` (`A5`), `17` (`A3`) | Analog pins used as digital I/O |

```text
Physical Keypad Layout            Firmware Key Tokens
[ F1 ] [ F2 ] [ # ]  [ * ]        'F'  'G'  '#'  '*'
[ 1  ] [ 2  ] [ 3 ]  [ ↑ ]        '1'  '2'  '3'  'U'
[ 4  ] [ 5  ] [ 6 ]  [ ↓ ]        '4'  '5'  '6'  'D'
[ 7  ] [ 8  ] [ 9 ]  [Esc]        '7'  '8'  '9'  'E'
[ ←  ] [ 0  ] [ → ]  [Ent]        'L'  '0'  'R'  'N'
```

### Control Mapping

| Context | Key Action |
| :--- | :--- |
| **Mode Selection Menu** | `↑` / `↓` cycle modes · `Ent` or `#` confirms selection |
| **Basic & Scientific Modes** | `F1` = `+` · `F2` = `-` · `*` = multiply · `#` = divide · `←` = decimal (`.`) · `Ent` = evaluate · `Esc` = clear |
| **Unit & Currency Converters** | `↑` / `↓` cycle conversion type · `0–9` & `←` (`.`) enter value · `Ent` = convert · `Esc` = clear |
| **Math Game** | `0–9` enter answer · `Ent` = submit · `Esc` = clear input |
| **Global (Any Mode)** | Press `#` twice within `500 ms` to return to the mode menu |

---

## Mechanical Design & Physical Build

The enclosure was designed in **SolidWorks** to house the Arduino UNO R3, dual 18650 Li-ion battery holders, 16x2 LCD, 5x4 keypad, and side-mounted contrast potentiometer, then fabricated in **PLA** via 3D printing.

### SolidWorks CAD Assembly Views

| Closed Enclosure | Internal Component Layout |
| :---: | :---: |
| ![SolidWorks closed enclosure design](images/cad-enclosure-closed.jpg) | ![SolidWorks internal layout showing Arduino, 18650 cells, LCD, and potentiometer](images/cad-internal-layout.jpg) |
| **Side Cross-Section** | **Arduino & Dual 18650 Battery Bay Close-Up** |
| ![SolidWorks side section view of the enclosure](images/cad-side-section.jpg) | ![Close-up of Arduino UNO R3 and 18650 battery holders in CAD](images/cad-arduino-batteries-closeup.jpg) |

### Internal Wiring & Assembly

<div align="center">
  <img src="images/build-wiring.jpg" alt="Open 3D-printed enclosure showing Arduino UNO R3, internal wiring, LCD module, and side potentiometer" width="680" />
  <br />
  <sub><em>Internal hardware assembly inside the 3D-printed PLA enclosure showing the Arduino UNO R3, parallel LCD wiring, and side contrast potentiometer.</em></sub>
</div>

---

## Role & Contributions

This project was developed as a **team project** for the **Digital Logic Design** course at the **Egyptian Chinese University (ECU)**, Faculty of Computer & Information Systems, with **Noura Maher Elamin** as a project contributor.

**Demonstrable Engineering Scope Reflected in This Repository:**
- **Embedded Firmware Development (C++ / Arduino):** Implemented and structured the multi-mode Arduino firmware ([Logic_Calculator.ino](firmware/Logic_Calculator/Logic_Calculator.ino)) using a finite-state machine to coordinate five operational modes on an ATmega328P-based Arduino UNO R3.
- **Hardware-Software Integration:** Configured direct 4-bit parallel LCD interfacing (`LiquidCrystal`) alongside a 20-key 5x4 membrane keypad matrix (`Keypad`), repurposing analog pins `A3`–`A5` as digital I/O to fit all peripherals within the UNO's pin budget.
- **Input Conflict Resolution:** Solved hardware key-collision behavior by designing explicit, mode-contextual key handlers and a non-blocking `millis()` double-press detector (`#` within `500 ms`) for menu navigation.
- **Hardware Packaging & Documentation:** Contributed to a complete end-to-end hardware deliverable pairing the SolidWorks 3D-printed PLA enclosure with verified wiring, pin mappings, and serial debugging diagnostics.

---

## Project Structure

The repository follows the standard **Arduino IDE sketch directory convention** (`Logic_Calculator/Logic_Calculator.ino`), keeping embedded firmware and visual hardware documentation cleanly separated without unnecessary nesting:

```text
Arduino-Logic-Calculator-main/
├── firmware/
│   └── Logic_Calculator/
│       └── Logic_Calculator.ino          # Complete Arduino UNO R3 firmware (744 lines)
├── images/
│   ├── final-device.jpg                  # Assembled 3D-printed calculator
│   ├── build-wiring.jpg                  # Open-enclosure internal wiring photo
│   ├── cad-enclosure-closed.jpg          # SolidWorks closed enclosure render
│   ├── cad-internal-layout.jpg           # SolidWorks internal component placement
│   ├── cad-side-section.jpg              # SolidWorks side cross-section view
│   └── cad-arduino-batteries-closeup.jpg # SolidWorks Arduino + 18650 battery bay detail
└── README.md                             # Project documentation
```

---

## Installation & Setup

### Prerequisites
- **Arduino IDE** (v1.8.x or v2.x)
- **Arduino UNO R3** board and USB-B cable
- **External Library:** `Keypad` by Mark Stanley and Alexander Brevig (available in Arduino IDE Library Manager; `LiquidCrystal` and `<math.h>` are included with the Arduino core)

### Build & Flash Steps
1. **Clone or download** this repository to your local machine.
2. Open **Arduino IDE** and install the keypad library via **Sketch > Include Library > Manage Libraries...**, then search for and install **Keypad** (by Mark Stanley, Alexander Brevig).
3. Open [firmware/Logic_Calculator/Logic_Calculator.ino](firmware/Logic_Calculator/Logic_Calculator.ino) in Arduino IDE.
4. Wire the 16x2 LCD, 5x4 keypad, potentiometer, and 220 Ohm resistor according to the [Hardware Pin Mapping](#hardware-pin-mapping--controls) tables.
5. Select **Tools > Board > Arduino AVR Boards > Arduino Uno** and choose the active **COM / Serial Port**.
6. Click **Upload** to compile and flash the firmware to the board.
7. *(Optional)* Open **Tools > Serial Monitor** at **9600 baud** to view live keypress and expression-evaluation debug logs.

---

## Usage Instructions

1. **Power On:** Connect power (USB or dual 18650 battery pack). The LCD displays `Advanced Calc 5x4` / `Ver 3.0` for 2 seconds before opening `Select Mode:`.
2. **Select a Mode:** Press `↑` or `↓` to cycle between `1.Basic Mode`, `2.Scientific`, `3.Unit Conv`, `4.Currency`, and `5.Game`. Press `Ent` or `#` to enter the highlighted mode.
3. **Perform Calculations:** Enter numbers using `0–9` and `←` for decimals, press an operator key (`F1` for `+`, `F2` for `-`, `*` for multiply, `#` for divide), and press `Ent` to compute the result. Press `Esc` to reset.
4. **Convert Units or Currencies:** Use `↑` / `↓` to pick the conversion pair, type the input value, and press `Ent`.
5. **Play the Math Game:** Read the arithmetic prompt on row 1, enter your integer answer, and press `Ent`. You have 3 attempts per session.
6. **Switch Modes:** Press `#` twice rapidly (within `500 ms`) from any mode to return to `Select Mode:`.

---

## Known Limitations & Future Improvements

### Verified Current Limitations
- **Unreachable Power (`^`) Operator:** While `calculate()` and `evaluateExpression()` evaluate `^` using `pow()`, the `powerMode` flag in `handleScientificMode()` is never toggled to `true`, so Scientific Mode currently behaves identically to Basic Mode.
- **No Operator Precedence:** Arithmetic expressions are evaluated strictly left-to-right (e.g., `2 + 3 * 4` evaluates to `20` rather than `14`).
- **Hardcoded Exchange Rates:** Currency conversion multipliers (`USD: 30.90`, `EUR: 33.50`, `GBP: 39.20`, `SAR: 8.24` EGP) are fixed in `convertCurrency()` and require recompilation to update.
- **16-Character LCD Line Limit:** Long expressions are printed directly to row 2 without horizontal scrolling and can overflow the 16-column display.
- **Deterministic Game Seed:** `randomSeed()` is not initialized in `setup()`, so the Math Game generates the same problem sequence after each board reset.
- **No Automated Test Suite:** Firmware verification was performed manually on physical hardware and via the Arduino Serial Monitor; no automated unit tests are currently included.

### Planned Future Improvements
- Activate the `powerMode` key combination and implement proper operator-precedence parsing (Shunting-yard algorithm) alongside horizontal LCD scrolling.
- Seed the Math Game random number generator from an unconnected analog pin (`randomSeed(analogRead(A0))`).
- Explore voice-command input and accessibility enhancements for visually impaired users.
- Develop a companion mobile experience with offline currency rate updates, cloud-synced calculation history, and personalized math quizzes.

---

## Author & Contact

<div align="center">

**Noura Maher Elamin**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nouramaherelamin/)

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nouramaherelamin)

</div>

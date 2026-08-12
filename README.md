<div align="center">
  <img src="assets/iti_logo.png" alt="ITI Logo" width="150"/>

  # Digital Real-Time Clock & Time Management System
  
  **Information Technology Institute (ITI), Egypt**  
  *Embedded Systems Track • Summer Internship 2026 • AVR Level 1 Final Course Project*

  [![ATmega32](https://img.shields.io/badge/MCU-ATmega32-blue.svg)](https://www.microchip.com/en-us/product/ATmega32)
  [![DS3231](https://img.shields.io/badge/RTC-DS3231-orange.svg)](https://www.maximintegrated.com/en/products/analog/rtc/DS3231.html)
  [![Protocol](https://img.shields.io/badge/Protocol-I2C%20%7C%20TWI-green.svg)]()
  [![Language](https://img.shields.io/badge/Language-C-00599C.svg)](https://en.wikipedia.org/wiki/C_(programming_language))
</div>

## 📑 Table of Contents
- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Hardware Components](#-hardware-components)
- [Key Features](#-key-features)
- [Software Architecture](#-software-architecture)
- [User Manual & Navigation](#-user-manual--navigation)
- [Input Validation & Error Handling](#-input-validation--error-handling)
- [Development Workflow](#-development-workflow)
- [Team Members](#-team-members)

## 📖 Overview
A complete, robust embedded time management system built around the **ATmega32** microcontroller and the **DS3231** highly accurate real-time clock (RTC) module. The system provides a digital clock, calendar, configurable alarm, stopwatch, and down-counter, all accessible through an intuitive 16x2 LCD and 4x4 matrix keypad interface.

The project emphasizes non-blocking cooperative multitasking, interrupt-driven timing, and a modular software architecture (HAL/MCAL layering) for maximum efficiency and portability.

## 🏗 System Architecture
The system employs a layered software architecture and non-blocking cooperative task loops to ensure responsive UI updates and precise timekeeping.

* **RTC Module**: DS3231 maintains actual date & time (battery-backed) via Hardware I²C (TWI) at 100kHz. Time is read once every second.
* **Timing & Multitasking**: ATmega32's `Timer0` operates in CTC mode, providing a precise 1ms tick via compare-match ISR. This drives the application timing (stopwatch, countdown, UI blinking cursor) without using delay functions.
* **User Interface**: Interfacing with a 16x2 Character LCD and a 4x4 Matrix Keypad via GPIOs.

<div align="center">
  <img src="assets/proteus_simulation.png" alt="Proteus Circuit Simulation" width="800"/>
  <p><i>Proteus Circuit Simulation of the System</i></p>
</div>

## 🔌 Hardware Components
| Component | Role | Interface |
|-----------|------|-----------|
| **ATmega32** | Main Microcontroller (8MHz) | — |
| **DS3231** | Real-Time Clock | TWI / I²C (100kHz) |
| **16x2 LCD** | User Display | 4-bit parallel (PORTC) |
| **4x4 Keypad**| User Input | Matrix scan (PORTB) |
| **Buzzer** | Audio Alert / Notifications | GPIO (PD7) |
| **Pull-ups** | I²C Bus pull-up resistors | 4.7kΩ on SCL/SDA |

## ✨ Key Features

### 1. Real-Time Clock & Date Display 🕰️
* Displays current time (HH:MM:SS) and full date (DD/MM/YYYY).
* **Auto-calculated Day-of-Week** using Zeller's algorithm.
* Oscillator loss detection with auto-set fallback time.

### 2. Alarm System ⏰
* Configurable hour/minute alarm.
* One-time trigger per minute (no re-trigger).
* 3-second buzzer notification when the time matches.
* Toggle ON/OFF functionality.

### 3. Stopwatch ⏱️
* Accurate up to 99 hours.
* Start, pause, resume, and reset functionality.
* Driven by Timer0 millisecond ticks for precision.

### 4. Down Counter ⏳
* Configurable countdown timer (up to 99 hours).
* Dedicated buzzer activation (2 seconds) upon reaching zero.

## 💻 Software Architecture
The codebase is structured into strict layers, ensuring clean separation of concerns, testability, and portability:

* **Application Layer (`app/`)**: `rtc_app.c` containing logic for Menu, Clock, Alarm, Stopwatch, and Countdown.
* **HAL (Hardware Abstraction Layer) (`hal/`)**: Reusable drivers for the LCD, Keypad, DS3231, and Buzzer.
* **MCAL (Microcontroller Abstraction Layer) (`mcal/`)**: ATmega32 specific drivers for DIO (GPIO), TWI (I²C), and Timer0.
* **Libraries & Config (`lib/`)**: Centralized configuration (`config.h`), `std_types.h`, and `common_macros.h`.

**Key Embedded Techniques Applied**: State Machine Menu Navigation, Software Switch Debouncing, Hardware TWI Protocol Implementation, Timer Interrupts (CTC), and Non-blocking Cooperative Multitasking.

## 🕹️ User Manual & Navigation

### 4x4 Matrix Keypad Layout & Global Functions
| Key | Function |
|:---:|----------|
| **A** | **Cycle Modes**: Clock ➔ Alarm ➔ Stopwatch ➔ Countdown |
| **B** | Start/Pause • Toggle Alarm • Increment value (in edit mode) |
| **C** | Decrement field value (in edit mode) |
| **D** | Enter Edit / Save Changes / Stop Buzzer / Reset |
| **#** | Set Date / Edit Countdown / Next Field (in edit mode) |
| **\*** | Previous Field (in edit mode) |
| **0-9** | Direct digit entry in edit modes |

### Operating Modes
* **Clock & Date Mode**: 
  * Press **D** to enter *SET TIME* mode.
  * Press **#** to enter *SET DATE* mode.
  * *Edit Mode*: Type digits directly using **0-9** or use **B/C** to increment/decrement the active blinking field. Press **D** to save.
* **Alarm Mode**:
  * Press **B** to toggle Alarm ON/OFF.
  * Press **D** to enter *EDIT ALARM* mode or to stop an active buzzer immediately.
* **Stopwatch Mode**:
  * Press **B** to Start / Pause.
  * Press **D** to Reset to `00:00:00`.
* **Countdown Mode**:
  * Press **#** to set countdown duration.
  * Press **B** to Start / Pause.
  * Press **D** to Reset to default (`00:01:00`).

## 🛡️ Input Validation & Error Handling
The system includes robust data validation to ensure the integrity of the timekeeping:
* **Time**: Rejects hours ≥ 24, minutes ≥ 60, seconds ≥ 60.
* **Date**: Validates month range (1–12) and checks exact days per month (28/29/30/31).
* **Leap Year Awareness**: Correctly validates February 29th (Divisible by 4, except centuries unless ÷400).
* Invalid inputs (e.g., `31/02/2026` or `25:00:00`) instantly display an `"INVALID VALUE"` popup and are rejected.

## ⚙️ Development Workflow
1. **Design**: System architecture & module planning.
2. **Implementation**: Modular C code with layered drivers.
3. **Proteus Simulation**: Full circuit simulation & edge-case testing.
4. **Hardware Deployment**: Flashed to the physical ATmega32 board.
5. **Testing**: Hardware verification of all features.

## 👥 Team Members
Developed with ❤️ by:
* **Saifullah Hashem Abdulnaieem**
* **John Millad Dawoud**
* **Seif El Din Abdullah Tawfiek**

---
*This repository contains the final project for the Embedded Systems Track at the Information Technology Institute (ITI), Egypt.*

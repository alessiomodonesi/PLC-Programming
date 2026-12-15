# Siemens Simatic PLC - Industrial Automation Labs

Repository containing source code, exercises, and practical labs for programming **Siemens Simatic PLCs** developed with **TIA Portal**, as part of the Industrial Automation course (University of Padova).

---

## 📌 Table of Contents

- Completed Labs
  - [Lab 1: Block Structure and Operands](./lab1/)
  - [Lab 2: RLO Operations and Data Blocks](./lab2/)
  - [Lab 3: Analogue Signals and Function FC5](./lab3/)
  - [Lab 4: Analogue Signals and Function FC6](./lab4/)
  - [Lab 5: Indirect Addressing and Function FC7](./lab5/)
  - [Lab 6: Data Block Transfer and Function FC8](./lab6/)
  - [Lab 7: DB Exercises and Broadcast Transmission](./lab7/)
  - [Lab 8: Structured Storing and Functions FC9 / FC10](./lab8/)
  - [Lab 9: Sequence Programming and Function FC13](./lab9/)

---

## 🏢 Overview

The course provides the practical and theoretical foundations for programming and configuring Siemens Simatic series PLCs (S7-300 / S7-1200 / S7-1500). The goal is to develop structured and modular industrial control logic by managing digital and analogue signals, memory registers, data blocks, indirect addressing, and execution flow manipulation (RLO).

> 💡 **TIA Portal Simulation Tip:** When running simulations in TIA Portal, configure your project using the **CPU 313C-2 DP** (S7-300 series) to ensure full compatibility with Instruction List (STL/AWL) operations, accumulators, and pointer-based indirect addressing.

---

## 📁 Project Structure

```text
.
├── lab1/                # Blocks/operands, RLO basic operations, functions FC2–FC3
├── lab2/                # Data Blocks and class-work exercises
├── lab3/                # Analogue signal acquisition (part 1) and function FC5
├── lab4/                # Analogue signal processing (part 2), FC6, PLC layout/config files
├── lab5/                # Indirect addressing and function FC7, PLC layout
├── lab6/                # DB-to-DB transfer, instruction flow, FC8, PLC layout
├── lab7/                # DB exercises (FC5, FC6, FC10), AWL/DB sources and solutions
├── lab8/                # Structured storing, functions FC9 and FC10, PLC layouts
├── lab9/                # Sequence programming (SFC/Grafcet), FC13, exercise and layout
├── S7300-instruction_list.pdf  # S7-300 Instruction List reference
├── README.md            # Repository documentation
└── .gitignore           # Ignored TIA Portal project artifacts
```

Each `labN/` folder contains the lab handouts (PDF), the TIA Portal source archive (`src/*.zap16`), and, where applicable, exported source files (`.awl`, `.db`) and PLC configuration/layout files (`.lay`, `.plc`). The `lab7` folder also includes the exercise solutions.

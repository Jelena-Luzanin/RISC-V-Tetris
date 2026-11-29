
# RISC-V Tetris on FPGA

A custom 32-bit RISC-V processor implemented on an FPGA, designed to run a Tetris game.

## Overview

This project implements a custom RISC-V-based computer system integrating processor architecture, graphics generation, memory management, and peripheral controllers.

The system combines a custom-designed CPU with VGA graphics and input interfaces to run a complete Tetris game on FPGA hardware.

## Key Features

- Custom 32-bit RISC-V CPU
- Arithmetic Logic Unit (ALU)
- Register File
- Instruction Decoder
- Control Unit
- Program Counter (PC)
- VGA Graphics Controller
- Memory Subsystem and SDRAM Interface
- PS/2 Keyboard and Mouse Controllers
- Tetris Game Implemented in C

## Technologies

- **FPGA:** Intel/Altera Cyclone V
- **Development Environment:** Intel Quartus
- **Hardware Description:** VHDL and schematic-based design
- **Programming Language:** C

## Repository Structure

- `CPU/` – Processor architecture and components
- `GPU/` – Graphics and VGA controller
- `Memory/` – Memory subsystem
- `Components/` – Reusable hardware components
- `KbController/` – PS/2 keyboard controller
- `MouseController/` – PS/2 mouse controller
- `TetrisProgram/` – Tetris game source code

## My Contribution

My main contribution to this collaborative project was the design and implementation of the custom 32-bit RISC-V processor.

I focused on the processor's datapath and core components, including the Program Counter (PC), register file, Arithmetic Logic Unit (ALU), instruction decoder, and control logic. The processor features a custom instruction set architecture (ISA) with 16 general-purpose registers.

## Building the Project

1. Open `Tetris.qpf` in Intel Quartus.
2. Verify that all project source files and dependencies are available.
3. Run Analysis & Synthesis and compile the project.
4. Generate the FPGA programming file and load it onto the target board.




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

My main contribution to this collaborative project was the design and implementation of the custom 32-bit RISC-V processor, focusing on its core architecture and components, including the ALU, register file, instruction decoder, control unit, and program counter.

## Project Type

Collaborative university project.

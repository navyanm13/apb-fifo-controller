Design and Verification of AMBA APB Based FIFO Controller IP

Project Overview

This project focuses on the RTL design and functional verification of a FIFO (First-In First-Out) Controller IP based on the AMBA APB protocol.

The design provides reliable data buffering and communication between peripheral components using Verilog HDL.

Objectives

* Design an APB-based FIFO Controller IP.
* Implement FIFO read and write operations.
* Manage FIFO pointers and status flags.
* Verify functional behaviour through simulation.

Design Specifications

* FIFO Depth: 16 entries
* Data Width: 32 bits
* Total FIFO Capacity: 512 bits
* Interface Protocol: AMBA APB
* Hardware Description Language: Verilog HDL

Main Design Blocks

1. AMBA APB Slave Interface
2. FIFO Controller Logic
3. FIFO Memory
4. Status Register

Tools Used

* Verilog HDL
* Xilinx Vivado Design Suite

Verification

Functional verification includes:

* APB read and write transactions
* FIFO data ordering
* Pointer updates
* Reset operation
* FIFO full and empty conditions

Simulation waveforms were analysed to verify the design behaviour.

Simulation Results

The simulation results demonstrate the FIFO controller’s expected read and write operations and status behaviour.
  
Simulation and verification details are documented in this repository and the project report. Waveform image files are not included.

Applications

* System-on-Chip (SoC) design
* Embedded systems
* Communication systems
* Data buffering
* Peripheral interfaces

Future Scope

* SystemVerilog and UVM-based verification
* Parameterizable FIFO width and depth
* Asynchronous FIFO implementation
* FPGA implementation and further performance analysis

Project Status

Completed

⸻

Developed as an academic major project by ECE students at Atria Institute of Technology.

## Team Members

- Navya NM – 1AT23EC116
- Prajwal M – 1AT23EC126
- Sai Shreyas S – 1AT23EC145

**Department:** Electronics and Communication Engineering

**Institution:** Atria Institute of Technology

**Academic Year:** 2026–2027
Overall Simulation Waveform

The following waveform represents the overall simulation of the AMBA APB-Based FIFO Controller IP.

It illustrates the interaction of the APB interface and FIFO controller signals during simulation.


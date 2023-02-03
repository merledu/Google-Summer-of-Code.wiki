Welcome to the project ideas list for GSoC'23. You are allowed to choose any given project to work on with us or you can suggest your own idea as well.

We encourage you to join our [Gitter Chat Room (general)](https://gitter.im/merledu/summer-projects) to discuss ideas. 
**Please use the recommended [Proposal Format](https://github.com/merledu/Google-Summer-of-Code/wiki/GSoC-Proposal-Template) for all projects and you can see the detailed timeline [here](https://developers.google.com/open-source/gsoc/timeline)**.

## Our active projects
1. [OpenTCAM](https://github.com/merledu/OpenTCAM): An open-source Ternary Content Addressable Memory (TCAM) compiler. 
2. [NucleusRV](https://github.com/merledu/nucleusrv): A 32-bit 5 staged pipelined risc-v core designed in CHISEL. 
3. [Azadi-SoC](https://github.com/merledu/azadi-soc):  Azadi (Freedom) is a 32-bit RISC-V CPU based System on Chip. 

# Project 1 - OpenTCAM - SRAM-based TCAM compiler

**Difficulty:** Hard

**Designation**: 350 hours (large)

**Required Skills & Tools:** Python, Verilog, OpenRam Compiler, Verilator.

**Mentors:** [Ali Ahmed](https://github.com/aliahmedphd), [Sajjad Ahmed](https://github.com/sajjadahmed677)

**Chat Channel:** [Join Gitter Channel](https://gitter.im/merledu/OpenTCAM)

## Overview: 
### OpenTCAM:
[OpenTCAM](https://github.com/merledu/OpenTCAM) is an open-source Python framework that can be used to create the design (RTL) and layouts (GDS-II) of a customizable SRAM-based TCAM memory to use in FPGA and ASIC designs. Currently, the compilers are using SRAMs generated from OpenRAM Compiler, but the idea is to make a generalized compiler for any SRAM-based TCAM. The idea is to utilize 36KB BRAM blocks of FPGAs and OpenRAM generated 1Kb SRAM blocks (using sky130 nm PDKs) for ASIC to mimic any size of TCAM.

The classical TCAM is really expensive, acquires a large area(16T cell) and has high power consumption, and is not openly available. Unlike SRAM which is cheap, power efficiency requires less area(6T cell) and has a mass production ratio.

OpenTCAM RTL-Gen is the extension of a broader TCAM compiler developed in GSoC’22. Which has TCAM to SRAM table mapping facility, but RTL generation support is very limited. This project is all about adding a wide range of configurable RTL generation to the existing compiler.

### Table Mapping:

![image](https://user-images.githubusercontent.com/36025181/216569819-ddf41ee1-a3a2-4815-b2e7-08045e879ed0.png)
![image](https://user-images.githubusercontent.com/36025181/216570745-fb185c94-c984-4bda-bf72-fef62e17b36f.png)

### Block Diagram:
![image](https://user-images.githubusercontent.com/36025181/216571295-d199ea7b-ed31-4a90-80a0-3e5e7a163b46.png)

**Expected Outcomes:** 
* Python-based TCAM compiler which can generate SystemVerilog RTL with different configurations of TCAM blocks for Single cycle search.
* Support for pipelined TCAM structure for multicycle search operations.

**Reference:** Ali Ahmed, Kyungbae Park. “Resource-Efficient SRAM-Based Ternary Content Addressable Memory”, IEEE Transactions on Very Large Scale Integration (VLSI) Systems ( Volume: 25, Issue: 4, April 2017)

## More projects will be added soon

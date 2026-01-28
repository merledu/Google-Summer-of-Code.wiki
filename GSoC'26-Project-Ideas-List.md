Welcome to the project ideas list for GSoC'26. You are allowed to choose any given project to work on with us or you can suggest your own idea as well.

We encourage you to join our [Discord Server (gsoc-2026)](https://discord.gg/CyZuteYY) to discuss ideas. Please use the recommended [Proposal Format](https://github.com/merledu/Google-Summer-of-Code/wiki/GSoC-Proposal-Template) for all projects and you can see the detailed timeline [here](https://developers.google.com/open-source/gsoc/timeline).


# Project 01: Vaquita Vector Coprocessor Integration w/ NucleusRV

**Difficulty:** Hard  

**Designation:** 350 hours (large)  

**Required Skills:** RISC-V ISA, Chisel, Computer Architecture, Vector Processing, RISC-V Vector Extension Fundamentals  

**Mentors:** [Farhan Ahmed Karim](mailto:faahmed@uit.edu)

**Chat Channel:** [Join  Channel](https://discord.gg/FB87PZmc)

## Overview:

This project aims to expand the capabilities of the [NucleusRV](https://github.com/merledu/nucleusrv) core by attaching the [RISC-V Vector Extension (RVV v1.0)](https://github.com/riscv/riscv-v-spec/releases/tag/v1.0) based [Vaquita coprocessor](https://github.com/merledu/vaquita), with a focus on completing the remaining unimplemented vector instructions in the existing vector execution framework. While core vector functionality already exists, several vector instruction classes remain unimplemented. The goal of this project is to bridge that gap and move the vector implementation closer to full RVV v1.0 compliance.
The project will primarily target:
1. Remaining vector integer instructions.
2. Vector M (multiplication) instructions.

The selected candidate will be expected to collaborate closely with the project maintainers to analyze the RVV specification, implement remaining integer and M-class vector instructions in RTL using Chisel. Emphasis will be placed on correctness, compliance with the RVV v1.0 standard, and seamless integration with the existing vector pipeline and control logic within the NucleusRV ecosystem to improve performance for vector-intensive computations.

## Expected Outcomes:
* Identification and classification of remaining RVV vector instructions to be implemented.
* RTL implementation of remaining vector integer instructions and full vector M instructions following the RVV v1.0 specification.
* Integration and functional testing within the existing vector execution framework.
* Complete documentation of the design and implementation.


# Project 02: NucleusRV MMU

**Difficulty:** Hard  

**Designation:** 350 hours (large)

**Required Skills:** CHISEL, Design verification, Knowledge on operating systems, computer architecture and organization.

**Mentors:** [Shayan Hassan Baig](mailto:talhaahmedashraf@gmail.com)

**Chat Channel:** [Join  Channel](https://discord.gg/uXZFsf2A)
5h4.0w0@gmail.com
## Overview:

A Memory Management Unit (MMU) is a hardware component within a processor that handles memory access operations between the CPU and physical memory. The MMU performs tasks like virtual address to physical address translation, illegal memory access protection and page table management.

NucleusRV is a RV32 RISC-V core generator written in Constructing Hardware In Scala Embedded Language (CHISEL). It currently supports the I, M, A and F extension. It is a component of a bigger project called “SoC Now”, which is an SoC Generator.

Work is underway to make NucleusRV an application class processor. One such effort is designing and integrating an MMU in NucleusRV.

## Expected Outcomes:
Following are the goals of the project.
* Designing the microarchitecture of the MMU.
* Designing the interface of the MMU module.
* Integration of the designed MMU in NucleusRV.
* Parameterization of NucleusRV to include the MMU in the generated core.
* Verifying the design of the MMU.


# Project 03: Quad SPI Flash Integration in Jigsaw

**Difficulty:** Hard  

**Designation:** 350 hours (large)  

**Required Skills:** 

**Mentors:** [Talha Ahmed](mailto:talhaahmedashraf@gmail.com)

**Chat Channel:** [Join  Channel](https://discord.gg/KE2Wk8UY)

## Overview:

Jigsaw is a platform containing useful peripherals implemented in Constructing Hardware In Scala Embedded Language (CHISEL) that can be attached together to complete an SoC. It provides the designers with pre-made useful peripherals + other IP blocks that provides re-usability and agile development of System On Chips. Jigsaw currently supports the UART and GPIO peripherals. It is a component of the bigger project called “SoC Now”, which is an SoC generator.

This project aims to include a Quad SPI Flash peripheral in Jigsaw to increase the available peripheral list.

## Expected Outcomes:
Following are the goals of the project.
* Implementing the Quad SPI protocol in CHISEL.
* Unit testing the implemented Quad SPI design.
* Verifying the use of the implemented Quad SPI Flash with an existing RISC-V core.


# Project 04: Sparse Matrix

**Difficulty:** Hard  

**Designation:** 350 hours (large)  

**Required Skills:** 

**Mentors:** [Talha Ahmed](mailto:talhaahmedashraf@gmail.com)

**Chat Channel:** [Join  Channel](https://discord.gg/2qvun3Wf)

## Overview:

Open-source RISC-V Vector accelerated sparse linear algebra library.

## Expected Outcomes:

Welcome to the project ideas list for GSoC'26. You are allowed to choose any given project to work on with us or you can suggest your own idea as well.

We encourage you to join our [Discord Server (gsoc-2026)]() to discuss ideas. Please use the recommended [Proposal Format](https://github.com/merledu/Google-Summer-of-Code/wiki/GSoC-Proposal-Template) for all projects and you can see the detailed timeline [here](https://developers.google.com/open-source/gsoc/timeline).


# Project 01: Vaquita Vector Coprocessor

**Difficulty:** Hard  

**Designation:** 350 hours (large)  

**Required Skills:** RISC-V ISA, Chisel, Computer Architecture, Vector Processing, RISC-V Vector Extension Fundamentals  

**Mentors:** [Farhan Ahmed Karim](mailto:faahmed@uit.edu)

**Chat Channel:** [Join  Channel]()

## Overview:

This project aims to expand the capabilities of the [NucleusRV](https://github.com/merledu/nucleusrv) core by attaching the [RISC-V Vector Extension (RVV v1.0)](https://github.com/riscv/riscv-v-spec/releases/tag/v1.0) in the form of a coprocessor, with a focus on completing the remaining unimplemented vector instructions in the existing vector execution framework. While core vector functionality already exists, several vector instruction classes remain unimplemented. The goal of this project is to bridge that gap and move the vector implementation closer to full RVV v1.0 compliance.
The project will primarily target:
1. Remaining vector integer instructions.
2. Vector M (multiplication) instructions.

The selected candidate will be expected to collaborate closely with the project maintainers to analyze the RVV specification, implement remaining integer and M-class vector instructions in RTL using Chisel. Emphasis will be placed on correctness, compliance with the RVV v1.0 standard, and seamless integration with the existing vector pipeline and control logic within the NucleusRV ecosystem to improve performance for vector-intensive computations.

## Expected Outcomes:
* Identification and classification of remaining RVV vector instructions to be implemented.
* RTL implementation of remaining vector integer instructions and full vector M instructions following the RVV v1.0 specification.
* Integration and functional testing within the existing vector execution framework.
* Complete documentation of the design and implementation.
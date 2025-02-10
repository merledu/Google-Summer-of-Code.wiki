Welcome to the project ideas list for GSoC'25. You are allowed to choose any given project to work on with us or you can suggest your own idea as well.

We encourage you to join our [Gitter Chat Room (general)](https://matrix.to/#/#merledu_community:gitter.im) to discuss ideas. Please use the recommended [Proposal Format](https://github.com/merledu/Google-Summer-of-Code/wiki/GSoC-Proposal-Template) for all projects and you can see the detailed timeline [here](https://developers.google.com/open-source/gsoc/timeline).


# Project 01: Integrating TCAM IP into Chipyard via MMIO and RoCC Interfaces

**Difficulty:** Medium/Hard

**Designation**: 175 hours (medium) / 50 hours (large)

**Required Skills & Tools:** CHISEL, Verilog, C/C++.

**Mentors:** [Shahzaib Kashif](mailto:shahzaibceo@gmail.com), [Dr. Ali Ahmed](mailto:aahmed@uitu.edu.pk)

**Chat Channel:** posting soon

## Overview:
This project aims to integrate a Ternary Content Addressable Memory (TCAM) IP with our forked version of Chipyard as both a Memory-Mapped I/O (MMIO) peripheral and a RoCC (Rocket Custom Coprocessor) accelerator. The TCAM is a high-speed search memory that enables efficient lookup operations, making it useful for applications such as networking, security, and database acceleration.

The key objectives of this project are:

1. **MMIO Integration:** Attach the TCAM IP as an MMIO device within the Chipyard SoC. This will allow the core to communicate with the TCAM using standard memory operations.
2. **RoCC Integration:** Implement the TCAM as a RoCC accelerator, leveraging the Rocket Core’s RoCC interface for direct communication with the processor.
3. **Software Interface:** Develop a user-space software library or API that enables applications to interact with the TCAM seamlessly. This should include functions for writing, reading, and searching within the TCAM.
4. **Testing & Verification:** Validate the correctness and performance of the integration by writing test programs that run on the generated SoC containing (Core + TCAM as MMIO) and (Core + TCAM as RoCC).

## Expected Outcomes:

- A fully integrated TCAM IP with Chipyard, accessible via both MMIO and RoCC.
- A software library that provides an easy-to-use interface for interacting with TCAM.
- Test programs that demonstrate TCAM functionality on the generated SoC.
- Documentation to help future contributors extend or modify the TCAM integration.

### Skills Required:

- Familiarity with RISC-V and Chipyard framework.
- Experience with Chisel/Verilog for hardware design.
- Knowledge of SoC integration, MMIO, and RoCC interfaces.
- Proficiency in C/C++ for writing the software interface.


...
Welcome to the project ideas list for GSoC'23. You are allowed to choose any given project to work on with us or you can suggest your own idea as well.

We encourage you to join our [Gitter Chat Room (general)](https://gitter.im/merledu/summer-projects) to discuss ideas. 
**Please use the recommended [Proposal Format](https://github.com/merledu/Google-Summer-of-Code/wiki/GSoC-Proposal-Template) for all projects and you can see the detailed timeline [here](https://developers.google.com/open-source/gsoc/timeline)**.

## Our ongoing projects
1. [OpenTCAM](https://github.com/merledu/OpenTCAM): An open-source Ternary Content Addressable Memory (TCAM) compiler. 
2. [NucleusRV](https://github.com/merledu/nucleusrv): A 32-bit 5 staged pipelined risc-v core designed in CHISEL. 
3. [Azadi-SoC](https://github.com/merledu/azadi-soc):  Azadi (Freedom) is a 32-bit RISC-V CPU based System on Chip. 

## Projects will be announced soon
<!--
# Project 1 - Integration of Compressed (C) extension in NucleusRV Core

**Difficulty:** Medium

**Designation**: 175 hours (medium)

**Required Skills:** CHISEL, Scala, RISC-V ISA, Compressed ISA of RISC-V.

**Mentors:** [Sajjad Ahmed](https://github.com/sajjadahmed677), [Usman Zain](https://github.com/usmnzain)

**Chat channel:** [Join gitter channel](https://gitter.im/merledu/nucleusrv)

## Overview: 
### NucleusRV Core:
[NucleusRV](https://github.com/merledu/nucleusrv) is the RISC-V-based Core that currently supports I and M extensions. It is used along with the SoC-Now SoC Generator that accepts parameters and generates an entire SoC comprising of a Core with selective extensions, devices that are selected via parameters, and a Bus Interconnect that is used as the communication medium between the Core and the Devices, which is also selected by means of parameters.

Adding the support of Compressed (C) extension in NucleusRV Core would enable RISC-V to reach even more use cases on the deeply embedded side. This way the SoC-Now generator’s scope will also expand so that now the parameter to include the C extension in the Core will become available. Henceforth increasing the value of the Generator and the Core standalone itself.
The SoC-Now generator furthermore uses two Frameworks Caravan and Jigsaw, for connecting Buses and Devices respectively in any CHISEL Design/IP

### Compressed (C) Extension:
RISC-V ISA contains an extension for compressed instructions, which means instructions that can be executed using only half of the resources. The basic 32-bit instruction is compressed to support only 16-bit space. Henceforth reducing the resource consumption to half and increasing the throughput of the core to double (means instead of 1 32-bit instruction, the core can now execute two 16-bit instructions at one time because only the instruction is being compressed, the core stays put to support the 32-bits). Not all instructions can be allowed to be compressed, but most instructions do get compressed but on certain conditions. The hardware of the core shall be designed in such a way that it can read if an instruction coming into the core from the instruction memory is either a full 32-bit instruction of two 16-bit compressed instructions and then perform their operations according to their desired specs defined and standardized by the RISC-V.

**Expected Outcomes:** 
* Implement 23 instructions of RISC-V Compressed ISA in CHISEL.
* Integrate implemented design with NucleusRV Core.
* Pass all compliance tests for verification.
* Document the project.
-->

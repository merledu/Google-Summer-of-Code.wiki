Welcome to the project ideas list for GSoC'22. You are allowed to choose any given project to work with us or you can suggest your own idea as well.

We encourage you to join our [Gitter Chat Room (general)](https://gitter.im/merledu/summer-projects) to discuss ideas.

# Project 1 - Integrate CAN bus controller with Azadi-SoC

**Difficulty:** Medium

**Required Skillset:** SystemVerilog / Verilog, Verilator, Understanding of basic Bus protocol.

## Overview:
### CAN
CAN stands for "Controller Area Network". It is a serial bus protocol used in a network where data has to travel long distance. eg. cars, planes, drones, bikes, etc. It has a special ability to avoid collision between the data packets. It is a carrier-sense, multiple-access protocol with collision detection and arbitration on message priority (CSMA/CD+AMP). CSMA means that each node on a bus must wait for a prescribed period of inactivity before attempting to send a message. It works on the broadcast transmission protocol.  
For further info, check this [doc](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjsy5rL0_z1AhWpxYUKHcigCkwQFnoECAoQAw&url=https%3A%2F%2Fwww.ti.com%2Flit%2Fan%2Fsloa101b%2Fsloa101b.pdf&usg=AOvVaw1zhtudJjyLpvVQZjSReLhR).

### Azadi-SoC
[Azadi-SoC](https://github.com/merledu/azadi-new) is a low-end embedded class System on Chip. It integrates extended version of RISC-V based core. i.e. [lowrisc/ibex](https://www.github.com/lowrisc/ibex.git) and few peripherals using tilelink bus protocol. We want the support of CAN bus controller in our SoC as a Memory Map I/O (MMIO). 

### What to do?
* Integrate CAN bus controller with SoC.  
* Student can use the available opensource IP of CAN bus controller. (if any)
* Complete the testing of the interface and IP after integration.

**Mentors:** [Zeeshan Rafique](https://github.com/zeeshanrafique23), [Sajjad Ahmed](https://github.com/sajjadahmed677)

**Chat channel:** [Join gitter channel](https://gitter.im/merledu/azadi-new)

# Project 2 - Add FuseSoC support at SoC level for Azadi-SoC and Rebase ibex core with latest commit

**Difficulty:** Easy

**Required Skillset:** SystemVerilog / Verilog, Verilator, YAML, Python.

## Overview:
The Azadi-SoC is an opensource System on Chip which uses Ibex as a CPU. We have integrated a Floating Point Unit (FPU) with the older version of ibex which needs to be rebase with the latest commit. Also, the azadi-soc uses [FuseSoC](https://github.com/olofk/fusesoc) to manage file. The SoC supports FuseSoC on core/CPU level but need to be added at SoC level.

This project is intended to:  
1. Rebase ibex core with the latest commit hash.
2. Add support for FuseSoC at SoC level.

### Azadi-SoC
[Azadi-SoC](https://github.com/merledu/azadi-new) is a low-end embedded class System on Chip. It integrates extended version of RISC-V based core. i.e. [lowrisc/ibex](https://www.github.com/lowrisc/ibex.git) and few peripherals using tilelink bus protocol. We want the support of CAN bus controller in our SoC as a Memory Map I/O (MMIO). 


**Mentors:** [Zain Rizwan Khan](https://github.com/zainrizwankhan), [Zeeshan Rafique](https://github.com/zeeshanrafique23)

**Chat channel:** [Join gitter channel](https://gitter.im/merledu/azadi-new)

# Project 3 - Verification of SRAM based TCAM IP

**Difficulty:** Hard

**Required Skillset:** Python, EDA tools, Verilog.

## Overview:
Build a verification environment for SRAM-based TCAM IP to test the behavior of the design. The project includes
1. Building a reference environment of a TCAM.
2. Comparator logic to compare the results from the reference model and the TCAM IP after a specific search query is stimulated to both the reference model and design under test.

### TCAM
TCAM (ternary content-addressable memory) is a specialized type of high-speed memory that searches its entire contents in a single clock cycle. The term “ternary” refers to the memory's ability to store and query data using three different inputs: 0, 1 and X.

**Outcome:** Build a python based verification environment for TCAM IP.


**Mentors:** [Auringzaib Sabir](https://github.com/AuringzaibSabir), [Ali Ahmed](https://github.com/aliahmedphd)


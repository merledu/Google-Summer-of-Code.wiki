Welcome to the project ideas list for GSoC'24. You are allowed to choose any given project to work on with us or you can suggest your own idea as well.

We encourage you to join our [Gitter Chat Room (general)](https://matrix.to/#/#merledu_community:gitter.im) to discuss ideas. Please use the recommended [Proposal Format](https://github.com/merledu/Google-Summer-of-Code/wiki/GSoC-Proposal-Template) for all projects and you can see the detailed timeline [here](https://developers.google.com/open-source/gsoc/timeline).


# Project 1: Quad-SPI Flash Controller for Azadi-SoC

**Difficulty:** Medium

**Designation**: 175 hours (medium)

**Required Skills & Tools:** SystemVerilog, SPI and QSPI protocol, Memory interfacing, Verilator.

**Mentors:** [Sajjad Ahmed](mailto:sahmed@uit.edu), [Zeeshan Rafique](mailto:zrafique@uit.edu)

**Chat Channel:** [Join Azadi-SoC Gitter Channel](https://matrix.to/#/#merledu_azadi-new:gitter.im)

## Overview:
Flash memories are widely used as off-chip storage for embedded processors. For an embedded processor to interact with different flash memory devices requires a well-structured flash memory controller which can communicate with the flash memory of different vendors. 
The project is aimed at designing a [quad-spi ](https://www.analog.com/en/analog-dialogue/articles/introduction-to-spi-interface.html)flash memory controller for Azadi SoC (a 32bit SoC based on RISC-V ISA). The controller should have flexible configuration support to target various flash devices e.g, [micron](https://www.micron.com/-/media/client/global/documents/products/data-sheet/nor-flash/serial-nor/n25q/n25q_128mb_3v_65nm.pdf), [spansion](https://www.infineon.com/dgdl/Infineon-S25FL512S_512_Mb_(64_MB)_3.0_V_SPI_Flash_Memory-DataSheet-v20_00-EN.pdf?fileId=8ac78c8c7d0d8da4017d0ed046ae4b53) and [winbond](https://www.winbond.com/hq/support/documentation/levelOne.jsp?__locale=en&DocNo=DA00-W25Q256JV).

## Block diagram:
![image](https://user-images.githubusercontent.com/36025181/217295360-eccd00c3-79d9-493b-bc41-7062a7b18bd0.png)

**Expected Outcomes:** 
* Single and Quad SPI interface modes.
* All Four operating modes (00, 01, 10, 11) of CPOL and CPHA.
* Flexible configuration support for targeting different flash memories.
* Documentation of the work done
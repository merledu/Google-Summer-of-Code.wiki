Welcome to the project ideas list for GSoC'26. You are allowed to choose any given project to work on with us or you can suggest your own idea as well.

We encourage you to join our [Discord Server (gsoc-2026)](https://discord.gg/CyZuteYY) to discuss ideas. Please use the recommended [Proposal Format](https://github.com/merledu/Google-Summer-of-Code/wiki/GSoC-Proposal-Template) for all projects and you can see the detailed timeline [here](https://developers.google.com/open-source/gsoc/timeline).


# Project 01: SatuRAG

**Difficulty:** Hard  

**Designation:** 350 hours (large)

**Required Skills:** Natural Language Processing (NLP), Retrieval Augmented Generation (RAG), Generative Artificial Intelligence (Gen AI).

**Mentors:** [Farhan Ahmed Karim](mailto:faahmed@uit.edu)

**Chat Channel:** [Join  Channel]()

## Overview:

Open weight and open source Large Language Models (LLMs) have limited context length which hinder the operations of Retrieval Augmented Generation (RAG) systems dealing with large documents with interrelated information throughout.

This project aims to build an information retrieval pipeline in order to supplement RAG systems to maximize key data extraction in limited context length.

## Expected Outcomes:
Following are the goals of the project.
* Implementing an efficient algorithm for maximized data extraction.
* Create an information retrieval pipeline with an open weight/open source LLM and the implemented algorithm.
* Validate the output of the pipeline.


# Project 02: Multimodal Hallucination Mitigation Pipeline for AI4Org

**Difficulty:** Hard  

**Designation:** 350 hours (large)

**Required Skills:** Python, PyTorch, Transformers, Vision-Language Models, RAG systems, Reinforcement Learning.

**Mentors:** [Shayan Hassan Baig](mailto:talhaahmedashraf@gmail.com)

**Chat Channel:** [Join  Channel]()

## Overview:

This project aims to extend [AI4ORG](https://github.com/merledu/ai4org) current text-based hallucination mitigation framework into a multimodal system capable of handling text, images, diagrams, and mixed-document content. The goal is to ensure that model outputs are grounded in both textual and visual evidence, reducing hallucinations in high-stakes domains like policy compliance, banking regulations, and technical manuals.

The project will primarily target:
* Multimodal retrieval combining text and visual evidence.
* Vision-language generation for evidence-grounded responses.
* Cross-modal discriminators for factuality, style, and visual consistency.
* Reinforcement learning to reward evidence alignment and penalize hallucinations.

## Expected Outcomes:
Following are the goals of the project.
* Multimodal RAG pipeline supporting text and image/document retrieval.
* Integration of a vision-language generator (e.g., LLaVA/BLIP-style).
* Cross-model discriminator framework for hallucination detection.
* Reinforcement learning loop for multimodal grounding.
* Extended dataset generation pipeline for image-QA pairs.
* Enhanced desktop app with visual reasoning support.
* Evaluation benchmarks for multimodal hallucination mitigation.
* Complete documentation and reproducible experiments.


# Project 03: Vaquita Vector Coprocessor Integration w/ NucleusRV for ML Workloads

**Difficulty:** Hard  

**Designation:** 350 hours (large)  

**Required Skills:** RISC-V ISA, Chisel, Computer Architecture, Vector Processing, RISC-V Vector Extension Fundamentals, Basic ML Workloads.

**Mentors:** [Farhan Ahmed Karim](mailto:faahmed@uit.edu)

**Chat Channel:** [Join  Channel](https://discord.gg/FB87PZmc)

## Overview:

This project aims to expand the capabilities of the [NucleusRV](https://github.com/merledu/nucleusrv) core by attaching the [RISC-V Vector Extension (RVV v1.0)](https://github.com/riscv/riscv-v-spec/releases/tag/v1.0) based [Vaquita coprocessor](https://github.com/merledu/vaquita), with a focus on completing the remaining unimplemented vector instructions in the existing vector execution framework. While core vector functionality already exists, several vector instruction classes remain unimplemented. The goal of this project is to bridge that gap and move the vector implementation closer to full RVV v1.0 compliance.

Beyond hardware integration, the project will demonstrate the practical utility of the vector unit by executing machine learning–oriented workloads on top of the implemented vector pipeline. These workloads will be derived and compiled using the RVSparse project, leveraging its sparse linear algebra library to evaluate vector acceleration for ML-relevant computations.

The project will primarily target:
1. Remaining vector integer instructions.
2. Vector M (multiplication) instructions.
3. Execution of ML workloads using RVSparse-based kernels on the Vaquita vector unit

The selected candidate will be expected to collaborate closely with the project maintainers to analyze the RVV specification, implement remaining integer and M-class vector instructions in RTL using Chisel, and validate the design through real ML workloads. Emphasis will be placed on correctness, compliance with the RVV v1.0 standard, and seamless integration with the existing vector pipeline, control logic within the NucleusRV ecosystem to improve performance for vector-intensive computations, and demonstrating performance gains for vectorized ML computations.

## Expected Outcomes:
* Identification and classification of remaining RVV vector instructions to be implemented.
* RTL implementation of remaining vector integer instructions and full vector M instructions following the RVV v1.0 specification.
* Integration and functional testing within the existing vector execution framework.
* Execution and validation of ML workloads compiled using the RVSparse library
* Complete documentation of the design and implementation.


# Project 04: SPRV: Open-source RISC-V Vector Accelerated Sparse Linear Algebra Library.

**Difficulty:** Hard  

**Designation:** 350 hours (large)  

**Required Skills:** C/C++, Sparse MatMul Algorithms(Row-wise Inner Product), RISC-V Architecture.

**Mentors:** [Talha Ahmed](mailto:tahmed@uitu.edu.pk)

**Chat Channel:** [Join  Channel](https://discord.gg/2qvun3Wf)

## Overview:

This project focuses on building an open-source RISC-V Vector (RVV)–accelerated sparse linear algebra library, targeting sparse–sparse matrix multiplication (SpMM), a fundamental primitive in modern AI/ML workloads such as graph neural networks, recommendation systems, and efficient inference. While RISC-V is rapidly emerging as a secure and open computing platform, it currently lacks mature sparse computation libraries comparable to those available on proprietary architectures. 

The mentee will implement reference scalar kernels and develop RVV-optimized implementations, with emphasis on memory-efficient representations, vectorization of irregular workloads, and performance benchmarking on RISC-V platforms. The resulting library will provide a foundational building block for AI frameworks and graph analytics on open hardware, strengthening the RISC-V software ecosystem while enabling efficient and transparent ML computation.

## Expected Outcomes:
* A clean, documented open-source library.
* CSR sparse matrix representation.
* Sparse–sparse matrix multiplication (CSR × CSR → CSR)
* Scalar reference implementation for correctness.
* Benchmarking tools to evaluate performance on RISC-V platforms.
* RVV-optimized kernels for SpMM.


# Project 05: NucleusRV MMU

**Difficulty:** Hard  

**Designation:** 350 hours (large)

**Required Skills:** CHISEL, Design verification, Knowledge on operating systems, computer architecture and organization.

**Mentors:** [Shayan Hassan Baig](mailto:talhaahmedashraf@gmail.com)

**Chat Channel:** [Join  Channel](https://discord.gg/uXZFsf2A)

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


# Project 06: Quad SPI Flash Integration in Jigsaw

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
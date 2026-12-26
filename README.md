# Awesome AUTOSAR Classic Platform

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Links](https://github.com/jfdeverge/awesome-autosar-classic/actions/workflows/links.yml/badge.svg)](https://github.com/jfdeverge/awesome-autosar-classic/actions/workflows/links.yml)
[![License: CC0 1.0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

> A curated list of awesome AUTOSAR Classic Platform frameworks, libraries, resources, and shiny things. Inspired by the awesome list thing; see [Related Awesome Lists](#-related-awesome-lists).

[AUTOSAR](https://www.autosar.org/) (AUTomotive Open System ARchitecture) is a worldwide development partnership of vehicle manufacturers, suppliers, and software/tool vendors. The **Classic Platform (CP)** is the statically configured, safety-oriented software architecture that runs directly on microcontrollers: application Software Components (SWCs) on top of a Runtime Environment (RTE), a layered Basic Software (BSW) stack, and a real-time OS derived from OSEK/VDX.

This list focuses on **AUTOSAR Classic**: BSW stacks, RTE/OS implementations, ARXML tooling, diagnostics and bus stacks, virtual ECUs, verification, and the surrounding literature. Adaptive Platform material is referenced only where it is a gateway to Classic work.

## Contents

| Platform and software | Tools and practice |
| --- | --- |
| [📜 Standards and Specifications](#-standards-and-specifications) | [🩺 Diagnostics (UDS, DoIP, ODX)](#-diagnostics-uds-doip-odx) |
| [🧱 Open-Source Classic Platform and BSW](#-open-source-classic-platform-and-bsw) | [🚌 Bus and Network Stacks](#-bus-and-network-stacks) |
| [⏱ Open-Source OSEK / AUTOSAR OS Kernels](#-open-source-osek--autosar-os-kernels) | [🔌 CAN / LIN / FlexRay Tooling](#-can--lin--flexray-tooling) |
| [🔧 ARXML and Model Tooling](#-arxml-and-model-tooling) | [🖥 Simulation and Virtual ECUs](#-simulation-and-virtual-ecus) |
| [🦀 Rust Ecosystem](#-rust-ecosystem) | [🧪 Testing and Verification](#-testing-and-verification) |
| [🔐 Cryptography, SecOC, and Secure Boot](#-cryptography-secoc-and-secure-boot) | [🔎 Static Analysis and Coding Standards](#-static-analysis-and-coding-standards) |
| [🛠 Compilers, Debuggers, and Toolchains](#-compilers-debuggers-and-toolchains) | [🏢 Commercial Tools and Suppliers](#-commercial-tools-and-suppliers) |
| [📚 Books](#-books) | [🎥 Learning Resources and Videos](#-learning-resources-and-videos) |
| [🎓 Courses and Training](#-courses-and-training) | [🎙 Blogs, Podcasts, and Videos](#-blogs-podcasts-and-videos) |
| [💬 Community](#-community) | [🧭 Related Awesome Lists](#-related-awesome-lists) |
| [🤝 Contributing](#-contributing) | [📄 License](#-license) |

## 📜 Standards and Specifications

- [AUTOSAR Classic Platform](https://www.autosar.org/standards/classic-platform/) - Official description of the CP layered architecture (application, RTE, BSW) and release pointers.
- [AUTOSAR Standards Portal](https://www.autosar.org/standards/) - Entry point for all released documents, including CP SWS and EXP files.
- [Classic Platform Release Overview (R26-11)](https://www.autosar.org/fileadmin/standards/R26-11/CP/AUTOSAR_CP_TR_ReleaseOverview.pdf) - Release notes listing modules and changes for the current CP release.
- [Release R25-11 announcement](https://www.autosar.org/news-events/detail/release-r25-11-is-now-available) - Announcement and download pointers for the previous CP release.
- [Artop — AUTOSAR Tool Platform](https://www.autosar.org/working-groups/cross-standard/artop) - Community implementation of the AUTOSAR metamodel used by many commercial authoring tools.
- [ISO 26262-1:2018](https://www.iso.org/standard/68383.html) - Road vehicles — Functional safety; the standard CP projects are engineered against.
- [ISO/SAE 21434:2021](https://www.iso.org/standard/70918.html) - Road vehicles — Cybersecurity engineering.
- [ISO 24089:2023](https://www.iso.org/standard/77796.html) - Road vehicles — Software update engineering (flashing/OTA process requirements).
- [ISO 14229-1:2026](https://www.iso.org/standard/87962.html) - Unified Diagnostic Services (UDS) application layer, the reference for Dcm/Dem.
- [ISO 15765-2:2024](https://www.iso.org/standard/84211.html) - DoCAN transport protocol (ISO-TP), the basis of CanTp.
- [ISO 13400-2:2025](https://www.iso.org/standard/87961.html) - Diagnostic communication over IP (DoIP), the basis of DoIP.
- [ISO 11898-1:2024](https://www.iso.org/standard/86384.html) - CAN data link layer and physical coding sublayer.
- [ISO 17987-1:2025](https://www.iso.org/standard/85125.html) - Local Interconnect Network (LIN) general information and use cases.
- [MISRA C](https://misra.org.uk/misra-c/) - Coding guidelines required or recommended by most OEMs for CP C code.
- [MISRA Compliance](https://misra.org.uk/compliance/) - How to claim and document MISRA compliance in a project.
- [ASAM standards](https://www.asam.net/standards/) - MCD-2 MC (A2L), MDF, and related exchange formats used for calibration and measurement.
- [CERT C Secure Coding Standard](https://cmu-sei.github.io/secure-coding-standards/) - Rule set frequently mapped alongside MISRA for security-relevant modules.
- [LIN specification overview](https://lin-cia.org/standards) - LIN consortium standards page for the underlying LIN protocol.

## 🧱 Open-Source Classic Platform and BSW

- [openAUTOSAR classic-platform](https://github.com/openAUTOSAR/classic-platform) - Fork of Arctic Core: an open-source AUTOSAR 3.1 CP implementation (GPL-2.0). Best-known free starting point for the whole stack.
- [Arctic Core (arccore)](https://github.com/inniyah/arccore) - Historical mirror of Arctic Core, the open-source AUTOSAR embedded platform from which several forks derive.
- [AS (autoas/as)](https://github.com/autoas/as) - Actively developed open-source AUTOSAR 4.4 BSW, MCU ports, and PC tooling, with a commercial-license requirement for production use.
- [Eclipse OpenBSW](https://github.com/eclipse-openbsw/openbsw) - Code-first C++ basic software platform for automotive microcontrollers; works standalone and with AUTOSAR add-ons (RTE, ARXML, diagnostics). Apache-2.0.
- [AUTRA](https://github.com/g1331/autra) - Early-stage Classic AUTOSAR R24-11 base software stack (38 BSW/MCAL modules plus RTE) with a Rust visual configurator and headless CLI, DBC/LDF/ARXML round-tripping, E2E and UDS support, and a deterministic virtual ECU that runs the generated C99 stack on a preemptive FreeRTOS SC1 kernel for host SIL. Apache-2.0; young project, no production track record yet.
- [Ain Shams Communication Stack](https://github.com/asusar/communication-stack) - University open-source implementation of the AUTOSAR COM stack (Apache-2.0, archived reference code).
- [Autosar-Configurator](https://github.com/DD-Silence/Autosar-Configurator) - GUI for ECU configuration, consistency checking, and code generation (GPL-3.0).
- [My_AUTOSAR_Project](https://github.com/leduynguyen/My_AUTOSAR_Project) - End-to-end example AUTOSAR project integrating OS, RTE, COM, and MCAL concepts; useful as a reading reference.
- [hack_autosar](https://github.com/GreyZhang/hack_autosar) - Notes and experiments from studying the AUTOSAR specifications module by module.
- [AUTOSAR documentation collection](https://github.com/pengnianchun/AUTOSAR) - Curated set of AUTOSAR specification documents and Chinese-language study notes.

## ⏱ Open-Source OSEK / AUTOSAR OS Kernels

- [Trampoline RTOS](https://github.com/TrampolineRTOS/trampoline) - Static RTOS with an OSEK/VDX and AUTOSAR OS 4.2-aligned API, ported to Cortex-M/A/R and RISC-V.
- [TOPPERS ATK2-SC1](https://github.com/toppers/atk2-sc1) - TOPPERS Automotive Kernel v2, a static AUTOSAR OS 4.0-based kernel with multicore support.
- [ERIKA Enterprise](https://www.erika-enterprise.com/) - Open-source OSEK/VDX RTOS with an AUTOSAR OS requirements track record; used in automotive and academic projects.
- [FreeOSEK](https://opensek.sourceforge.net/) - Older scalable OSEK implementation (GPLv3 with linking exception), useful for historical comparison.

## 🔧 ARXML and Model Tooling

- [autosar (Python)](https://github.com/cogu/autosar) - Set of Python modules for reading, creating, and validating AUTOSAR XML; long-lived and widely used in scripts. [PyPI](https://pypi.org/project/autosar/).
- [arxml](https://pypi.org/project/arxml/) - Lightweight Python AUTOSAR XML parser for quick extraction tasks.
- [py-armodel](https://github.com/melodypapa/py-armodel) - Python ARA/ARXML model library and parser (published on PyPI as `armodel`).
- [autosarfactory](https://github.com/girishchandranc/autosarfactory) - Python package to read, create, and modify AUTOSAR models programmatically.
- [canmatrix](https://github.com/ebroecker/canmatrix) - Python library and `canconvert` CLI that converts between ARXML, DBC, DBF, KCD, and other CAN database formats.

## 🦀 Rust Ecosystem

- [autosar-data](https://github.com/DanielT/autosar-data) - Rust crate to read, modify, and write AUTOSAR 4 ARXML, including multi-file projects with strict validation and AUTOSAR path/cross-reference handling (Apache-2.0/MIT).
- [autosar-data-abstraction](https://github.com/DanielT/autosar-data-abstraction) - Abstraction layer over `autosar-data` with a simplified API for traversing and editing the data model.
- [autosar-data-py](https://github.com/DanielT/autosar-data-py) - Python bindings for `autosar-data` via PyO3 (published as `autosar-data` on PyPI).
- [a2lfile](https://github.com/DanielT/a2lfile) - Rust crate to create, edit, and write ASAM MCD-2 MC (A2L) files while preserving formatting and ordering.
- [a2ltool](https://github.com/DanielT/a2ltool) - CLI to edit, merge, and update A2L files, including address updates from an ELF file and consistency checks.
- [obfuscate_a2l](https://github.com/DanielT/obfuscate_a2l) - Obfuscates an A2L file together with the ELF it was generated from, for sharing configurations safely.
- [autosar-xsd-mangler](https://github.com/DanielT/autosar-xsd-mangler) - Generates the parser tables used by `autosar-data` from AUTOSAR XSD schemas (the XSDs themselves are licence-restricted).
- [autosar-e2e](https://github.com/handohun/autosar-e2e) - E2E protection library implementing AUTOSAR profiles: CRC checksums, sequence counters, and data ID verification.
- [someip_parse](https://github.com/JulianSchmid/someip-parse-rs) - Rust SOME/IP parser and serializer for the wire format, without payload interpretation.
- [dlt-core](https://github.com/esrlabs/dlt-core) - Rust library to parse and serialize AUTOSAR DLT (Diagnostic Log and Trace) messages.
- [can-dbc](https://github.com/oxibus/can-dbc) - Rust parser for the DBC CAN database format, able to generate message and signal structs.

## 🩺 Diagnostics (UDS, DoIP, ODX)

- [python-udsoncan](https://github.com/pylessard/python-udsoncan) - Full-featured UDS client library for Python with pluggable ISOTP/DoIP transports.
- [python-can-isotp](https://github.com/pylessard/python-can-isotp) - ISO-TP (ISO 15765-2) transport implementation on top of python-can, including CAN FD.
- [python-doipclient](https://github.com/jacobschaer/python-doipclient) - DoIP (ISO 13400-2) client and ECU-side server implementation.
- [python-uds](https://github.com/jacobschaer/python-uds) - UDS on CAN, DoIP, and LIN with diagnostic database integration.
- [odxtools](https://github.com/mercedes-benz/odxtools) - ODX-based diagnostic database handling for building testers and validating descriptions.
- [Vector CANdelaStudio](https://www.vector.com/en/product/candelastudio/) - Diagnostic description authoring environment; the reference workflow behind many OEM CDD files.
- [can-utils](https://github.com/linux-can/can-utils) - Linux SocketCAN utilities (`cansend`, `candump`, `isotpsend`, `isotprecv`) for manual diagnostics and transport debugging.
- [SavvyCAN](https://github.com/collin80/SavvyCAN) - Cross-platform CAN capture/replay and analysis GUI built on Qt and SocketCAN drivers.

## 🚌 Bus and Network Stacks

- [vsomeip](https://github.com/COVESA/vsomeip) - COVESA SOME/IP and SOME/IP-SD implementation for Linux; common building block for CP-to-Adaptive gateways.
- [eth-ws-someip](https://github.com/jamores/eth-ws-someip) - Wireshark Lua dissectors for SOME/IP and SOME/IP-SD (AUTOSAR 4.2), handy when debugging ECU Ethernet traffic.
- [COVESA DLT daemon](https://github.com/COVESA/dlt-daemon) - Diagnostic Log and Trace daemon implementing the DLT protocol used by the CP Dlt module.
- [python-can](https://github.com/hardbyte/python-can) - De-facto Python CAN abstraction with SocketCAN, Vector, PEAK, Kvaser, and IXXAT backends.
- [cantools](https://github.com/cantools/cantools) - Python library and CLI for DBC/KCD/SYM parsing, encoding, decoding, and C source generation.
- [asammdf](https://github.com/danielhrisca/asammdf) - Fast MDF3/MDF4 reader, writer, and GUI for measurement data.
- [Linux ISO-TP documentation](https://docs.kernel.org/networking/iso15765-2.html) - Kernel documentation for the in-tree ISO 15765-2 implementation, the basis of many test benches.

## 🔌 CAN / LIN / FlexRay Tooling

- [BUSMASTER](https://github.com/rbei-etas/busmaster) - Open-source CAN/LIN analysis, simulation, and scripting environment (GPL-3.0).
- [Wireshark](https://www.wireshark.org/) - Protocol analyzer with CAN, LIN, FlexRay, and SOME/IP dissectors.
- [PEAK-System](https://www.peak-system.com/) - PCAN interfaces and free drivers/libraries (SocketCAN, PCAN-Basic) for CAN and CAN FD.
- [Kvaser](https://kvaser.com/products/) - CAN/CAN FD interfaces with SDKs for Windows and Linux.
- [IXXAT (HMS Networks)](https://www.hms-networks.com/ixxat) - CAN, LIN, and FlexRay interfaces and embedded boards.
- [Intrepid Control Systems](https://intrepidcs.com/) - neoVI vehicle network interfaces and Vehicle Spy tooling.
- [Vector CANoe](https://www.vector.com/en/product/canoe) - The industry-default bus simulation, analysis, and test environment for CAN/LIN/FlexRay/Ethernet networks.
- [Vector CANalyzer](https://www.vector.com/en/product/canalyzer/) - Analysis-focused sibling of CANoe for network and ECU traffic.

## 🖥 Simulation and Virtual ECUs

- [Renode](https://github.com/renode/renode) - Antmicro's multi-node embedded simulator; supports Cortex-M/R/A and is used to run RTOS images in CI.
- [QEMU](https://www.qemu.org/) - Emulator used for host-independent execution of compiled BSW and OS test builds.
- [Vector vVIRTUALtarget](https://www.vector.com/en/product/vvirtualtarget) - Virtual ECU environment to run and debug AUTOSAR ECUs without hardware.
- [dSPACE VEOS](https://www.dspace.com/en/pub/home/products/sw/simulation_software/veos.cfm) - PC-based simulation platform for virtual validation of ECU software.

## 🧪 Testing and Verification

- [Unity](https://github.com/ThrowTheSwitch/Unity) - Minimal C unit test framework, the usual choice for MCAL/BSW unit tests.
- [CMock](https://github.com/ThrowTheSwitch/CMock) - Mock and stub generator used with Unity for isolating BSW modules.
- [Ceedling](https://github.com/ThrowTheSwitch/Ceedling) - Ruby-based build system tying Unity and CMock together for embedded C projects.
- [GoogleTest](https://github.com/google/googletest) - C++ test framework used for host-side testing of generated RTE and SWC glue.
- [VectorCAST](https://www.vector.com/en/product/vectorcast/) - Commercial unit/integration test tool with ISO 26262 and DO-178C qualification kits.
- [Ansys TPT](https://ansys.synopsys.com/products/embedded-software/ansys-tpt) - Time Partition Testing: back-to-back and requirements-based testing of SWCs, including AUTOSAR-conformant stimulation.
- [TESSY](https://www.razorcat.com/en/home.html) - Classification-tree-based unit testing tool with AUTOSAR and safety certifications.
- [BTC EmbeddedTester](https://www.btc-embedded.com/) - Model- and code-level test generation and formal verification for ISO 26262 projects.
- [StrictDoc](https://github.com/strictdoc-project/strictdoc) - Requirements and traceability tool with Markdown input; usable for ISO 26262 traceability chains.
- [Doorstop](https://github.com/doorstop-dev/doorstop) - Requirements management as files in version control, with traceability and CI checks.
- [CoreMark](https://github.com/eembc/coremark) - Benchmark used to compare MCU/compiler configurations for timing budgets.
- [Embench-IoT](https://github.com/embench/embench-iot) - Free benchmark suite for embedded platforms, useful when sizing a target for CP workloads.

## 🔎 Static Analysis and Coding Standards

- [Cppcheck](https://github.com/cppcheck-opensource/cppcheck) - Open-source static analyzer with MISRA addon support.
- [Frama-C](https://frama-c.com/) - OCaml-based C analysis platform for abstract interpretation and formal proof of safety properties.
- [CBMC](https://github.com/diffblue/cbmc) - Bounded model checker for C/C++ programs; used to prove absence of runtime errors.
- [clang sanitizers](https://github.com/google/sanitizers) - ASan/UBSan/TSan for host-side test builds of BSW code.
- [PC-lint Plus](https://www.vector.com/en/product/pc-lint-plus/) - Long-standing static analyzer favored for MISRA C compliance in automotive code bases.
- [Perforce Helix QAC](https://www.perforce.com/products/helix-qac) - MISRA and ISO 26262-oriented static analysis with qualification kits.
- [Perforce Klocwork](https://www.perforce.com/products/klocwork) - Static code analysis for larger C/C++ code bases and CI integration.
- [Axivion Suite](https://www.qt.io/quality-assurance/axivion-suite) - Static analysis plus architecture verification (cyclic dependency and clone detection).
- [Polyspace](https://www.mathworks.com/products/polyspace.html) - Abstract-interpretation based prover for runtime errors and MISRA checks.
- [LDRA Tool Suite](https://ldra.com/) - Static analysis, coverage, and requirements traceability with certification evidence.
- [Parasoft C/C++test](https://www.parasoft.com/) - Static analysis and unit testing with compliance packs for ISO 26262 and MISRA.
- [QA·C / QA·C++](https://www.qa-systems.com/) - Static analysis tools with MISRA and safety-standard compliance reporting.

## 🔐 Cryptography, SecOC, and Secure Boot

- [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) - Widely-certified TLS/crypto library used behind Csm/CryIf crypto drivers on constrained targets.
- [wolfSSL](https://github.com/wolfSSL/wolfssl) - Small-footprint TLS/crypto library with automotive and FIPS-oriented builds.
- [MCUboot](https://github.com/mcu-tools/mcuboot) - Secure bootloader for 32-bit MCUs, a common reference for FBL/secure-boot designs.
- [wolfBoot](https://github.com/wolfSSL/wolfboot) - Portable secure bootloader with measured boot and firmware update support.

## 🛠 Compilers, Debuggers, and Toolchains

- [TASKING](https://www.tasking.com/) - Automotive-grade C/C++ compilers and debuggers for TriCore/AURIX, ARM, and other MCU families.
- [HighTec](https://hightec-rt.com/) - GNU-based automotive toolchains, notably for Infineon TriCore/AURIX.
- [IAR Embedded Workbench](https://www.iar.com/embedded-development-tools) - Commercial compiler and debugger IDE with functional-safety certifications.
- [Green Hills MULTI](https://www.ghs.com/) - Compiler and debugger suite with automotive safety qualification.
- [Lauterbach TRACE32](https://www.lauterbach.com/) - Debug and trace hardware/tooling standard for multicore automotive MCUs.
- [PLS UDE](https://www.pls-mc.com/) - Universal Debug Engine for multicore automotive SoCs.
- [TASKING winIDEA](https://www.tasking.com/documentation/winidea/winIDEA-overview.html) - Debug, trace, and test IDE (formerly iSYSTEM) with AUTOSAR-aware OS awareness.

## 🏢 Commercial Tools and Suppliers

- [Vector MICROSAR Classic](https://www.vector.com/en/product/microsar-classic/) - Production-grade Classic BSW stack plus the surrounding configuration tooling.
- [Vector DaVinci Configurator Classic](https://www.vector.com/en/product/microsar-classic/davinci-configurator-classic/) - BSW configuration and generation front end for MICROSAR.
- [Vector DaVinci Developer Classic](https://www.vector.com/en/product/microsar-classic/davinci-developer-classic/) - SWC design and RTE contract authoring.
- [Vector PREEVISION](https://www.vector.com/en/product/preevision/) - E/E architecture and communication design on top of AUTOSAR models.
- [Vector vFlash](https://www.vector.com/en/product/vflash) - Flashing tool for ECUs and vehicle networks.
- [Vector vTESTstudio](https://www.vector.com/en/product/vteststudio) - Test authoring environment for CANoe-based ECU test suites.
- [Vector ASAP2 Tool-Set](https://www.vector.com/en/product/asap2-tool-set/) - A2L generation and merging for measurement and calibration.
- [Vector CANape](https://www.vector.com/en/product/canape/) - Measurement, calibration, and diagnostics tool driven by A2L/ODX.
- [ETAS RTA-CAR](https://www.etas.com/en/products-services/vehicle-software-platform/autosar-classic-profile-rta-car/) - Classic AUTOSAR bundle covering OS, BSW, and configuration tooling.
- [ETAS RTA-Nano](https://www.etas.com/en/products-services/vehicle-software-platform/rta-nano/) - Compact AUTOSAR-based software for small, cost-sensitive ECUs.
- [ETAS ASCET](https://www.etas.com/en/products-services/software-development-tools/ascet-developer/) - Model-based development and code generation with AUTOSAR export.
- [ETAS INCA](https://www.etas.com/en/products-services/data-acquisition-processing-tools/software-products/inca-software-products/) - Measurement, calibration, and diagnostics suite.
- [Elektrobit EB tresos](https://www.elektrobit.com/products/ecu/eb-tresos/) - Classic AUTOSAR BSW, OS, and bootloader product family.
- [EB tresos Studio](https://www.elektrobit.com/products/ecu/eb-tresos/studio/) - Configuration and generation IDE for EB tresos.
- [EB tresos AutoCore](https://www.elektrobit.com/products/ecu/eb-tresos/bsw/) - Modular Classic AUTOSAR basic software.
- [EB tresos Bootloader](https://www.elektrobit.com/products/ecu/eb-tresos/bootloader/) - Flash bootloader product line.
- [EB tresos evaluation package](https://www.elektrobit.com/products/ecu/eb-tresos/evaluation-package/) - Free evaluation package for getting started with EB tresos.
- [dSPACE TargetLink](https://www.dspace.com/en/pub/home/products/sw/pcgs/targetlink.cfm) - Production C code generator from Simulink/Stateflow with AUTOSAR support.
- [dSPACE SystemDesk](https://www.dspace.com/en/pub/home/products/sw/system_architecture_software/systemdesk.cfm) - System and software architecture tool for AUTOSAR designs.
- [dSPACE AUTOSAR portfolio](https://www.dspace.com/en/pub/home/applicationfields/portfolio/autosaratdspace.cfm) - Overview of dSPACE AUTOSAR development and test offerings.
- [MathWorks AUTOSAR support](https://www.mathworks.com/products/autosar.html) - ARXML import/export, AUTOSAR-compliant code generation, and calibration workflows from Simulink.
- [Synopsys automotive](https://www.synopsys.com/solutions/automotive.html) - Software and IP portfolio covering automotive E/E development and verification.

## 📚 Books

- [Automotive Software Architectures: An Introduction](https://link.springer.com/book/10.1007/978-3-030-65939-4) - Miroslaw Staron; explains AUTOSAR architecture, variability, and process context (2nd ed., Springer).
- [AUTOSAR Compendium](https://www.safetty.net/publications) - Concise reference series summarizing the AUTOSAR specification parts (Safetty).
- [Embedded Software Development for Safety-Critical Systems](https://www.routledge.com/Embedded-Software-Development-for-Safety-Critical-Systems/Hobbs/p/book/9781498729918) - Chris Hobbs; process and engineering practices behind ISO 26262 work, applicable to CP projects.

## 🎓 Courses and Training

- [ETAS AUTOSAR basic software training](https://www.etas.com/en/support-training/etas-academy/autosar-basic-software/) - BSW architecture and configuration course.
- [ETAS AUTOSAR OS training](https://www.etas.com/en/support-training/etas-academy/autosar-os/) - OS conformance classes, scheduling, and protection.
- [Vector training and certification](https://www.vector.com/en/business-unit/training-and-certification/training/) - Vendor courses on MICROSAR, DaVinci, CANoe, and diagnostics.

## 🎥 Learning Resources and Videos

Video and article material for learning the CP concepts module by module; a good complement to reading the SWS documents.

- [awesome-autosar (rakurame96)](https://github.com/rakurame96/awesome-autosar) - Curated list of AUTOSAR videos, UDS learning material, guides, and blogs for beginners; the reference list for the entries below.
- [AutoEConnect — AUTOSAR Basics for Beginners](https://www.youtube.com/watch?v=xPE32zFRxYs) - Introductory walkthrough of the layered architecture and key concepts.
- [ANCIT — Introduction to AUTOSAR](https://www.youtube.com/watch?v=NfZI8wvgZPo) - Overview of the Classic Platform and its methodology.
- [ANCIT — AUTOSAR OS](https://www.youtube.com/watch?v=8mZ8WCfv9Yw) - Operating system fundamentals: tasks, alarms, and scheduling.
- [ANCIT — RTE](https://www.youtube.com/watch?v=rRCNVC6Z9JU) - Runtime Environment concepts and how SWCs communicate.
- [ANCIT — COM Stack](https://www.youtube.com/watch?v=pPAw0DCaTiA) - Communication stack walkthrough from signals to PDUs.
- [ANCIT — Diagnostics Stack](https://www.youtube.com/watch?v=k3aBUyLpUNI) - Dcm, Dem, and transport layers in the CP.
- [ANCIT — Memory Abstraction](https://www.youtube.com/watch?v=1Djr2WMDckg) - NvM and memory services overview.
- [ANCIT — Multicore OS](https://www.youtube.com/watch?v=6ncJLBf-5J4) - Multicore partitioning and OS applications.
- [ANCIT Technical Videos](https://www.youtube.com/@ancittechnicalvideos) - Channel with the AUTOSAR series above and further module walkthroughs.
- [AutoEConnect Sessions](https://www.youtube.com/@AutoEConnectSessions) - Channel covering BSWM, NvM, PduR, and CAN configuration walkthroughs.
- [Unified Diagnostic Services playlist](https://www.youtube.com/playlist?list=PLnqVlHWq1AgOSNObJdKvtYCu85iR_iBCj) - UDS fundamentals series for beginners.
- [UDS Services playlist (Shyam Bhat)](https://www.youtube.com/playlist?list=PL7RbKI2JHDnIdjP6r3PiVd1Ufw-Us9dW6) - Service-by-service UDS explanations.
- [CruizByte Mobility Solutions — UDS](https://www.youtube.com/playlist?list=PLuu8RK0V77IPP795kDL2MXt0j-BWk1NYI) - UDS protocol playlist with practical framing.
- [HandsOnLab — UDS](https://www.youtube.com/playlist?list=PLYLyT1P5haUepvTlIk9ah_Hff_tRml3VE) - Hands-on diagnostic sessions.
- [Learn Automotive — UDS Protocol](https://www.youtube.com/playlist?list=PLA76DJDGFwl2Kxy_zIrIbkXSKg2Nz-cPY) - UDS protocol overview playlist.
- [KnowledgeBase — AUTOSAR](https://www.youtube.com/playlist?list=PLi8R2KuYye3oY97Umv8x9ruZrJwSqhYy-) - AUTOSAR concept playlist covering CP modules.
- [Embedded World Automotive](https://www.youtube.com/@EmbeddedWorldAutomotive) - Conference talks and vendor sessions from embedded world.
- [CSS Electronics — UDS tutorial](https://www.csselectronics.com/pages/uds-protocol-tutorial-unified-diagnostic-services) - Well-illustrated introduction to UDS services and frame types.
- [PiEmbSysTech — UDS protocol](https://piembsystech.com/uds-protocol/) - Written tutorial series on diagnostic services and addressing modes.
- [Embedclogic — UDS protocol](https://embedclogic.com/uds-protocol/) - Article series on UDS request/response handling.
- [Embetronicx — UDS tutorial](https://embetronicx.com/tutorials/automotive/uds-protocol/) - Practical UDS and CAN tutorial track.
- [Softing UDS poster (PDF)](https://automotive.softing.com/fileadmin/sof-files/pdf/de/ae/poster/UDS_Faltposter_softing2016.pdf) - One-page reference card of all UDS services and negative response codes.

## 🎙 Blogs, Podcasts, and Videos

- [Memfault Interrupt](https://interrupt.memfault.com/) - Deep embedded firmware articles, including RTOS and debugging practice.
- [Embedded Artistry](https://embeddedartistry.com/) - Articles and courses on embedded C/C++ architecture and testing.
- [Beningo Embedded Group](https://www.beningo.com/) - Embedded software process, testing, and architecture posts.
- [Feabhas blog](https://www.feabhas.com/) - C/C++ for embedded, MISRA, and safety-oriented design articles.
- [Embedded.com](https://www.embedded.com/) - Long-running industry publication covering automotive embedded software.
- [Embedded.fm](https://embedded.fm/) - Podcast on embedded engineering practice and tooling.
- [The Amp Hour](https://theamphour.com/) - Electronics podcast with frequent automotive and tooling episodes.

## 💬 Community

- [AUTOSAR news and events](https://www.autosar.org/news-events/) - Release announcements, workshops, and consortium events.
- [Stack Overflow — autosar tag](https://stackoverflow.com/questions/tagged/autosar) - Practical Q&A on ARXML, RTE, and configuration problems.
- [GitHub topic: autosar](https://github.com/topics/autosar) - Open-source projects indexed by topic.
- [GitHub topic: arxml](https://github.com/topics/arxml) - Tooling and parsers for AUTOSAR XML.
- [Reddit r/AUTOSAR](https://www.reddit.com/r/AUTOSAR/) - Discussion forum for AUTOSAR practitioners.
- [COVESA](https://covesa.global/) - Connected Vehicle Systems Alliance; hosts SOME/IP, DLT, and related open projects.
- [embedded world](https://www.embeddedworld.de/) - Trade fair where most AUTOSAR tool vendors present their current releases.

## 🧭 Related Awesome Lists

- [Awesome Embedded](https://github.com/nhivp/Awesome-Embedded) - Broad embedded systems resource list.
- [awesome-canbus](https://github.com/iDoka/awesome-canbus) - CAN bus tools, hardware, and libraries.
- [Embedded Resources](https://github.com/embeddedartistry/embedded-resources) - Curated embedded articles, books, and tools.
- [awesome-embedded-rust](https://github.com/rust-embedded/awesome-embedded-rust) - Rust embedded ecosystem, relevant to newer BSW experimentation.
- [awesome](https://github.com/sindresorhus/awesome) - The meta-list of awesome lists.

## 🤝 Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first:

- One entry per line: `- [Name](https://example.com) - Description ending with a period.`
- Entries must be relevant to AUTOSAR **Classic** (or explicitly point at a CP boundary such as SOME/IP gateways).
- Prefer open specifications, maintained open-source projects, and tools with public documentation.
- Link each project once, under its best-fitting section. A project that spans several areas gets one entry covering all of them, not one entry per section.
- CI runs [lychee](https://github.com/lycheeverse/lychee) on every PR (see `.github/workflows/links.yml`); the check must pass.
- Keep descriptions factual; no marketing copy.
- Keep the list sorted where a section says so, and add new sections only when they clearly earn their place.

## 📄 License

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE) for the full CC0 1.0 Universal text.

# RK3576 Embedded Mainboard

A personal, course-based hardware design project by **Kangyao (Cammie) Lyu**, developed to extend my ASIC board experience into embedded SoC mainboard design. This repository contains my Cadence OrCAD Capture schematic work, based on the course reference design.

## Processor and board functions

The main processor is the **Rockchip RK3576**, combining four Arm Cortex-A72 cores and four Cortex-A53 cores, a Mali-G52 GPU and an integrated NPU. The design provides a platform for studying embedded computing, networking and camera/display connectivity.

- **Power:** 12 V input, buck conversion and RK806S-5 PMIC-based multi-rail power distribution, with clock, reset and power-sequencing circuits.
- **Memory and storage:** LPDDR4X, eMMC and an SD card interface.
- **Networking and expansion:** dual Gigabit Ethernet through RTL8211 PHYs and RGMII; PCIe/SATA expansion.
- **USB and multimedia:** USB 3.0 Type-C/Type-A, USB 2.0 hub expansion, HDMI, MIPI DSI display and MIPI CSI camera interfaces, plus audio connectivity.

## Design focus

My schematic work covers the SoC minimum system, component selection, power-tree planning, memory connections and peripheral interfaces. The project also developed my understanding of high-speed PCB constraints, including reference planes, return paths, impedance control and critical-net routing.

## Files and status

- [`RK3576_ETH_PCIe_MIPI_USB_MB_v1.0.DSN`](RK3576_ETH_PCIe_MIPI_USB_MB_v1.0.DSN) - schematic source; open with Cadence OrCAD Capture (17.4 used for this project).

**Current scope:** schematic design and course-based design study. PCB fabrication, assembled-board bring-up, interface performance and NPU application deployment are not claimed as completed or validated. Processor capabilities describe the device, not measured project results.

## Background

This is a learning project based on training/reference material, rather than a commercial product or an independently developed platform. The course slides and third-party documentation are not included.

[GitHub](https://github.com/Cammie67) | [LinkedIn](https://www.linkedin.com/in/kangyao-lyu-4a0921258/)

# RK3576 Embedded Mainboard

A personal hardware design project by **Kangyao (Cammie) Lyu**, extending my ASIC board experience into embedded SoC mainboard design. This repository contains the Cadence OrCAD Capture schematic source.

## Processor and board functions

The main processor is the **Rockchip RK3576**, combining four Arm Cortex-A72 cores and four Cortex-A53 cores, a Mali-G52 GPU and an integrated NPU. The mainboard design brings together embedded computing, networking and camera/display connectivity.

- **Power:** 12 V input, buck conversion and RK806S-5 PMIC-based multi-rail power distribution, with clock, reset and power-sequencing circuits.
- **Memory and storage:** LPDDR4X, eMMC and an SD card interface.
- **Networking and expansion:** dual Gigabit Ethernet through RTL8211 PHYs and RGMII; PCIe/SATA expansion.
- **USB and multimedia:** USB 3.0 Type-C/Type-A, USB 2.0 hub expansion, HDMI, MIPI DSI display and MIPI CSI camera interfaces, plus audio connectivity.

## Design focus

The schematic work covers the SoC minimum system, component selection, power-tree planning, memory connections and peripheral interfaces. Key PCB design considerations include reference planes, return paths, impedance control and critical-net routing.

## Files and status

- [`RK3576_ETH_PCIe_MIPI_USB_MB_v1.0.DSN`](RK3576_ETH_PCIe_MIPI_USB_MB_v1.0.DSN) - schematic source; open with Cadence OrCAD Capture (17.4 used for this project).

**Current deliverable:** mainboard schematic source. PCB fabrication, assembled-board bring-up, interface performance and NPU application deployment have not been validated within the published project scope. Processor capabilities describe the device, not measured project results.

[GitHub](https://github.com/Cammie67) | [LinkedIn](https://www.linkedin.com/in/kangyao-lyu-4a0921258/)

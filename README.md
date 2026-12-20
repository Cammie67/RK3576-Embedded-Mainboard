# AI Hardware Project: RK3576 Edge AI Mainboard


An **AI hardware project** by **Kangyao (Cammie) Lyu**, focused on the schematic design of an RK3576-based embedded mainboard for edge computing, computer vision and intelligent devices. The design combines an application processor with integrated neural-network acceleration, camera inputs, display outputs, networking and peripheral expansion to provide a hardware foundation for local AI applications.


## Project overview


The mainboard is built around the **Rockchip RK3576**, which integrates four Arm Cortex-A72 cores, four Cortex-A53 cores, a Mali-G52 GPU and a dedicated NPU. The CPU handles application logic and system tasks, while the NPU provides hardware acceleration for compatible neural-network inference workloads.


Camera, memory, networking and display circuits are brought together on the same board. This architecture is intended to support a pipeline from image acquisition and local processing to inference-result display or communication with other devices.


## AI capabilities and intended applications


The following are application directions enabled by the processor and interface architecture; they are not claims of deployed or benchmarked applications.


- **Edge AI vision:** a hardware platform for object detection, image classification and visual inspection, using connected cameras and compatible models deployed through the RK3576 software ecosystem.
- **Robotics and intelligent equipment:** a potential vision and application-processing board for camera-based perception, object recognition and interaction with peripheral controllers. Real-time motion control would require an appropriate external controller and system integration.
- **Industrial inspection and monitoring:** camera acquisition, local inference and Ethernet connectivity could support defect-detection prototypes, equipment monitoring and on-site event reporting.
- **Intelligent cameras and networked vision terminals:** MIPI camera inputs and dual Ethernet provide a basis for image capture, local analysis and network-connected operation.
- **Interactive smart devices:** HDMI/MIPI display interfaces, USB peripherals and audio connectivity could support visual user interfaces, information terminals and multimodal interaction prototypes.


Local inference can reduce dependence on a continuous cloud connection and avoid transmitting every raw input to a remote service. Actual latency, throughput and power consumption depend on model compatibility, software optimisation and board-level validation.


## Main hardware functions


| Subsystem | Design content | Functional purpose |
| --- | --- | --- |
| Processing | RK3576 CPU, GPU and integrated NPU | Application processing, graphics and neural-network acceleration |
| Power | 12 V input, buck conversion and RK806S-5 PMIC | Multi-rail power distribution and coordinated startup |
| Memory and storage | LPDDR4X, eMMC and SD card interface | System memory, boot storage and application/model storage |
| Camera inputs | MIPI CSI interfaces | Camera connectivity for image acquisition and vision applications |
| Display outputs | HDMI and MIPI DSI | Image output, user interfaces and visualisation of inference results |
| Networking | Dual Gigabit Ethernet through RTL8211 PHYs and RGMII | Device connectivity and communication with host systems or network equipment |
| USB | USB 3.0 Type-C/Type-A and USB 2.0 hub expansion | Peripheral, camera and external-device connectivity |
| Expansion | PCIe/SATA interface | Peripheral or storage expansion, subject to interface configuration |
| Audio | Audio codec and microphone/headphone/speaker connections | Audio input and output for interactive-device applications |


## Hardware Design

The design work covers the board-level architecture, circuit design and component selection for the RK3576 mainboard.

- **Mainboard schematics:** Created the processor core system and supporting circuits in Cadence OrCAD Capture, including boot configuration, clocks, reset, memory and storage connections.
- **Power system:** Designed the input power conversion and RK806S-5 PMIC supply network, including rail allocation, local decoupling and startup sequencing for the processor and peripherals.
- **Peripheral circuits:** Designed the Ethernet, USB, PCIe, HDMI, MIPI and audio interface circuits, including the associated PHYs, connectors and peripheral support components.
- **Component selection:** Selected power, memory and interface components against system requirements, checking supply voltages, logic levels and device connectivity against the relevant datasheets.

## Repository contents and project status


- [RK3576_ETH_PCIe_MIPI_USB_MB_v1.0.DSN](RK3576_ETH_PCIe_MIPI_USB_MB_v1.0.DSN): mainboard schematic source, created using **Cadence OrCAD Capture 17.4**.


The published deliverable is the **mainboard schematic**. Board fabrication, assembled-board bring-up, AI model deployment and performance benchmarking remain outside the validated scope of this repository. Hardware features and potential applications are described separately from measured implementation results.


## Author


**Kangyao (Cammie) Lyu**


[GitHub](https://github.com/Cammie67) | [LinkedIn](https://www.linkedin.com/in/kangyao-lyu-4a0921258/)

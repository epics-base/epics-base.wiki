### Dynamic EPICS PV Graphing Tool using Qt Framework

**Proposed by:** Namrata Joshi Lohani
**Category:** User Interface / Visualization / Data Monitoring  
**Languages:** C++, Qt, EPICS CA/PVA  

---

#### Description
This project proposes the development of a **real-time graphing and visualization tool** for EPICS Process Variables (PVs) using the **Qt Framework (C++)**.  Unlike traditional EPICS graph widgets that display historical data in negative time (0 to –t), this tool introduces a **live-time visualization model**, where the X-axis represents the *current system time*, providing true real-time insight into active PV behavior. The goal is to provide operators and engineers with an interactive, configurable charting interface for monitoring multiple scalar PVs with dynamic control over refresh rates, scaling, and configuration management.

---

#### Motivation
With the increasing demand for real-time monitoring and diagnostics in accelerator and industrial control systems, there is a need for a lightweight, flexible, and Qt-native visualization framework that can:
- Plot **multiple scalar PVs** simultaneously with the *actual current time* on the X-axis.
- Adjust **scan rates and refresh intervals** dynamically for performance optimization.
- Load and update **PVs and configuration parameters** at runtime without restarting the application.

By leveraging the Qt framework, this project bridges modern C++ GUI design with EPICS data acquisition, enabling high-performance operator interfaces and engineering dashboards.

---

####  Key Features
| Feature | Description |
|----------|-------------|
| **Real-Time Graph Visualization** | Interactive plotting of EPICS PVs with live-time X-axis and scalar PV Y-axis. |
| **Configurable Scan Rate** | User-adjustable scan interval for flexible data acquisition and refresh rates. |
| **Dynamic Configuration Management** | PVs and chart parameters loaded from a configuration file, supporting runtime updates and persistence. |
| **Multi-PV Support** | Visualize multiple PVs concurrently on a single or multi-tab chart layout. |
| **User Interface Enhancements** | Start/Stop acquisition buttons, PV status indicators, and customizable chart legends. |
| **Scalable and Modular Architecture** | Follows SOLID principles to ensure maintainable and extensible design. |

---

#### Technical Approach
- **Framework:** Qt 5(QtCharts / QCustomPlot or equivalent)  
- **Language:** C++17 or later  
- **EPICS Interface:** `QEWidget` / `QELabel` / `QEPushButton` / `QEPvAccess` (via EPICS CA or PVA)  

**Workflow:**
1. Application loads a configuration file (`config.ini` or `pv_config.json`) listing PV names, display names, and scan rates.  
2. At runtime, user can start/stop monitoring or add/remove PVs dynamically.  
3. Each PV’s value is fetched and plotted on the chart in real time, with X-axis showing actual system time.  
4. Configuration changes are saved automatically and reloaded dynamically without restarting the application.  

---

#### Expected Deliverables
- Qt-based GUI application for live EPICS PV graphing  
- Configurable PV loading and runtime reconfiguration support  
- Reusable charting module for integration into other EPICS GUIs  
- Documentation and example configuration files  
- Optional: integration demo with EPICS PVs  

---

#### Impact on EPICS Community
- Enables **live system-time visualization** for better operational correlation.  
- Facilitates **real-time debugging and tuning** of control parameters.  
- Can be integrated into operator consoles or engineering toolkits for EPICS-based systems.  

---

#### Collaboration
Open for collaboration with teams working on:
- Qt-based EPICS visualization tools  
- Operator interface design for accelerators 
- Real-time diagnostics and PV monitoring solutions  

---

#### Expected Outcome
A production-ready, modular Qt application capable of **real-time EPICS PV plotting** with live X-axis synchronization, runtime configuration, and extensible architecture for future EPICS visualization enhancements.

---

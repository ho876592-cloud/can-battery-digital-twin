# CAN-Based Digital Twin for EV Battery Monitoring and Fault Detection

### MATLAB/Simulink | Python | CAN-Bus | Battery Management Systems (BMS)

**Project Status:**Functional Prototype | Ongoing Systems Engineering Development

## 1. Project Overview

This project develops a simulation-based Digital Twin for monitoring electric vehicle battery parameters through CAN-Bus communication.

The objective is to combine MATLAB/Simulink battery modeling with Python-based CAN communication, battery diagnostics, and visualization.

The project is developed incrementally as an automotive engineering portfolio project.

## 2. System Architecture

```text
MATLAB / Simulink
Battery Model
       |
       v
Battery Simulation CSV
       |
       v
CAN Encoding (python-can + cantools)
       |
       v
Virtual CAN-Bus
       |
       v
CAN Decoding
       |
       v
Battery Digital Twin
       |
       +---- SQLite Database
       |
       +---- Fault Detection
       |
       +---- Streamlit Dashboard
```

The CAN encoding, decoding, database, and dashboard stages are being developed incrementally.

## 3. MATLAB/Simulink Battery Model

The battery model implements:

- State of Charge (SOC) estimation using coulomb counting
- Simplified battery terminal voltage estimation
- Thermal behavior using resistive heating and cooling
- Simulation data export at 1 Hz

### Simulink Model Screenshot

![Simulink EV Battery Model](images/Simulink_battery_model.PNG)

## 4. Simulation Parameters

| Parameter | Value |
|---|---|
| Nominal battery voltage | 400 V |
| Battery capacity | 60 Ah |
| Initial SOC | 80% |
| Discharge current | 20 A |
| Internal resistance | 0.08 Ω |
| Initial temperature | 25 °C |
| Simulation duration | 600 seconds |
| Sampling frequency | 1 Hz |

## 5. Simulation Results

| Battery Parameter | Initial | Final |
|---|---|---|
| SOC | 80% | 74.44% |
| Voltage | 398.4 V | 392.84 V |
| Temperature | 25 °C | Approximately 25.36 °C |
| Current | 20 A | 20 A |

The model generates 601 simulated measurements stored in `data/battery_simulation.csv`.

## 6. Technologies

## 6. Technologies

### Implemented

- MATLAB/Simulink — Electrical and thermal battery modelling
- Python — Digital Twin and data processing
- pandas and NumPy — Numerical analysis
- python-can — Virtual CAN-Bus communication
- cantools — DBC-based CAN encoding and decoding
- SQLite — Battery time-series data storage
- Streamlit and Plotly — Interactive monitoring dashboard
- GitHub — Version control and documentation

### Planned Systems Engineering Extensions

- Siemens Polarion ALM — Requirements management and traceability
- Enterprise Architect — Functional and physical system architecture
- SysML — Model-Based Systems Engineering (MBSE)
- Vector CANdelaStudio — Diagnostic data specification
- UDS (ISO 14229) — Simulated automotive diagnostic communication
- Vector CANoe — Optional CAN simulation and verification

## CAN Communication and Interface Specification

The project uses virtual Classical CAN communication with
standard 11-bit identifiers and DBC-based signal definitions.

| CAN ID | Message | Signals | Payload |
|---|---|---|---|
| 0x100 | Battery_Status | PackVoltage, PackCurrent, SOC | 8 bytes |
| 0x101 | Battery_Thermal | PackTemperature, SOH | 8 bytes |

### Signal Resolution

| Signal | Resolution | Unit |
|---|---|---|
| PackVoltage | 0.1 | V |
| PackCurrent | 0.1 | A |
| SOC | 0.5 | % |
| PackTemperature | 0.1 | °C |
| SOH | 0.5 | % |

The simulation contains 601 measurement timestamps,
corresponding to 1,202 CAN frames in the nominal replay.

The dataset represents a sampling frequency of 1 Hz.
Virtual CAN replay is not paced in real time.

SOH is currently represented by a fixed simulated value
of 100%, rather than an estimated degradation state.
## Installation and Execution

### Prerequisites

- Python 3.13 (tested environment)
- Git
- Internet connection for dependency installation

No physical CAN hardware or MATLAB installation is required
to execute the Python pipeline using the provided simulation data.

### 1. Clone the repository

```bash
git clone https://github.com/ho876592-cloud/can-battery-digital-twin.git
cd can-battery-digital-twin
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Execute the CAN pipeline

```bash
python src/pipeline.py
```

The pipeline encodes simulated battery measurements into
virtual CAN frames, decodes the signals using the DBC file
and stores the measurements in an SQLite database.

Expected results:

- CSV samples: 601
- CAN frames processed: 1202
- SQLite records: 601
- Simulation duration: 600 seconds
- Missing values: 0

Note: The pipeline automatically regenerates
`data/battery_full.db` on each execution, replacing
the previous simulation database.

### 4. Launch the monitoring dashboard

```bash
python -m streamlit run src/dashboard.py
```

Open the local dashboard in your browser:

http://localhost:8501

### Verification Status

The Python pipeline was successfully executed from a
fresh GitHub clone in Google Colab.

The verification confirmed successful dependency installation,
virtual CAN communication, DBC-based signal decoding,
SQLite data storage and database completeness.

Verification is limited to simulated operating conditions.
## 7. Development Roadmap

### Phase 1 — Battery Digital Twin

- [x] MATLAB/Simulink battery model
- [x] Electrical and thermal battery simulation
- [x] Simulated battery data export
- [x] Virtual CAN-Bus communication
- [x] DBC-based signal encoding and decoding
- [x] SQLite time-series storage
- [x] Rule-based battery fault detection
- [x] Streamlit monitoring dashboard
- [X] Independent SOC estimator verification and integration

### Phase 2 — Requirements Engineering

- [ ] Siemens Polarion ALM project setup
- [ ] System requirements specification
- [ ] Requirements hierarchy and acceptance criteria

### Phase 3 — System Architecture

- [ ] Enterprise Architect and SysML modelling
- [ ] Functional system architecture
- [ ] Physical system architecture
- [ ] CAN communication sequence diagrams

### Phase 4 — CAN Interface Engineering

- [ ] Internal and external CAN interface specification
- [ ] Extended CAN messages and signals
- [ ] CAN communication verification

### Phase 5 — Automotive Diagnostics

- [ ] DTC and DID catalogue
- [ ] CANdelaStudio diagnostic modelling
- [ ] Simulated UDS communication
- [ ] Fault injection and diagnostic verification

### Phase 6 — Controls and Traceability

- [ ] BMS state machine and derating controls
- [ ] Application-specific battery configurations
- [ ] Requirements-to-diagnostics traceability
- [ ] Verification and validation test cases

### Phase 7 — Project Completion

- [ ] Automated testing
- [ ] V-Model development documentation
- [ ] Introductory Automotive SPICE and ISO 26262 considerations
- [ ] Final technical report
- [ ] Optional Vector CANoe and hardware integration

## 8. Repository Structure

```text
can-battery-digital-twin/
│
├── data/
│   ├── README.md
│   └── battery_simulation.csv
│
├── dbc/
│   ├── README.md
│   └── battery_can.dbc
│
├── images/
│   ├── README.md
│   ├── Simulink_battery_model.PNG
│   ├── dashboard_overview.png
│   ├── dashboard_signal_monitoring.png
│   └── dashboard_diagnostics.png
│
├── simulink/
│   ├── README.md
│   └── ev_battery_soc.slx
│
├── src/
│   ├── README.md
│   ├── can_simulator.py
│   ├── can_decoder.py
│   ├── battery_model.py
│   ├── database.py
│   ├── fault_detection.py
│   ├── pipeline.py
│   ├── soc_estimator.py
│   ├── dashboard.py
│   └── main.py
│
└── README.md
```

## 9. Engineering Disclaimer
This project is an educational automotive engineering
portfolio project based on simulated battery data.

The battery model uses simplified electrical and thermal
assumptions. CAN communication is implemented using
virtual interfaces without physical vehicle hardware.

The diagnostic thresholds and battery parameters are
illustrative and are not manufacturer-specific.

The project is not intended for production vehicle control,
safety-critical applications or automotive certification.

No real vehicle validation or ISO 26262 compliance
is claimed.

## Battery Monitoring Dashboard

The interactive Streamlit and Plotly dashboard visualizes simulated EV battery measurements, CAN communication statistics, and rule-based battery diagnostics.

### Dashboard Overview

![Dashboard Overview](images/dashboard_overview.PNG)

### Battery Signal Monitoring

![Battery Signal Monitoring](images/Battery_signal_monitoring.PNG)

### Communication and Fault Diagnostics

![Battery Diagnostics](images/dashboard_diagnostics.PNG)

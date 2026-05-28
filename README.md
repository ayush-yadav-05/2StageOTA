# Design and Layout Implementation of a Two-Stage Opamp using 180nm Technology

This project involves the **design and simulation of a two-stage Operational Amplifier (Opamp)** using **TSMC 180nm CMOS technology**. The design meets required performance specifications for gain, bandwidth, phase margin, and power efficiency.

---

## Schematic
![Schematic](Schematic.png)

## Technology & Tools

- **Technology**: TSMC 180nm
- **Simulation Tool**: LTspice
- **Model File**: `tsmc018.lib`

---

## Design Specifications

| Parameter              | Target Value  |
|------------------------|---------------|
| Supply Voltage (Vdd)   | 1.8 V         |
| DC Gain                | ≥ 40 dB       |
| GBW                    | ≥ 10 MHz      |
| Phase Margin           | ≥ 60°         |
| V(sat)                 | ≥ 0.2 V       |
| Load Capacitance (CL)  | 10 pF         |
| Compensation Cap (Cc)  | 2.5 pF        |
| Power Dissipation      | ≤ 900 μW      |

---

## Design Methodology

- **Bias Current I<sub>0</sub>**: Based on Slew Rate
- **(W/L)<sub>M1,M2</sub>**: Derived from GBW
- **(W/L)<sub>M3,M4</sub>**: Calculated using V(sat)
- **(W/L)<sub>M0</sub>**: Calculated using V(sat)
- **(W/L)<sub>M5</sub>**: Determined by Phase Margin
- **(W/L)<sub>M6,M7</sub>**: Derived from current mirror ratio
  
---

## 📊 Simulation Results

- **DC Gain**: 73.59 dB  
- **Phase Margin**: -343.38°   
- **Power Dissipation**: 610.274 μW
- **Closed Loop Gain**: 2

---

## 🖼️ Analysis Plots

### DC Gain and Frequency 
![DC Gain & Frequency Response](DC%20Gain%20&%20Frequency%20Response.png)

### Transient Response  
![Transient Response](Transient%20Response.png)

### Power Consumption 
![Power Consumption](Power%20Consumption.png)

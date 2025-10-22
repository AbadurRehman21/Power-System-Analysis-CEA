# Power System Analysis and Design (EE-351L)

This repository contains the **CEA Report** for the **Power System Analysis and Design Laboratory (EE-351L)**.  
It includes the complete design, modeling, and analysis of a power transmission network connecting multiple generating stations and load centers in Pakistan.

---

## 📘 Project Overview
This project focuses on the **design and analysis of an electrical power system**, ensuring reliable and efficient energy transmission between generating stations and load centers.  
Key components include:
- Transmission line design and modeling  
- Per-unit and impedance diagram development  
- Load flow and short-circuit analysis using simulation tools  

---

## 🏗️ Design Description

### **Generating Stations**
- **Sahiwal Coal-Fired Power Plant** — 1320 MW (22 kV)
- **Bhikki Power Plant** — 1180 MW (20.8 kV)

### **Load Centers**
- **Faisalabad:** 3675 MW  
- **Okara:** 954 MW  

### **Transmission Lines**
| Connection | Voltage Level | Line Length (km) | Conductor Type | Configuration |
|-------------|---------------|------------------|----------------|----------------|
| Sahiwal → Faisalabad | 500 kV | 83.24 | ACSR Drake | Horizontal |
| Bhikki → Faisalabad | 500 kV | 75.11 | ACSR Drake | Horizontal |
| Sahiwal → Okara | 500 kV | 25 | ACSR Drake | Horizontal |
| Bhikki → Okara | 500 kV | 98.71 | ACSR Drake | Horizontal |

---

## ⚙️ Analysis and Simulation

Performed using **PowerWorld Simulator (PWS)** and analytical methods.

### **Load Flow Analysis**
- All node voltages within **0.95 – 1.05 pu**
- Transmission lines loaded under **60%** thermal capacity
- Transformers loaded under **90%** of their ratings

### **Short-Circuit Analysis**
- Conducted using the **E/X Method**
- Circuit breakers rated for **500 kV**
- Maximum fault current observed: **38.952 kA**

### **Power Flow Solution**
- Solved via **Gauss-Seidel method**
- System achieved full convergence

---

## 📊 Key Deliverables
- One-line, impedance, and per-unit impedance diagrams  
- Ybus and Zbus matrix development  
- Load flow and short-circuit simulations  
- Circuit breaker rating recommendations  

---

## 🧑‍🤝‍🧑 Group Members
- **Abad ur Rehman** (2021-EE-091)  
- **Zubair Ahmad** (2021-EE-093)

**Supervisor:** Mr. Muhammad Bilal  

---

## 📚 References
- [Sahiwal Coal Power Project – Wikipedia](https://en.wikipedia.org/wiki/Sahiwal_Coal_Power_Project)  
- [Bhikki Power Plant – Wikipedia](https://en.wikipedia.org/wiki/Bhikki_Power_Plant)  
- [QA Thermal Engineering](https://qathermal.com/)  
- [GE Vernova Gas Turbine Reference](https://www.gevernova.com/content/dam/gepower-new/global/en_US/downloads/gas-new-site/resources/reference/ger-3765b-ms6001fa-advanced-technology-70mw-50-60hz-gas-turbine.pdf)

---

## 📄 File
- `report.pdf` – Complete report including design details, analysis, results, and conclusions.

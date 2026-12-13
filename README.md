# Midday Renewable Overvoltage Mitigation & N-1 Contingency Benchmark on the IEEE 39-Bus Grid

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![pandapower](https://img.shields.io/badge/Engine-pandapower-009688)](https://www.pandapower.org/)
[![Test System](https://img.shields.io/badge/Benchmark-IEEE%2039--Bus%20(60%20Hz)-2E7D32)](#system-architecture--operating-scenarios)
[![Solver](https://img.shields.io/badge/AC%20Power%20Flow-Newton--Raphson-6A1B9A)](#mathematical-formulation--grid-parameters)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A reproducible AC power flow, reactive compensation, and **N-1** contingency screening benchmark evaluating **utility-scale renewable integration** on the standard **IEEE 39-Bus (10-Machine) New England 345 kV** transmission network. Built in Python with **pandapower**, the suite quantifies midday light-load overvoltage violations (**V > 1.05 p.u.**), validates coordinated inductive shunt reactor mitigation, maps clean-energy hosting capacity up to **2,772 MW**, and ranks all **34 single-line transmission outages**.

> **Reproducible Pipeline:** Run `python main.py` to solve all operating scenarios, export 300-DPI diagnostic figures (`outputs/01.png`–`03.png`), and archive tabular CSV metrics (`outputs/*.csv`) in under 5 seconds.

---

## Key Highlights

- **Midday Overvoltage Characterization (65% Load, 1,980 MW RES):** Injecting 1,980 MW (`9 × 220 MW`) and 360 Mvar (`9 × 40 Mvar`) of utility-scale solar and wind across 9 transmission corridors during midday light-load conditions induces reverse power flows and EHV line-charging surpluses that push northern and eastern 345 kV buses above the **1.05 p.u.** statutory limit.
- **100% Grid Voltage Restoration via Inductive Shunt Absorption:** Deploying coordinated inductive shunt compensation (`11 × 55 Mvar = 605 Mvar` total absorption) across overvoltage corridors suppresses peak bus voltages back inside the compliant **[0.95, 1.05] p.u.** operating envelope (0 statutory violations).
- **Clean-Energy Hosting Capacity Expansion (0 MW to 2,772 MW):** An 8-point parametric penetration sweep (0% to 140% scaling) quantifies the exact MW ceiling where unmitigated renewable generation breaches 1.05 p.u. and demonstrates the hosting-capacity headroom unlocked by reactive absorption.
- **Exhaustive N-1 Security Screening (All 34 Branches):** Automated single-line contingency analysis evaluates post-outage convergence, voltage limits (V<sub>min</sub> and V<sub>max</sub>), and thermal line loading across all 34 transmission lines, isolating radial and corridor bottlenecks prone to islanding or severe voltage deviations.

---

## System Architecture & Operating Scenarios

### IEEE 39-Bus New England Network Configuration

| Component / Layer | Specification | Engineering Role in Benchmark |
| :--- | :--- | :--- |
| **Benchmark Topology** | IEEE 39-Bus, 10-Machine, 60 Hz | Standard 345 kV New England transmission test system (Athay et al., 1979) |
| **Branches & Transformers** | 34 Transmission Lines, 12 Transformers | Meshed 345 kV transmission corridors & generator step-up units |
| **Synchronous AVR Schedule** | Clipped to `[1.005, 1.042] p.u.` (V<sub>slack</sub> = 1.015 p.u.) | Ensures a 100% compliant steady-state baseline inside `[0.95, 1.05] p.u.` |
| **Renewable Injection Nodes** | Buses `15, 16, 17, 21, 22, 23, 24, 26, 27` (9 corridors) | Distributed utility-scale wind/solar plants (`220 MW + j40 Mvar` nominal per bus) |
| **Inductive Shunt Reactors** | Buses `16, 17, 21, 22, 23, 24, 25, 26, 27, 28, 29` (11 buses) | Switched inductive absorption (55 Mvar per bus) targeting overvoltage corridors |

### Simulation Scenarios & Parametric Sweeps

| Case ID | Load Scaling | Added Renewable Generation | Shunt Compensation | Primary Phenomenon Evaluated |
| :--- | :---: | :---: | :---: | :--- |
| **`Base Case`** | 100% | 0 MW | Disabled | Healthy steady-state voltage profile (`0.95 ≤ V ≤ 1.05 p.u.`) |
| **`Midday RES (Unmitigated)`** | 65% | 1,980 MW (`9 × 220 MW`) | Disabled | Reverse power flow & light-load overvoltage hotspot formation |
| **`Midday RES (Mitigated)`** | 65% | 1,980 MW (`9 × 220 MW`) | 605 Mvar (`11 × 55 Mvar`) | Grid-wide voltage recovery via localized inductive reactive absorption |
| **`Hosting Capacity Sweep`** | 65% | 0 MW → 2,772 MW (0%–140%) | Compared (`Off` vs. `On`) | Maximum permissible renewable MW before breaching V<sub>max</sub> = 1.05 p.u. |
| **`N-1 Contingency Scan`** | 100% | Base dispatch (34 single-line outages) | Disabled | Post-contingency convergence, islanding detection, and severity ranking |

---

## Visual Results

### 1. Topological Overvoltage Hotspots & Grid-Wide Voltage Recovery
![Overvoltage Hotspots and Voltage Recovery](outputs/01.png)
*Left (A): Spatial distribution of midday overvoltage hotspots (V > 1.05 p.u.) across the IEEE 39-Bus network under 1,980 MW renewable injection at 65% load. Right (B): Bus-by-bus voltage profile comparing the compliant Base Case, Unmitigated High RES surge, and full voltage restoration following inductive shunt reactor deployment.*

### 2. Solar & Wind Hosting Capacity Gain (0 MW to 2,772 MW)
![Hosting Capacity Curve](outputs/02.png)
*Peak system bus voltage (V<sub>max</sub>) across 8 renewable penetration levels (0% to 140%) at 65% midday demand, contrasting unmitigated operation against coordinated 55 Mvar/corridor inductive compensation relative to the 1.05 p.u. statutory ceiling.*

### 3. Automated N-1 Contingency Screening (Top 10 Vulnerable Lines)
![N-1 Contingency Ranking](outputs/03.png)
*Severity ranking of the top 10 critical single-line transmission outages across all 34 IEEE 39-Bus lines, highlighting non-convergent radial splits (islanding) alongside post-contingency voltage excursions and thermal branch loadings.*

---

## Mathematical Formulation & Grid Parameters

### AC Nodal Power Balance & Statutory Voltage Envelope

At each bus `i = 1, ..., 39`, full AC Newton-Raphson power flow solves the coupled nonlinear active and reactive power balance equations:

```math
P_{G,i} + P_{\mathrm{RES},i} - P_{L,i} = \sum_{k=1}^{39} |V_i|\,|V_k|\left(G_{ik}\cos\theta_{ik} + B_{ik}\sin\theta_{ik}\right)
```

```math
Q_{G,i} + Q_{\mathrm{RES},i} - Q_{L,i} - Q_{\mathrm{shunt},i} = \sum_{k=1}^{39} |V_i|\,|V_k|\left(G_{ik}\sin\theta_{ik} - B_{ik}\cos\theta_{ik}\right)
```

Steady-state voltage compliance is enforced across all 39 buses within standard transmission operating limits (in p.u.):

```math
0.95 \le |V_i| \le 1.05, \qquad \forall i \in \{1, 2, \dots, 39\}
```

### N-1 Contingency Severity Index

Each single-branch outage `l = 1, ..., 34` is scored using a composite voltage-violation and thermal-overload metric (assigning `Severity = 100.0` if Newton-Raphson diverges due to network islanding or voltage collapse):

```math
\mathrm{Severity}(\ell) = 100 \left[ \max\left(0,\, V_{\max}^{(\ell)} - 1.05\right) + \max\left(0,\, 0.95 - V_{\min}^{(\ell)}\right) \right] + 0.25 \max\left(0,\, L_{\max}^{(\ell)} - 100\right)
```

### Tuned Study Parameters

| Parameter | Symbol | Value | Description |
| :--- | :---: | :---: | :--- |
| Statutory Voltage Limits | [V<sub>min</sub>, V<sub>max</sub>] | `[0.95, 1.05] p.u.` | Allowable steady-state transmission bus voltage window |
| Midday Light-Load Multiplier | α<sub>load</sub> | `0.65` | Scales active and reactive demand to 65% of nominal peak |
| Base Renewable Injection per Corridor | S<sub>RES</sub> | `220 MW + j40 Mvar` | Applied across 9 transmission buses (1,980 MW total at 100%) |
| Synchronous Generation Redispatch | α<sub>gen</sub> | `max(0.45, 1 − 0.25 × s)` | Displaces conventional thermal generation as renewable scale `s` rises |
| Inductive Shunt Absorption per Bus | Q<sub>shunt</sub> | `55.0 Mvar` | Deployed at 11 overvoltage corridor buses (605 Mvar total) |

---

## Repository Structure

```text
ieee-39-panda-power/
├── outputs/
│   ├── 01.png                          # Topological overvoltage map & 39-bus voltage recovery (300 DPI)
│   ├── 02.png                          # Renewable hosting capacity curve: 0 MW to 2,772 MW (300 DPI)
│   ├── 03.png                          # Automated N-1 contingency ranking: Top 10 lines (300 DPI)
│   ├── hosting_capacity_results.csv    # Solved peak voltage & violation counts across 8 RES levels
│   └── n1_contingency_ranking.csv      # Full 34-branch N-1 convergence, voltage & loading table
├── main.py                             # End-to-end AC power flow, hosting sweep, N-1 scan & plotting script
├── requirements.txt                    # Python package dependencies (pandapower, pandas, numpy, matplotlib)
├── .gitignore                          # Excludes virtual environments and Python cache artifacts
└── README.md                           # Project documentation and visual benchmark report
```

---

## Reproducibility & Quick Start

```bash
git clone [https://github.com/Rajubahardar/ieee-39-panda-power.git](https://github.com/Rajubahardar/ieee-39-panda-power.git)
cd ieee-39-panda-power
pip install -r requirements.txt
python main.py
```

### Exported Artifacts (`outputs/`)
- **`outputs/01.png`**, **`outputs/02.png`**, **`outputs/03.png`** — High-resolution (300 DPI) figures ready for technical reports and presentations.
- **`outputs/hosting_capacity_results.csv`** — Tabular sweep results (`res_scale_pct`, `total_res_mw`, `max_vm_unmitigated_pu`, `ov_buses_unmitigated`, `max_vm_mitigated_pu`, `ov_buses_mitigated`).
- **`outputs/n1_contingency_ranking.csv`** — Complete single-line outage security table (`branch`, `converged`, `max_vm_pu`, `min_vm_pu`, `max_loading_pct`, `severity_score`).

---

## Citation

```bibtex
@misc{bahardar2026ieee39pandapower,
  author       = {Bahardar, Raju},
  title        = {Midday Renewable Overvoltage Mitigation and N-1 Contingency Benchmark on the IEEE 39-Bus Grid},
  year         = {2026},
  howpublished = {\url{[https://github.com/Rajubahardar/ieee-39-panda-power](https://github.com/Rajubahardar/ieee-39-panda-power)}},
  note         = {Python and pandapower AC Power Flow Benchmark Suite}
}
```

### Benchmark Reference
- T. Athay, R. Podmore, and S. Virmani, *"A Practical Method for the Direct Analysis of Transient Stability,"* IEEE Transactions on Power Apparatus and Systems, vol. PAS-98, no. 2, pp. 573–584, Mar. 1979.

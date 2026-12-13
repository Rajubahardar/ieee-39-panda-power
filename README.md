# Mitigating Midday Renewable Overvoltages on the IEEE 39-Bus New England Grid

A clean, reproducible power-systems engineering study built in Python with **pandapower** on the **IEEE 39-Bus (10-Machine) New England 345 kV Test System** (Athay et al., *IEEE Trans. Power App. Syst.*, 1979).

## Quick Start

```bash
pip install -r requirements.txt
python main.py
```

## Outputs (`outputs/`)
- `01.png` â€” Side-by-side topological overvoltage hotspot map and 39-bus voltage recovery profile (300 DPI).
- `02.png` â€” Renewable hosting capacity curve (`0 MW` to `2,772 MW`) with and without inductive shunt compensation.
- `03.png` â€” Automated N-1 contingency ranking across all 34 transmission lines.
- `LINKEDIN_POST.txt` â€” Ready-to-publish LinkedIn post pre-filled with the exact solved power flow metrics.


# Asset Inventory & Drift Detection Tool

This project is a Python-based asset inventory and continuous monitoring tool designed to support Governance, Risk, and Compliance (GRC) and NIST RMF practices.

It automates system discovery and combines it with governance metadata to produce audit-ready Excel reports.

---

## Features

- Automated host inventory (OS, CPU, RAM, disk)
- Network interface discovery
- Installed software enumeration (macOS)
- Governance metadata via JSON profile
- Baseline creation and drift detection
- Risk-aware change reporting
- Excel-based audit-ready output

---

## Why This Project Matters

Asset management and continuous monitoring are foundational requirements in security frameworks such as NIST RMF and NIST 800-53.

This tool demonstrates:
- Separation of technical discovery from governance context
- Detection of system boundary changes (e.g., external storage)
- Configuration drift monitoring over time
- Risk-based prioritization of changes

---

## Technologies Used

- Python 3
- psutil
- openpyxl
- macOS system_profiler
- JSON for governance metadata

---

## How It Works (High Level)

1. Collects system inventory automatically
2. Loads governance metadata from a JSON profile
3. Creates or loads a baseline snapshot
4. Compares current state to baseline
5. Generates an Excel report with detected changes

---

## Example Use Cases

- GRC / RMF practice labs
- Asset inventory and configuration monitoring
- Demonstrating continuous monitoring concepts
- Entry-level cybersecurity and risk analysis portfolios

---

## Disclaimer

This tool is intended for educational and personal lab use only.  
It performs local system inventory and does not monitor network traffic or exfiltrate data.

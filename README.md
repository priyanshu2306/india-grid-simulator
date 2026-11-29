# India Grid & Emissions Workbench

An interactive stock-and-flow simulator for India's power sector (2025–2040). It projects installed capacity, electricity generation, supply gaps, and power-sector CO₂ emissions across different capacity addition, coal policy, and demand growth scenarios.

**Live app:** https://india-grid-simulator.vercel.app

---

## How It Works

1. **Calibration (`notebooks/01_data_calibration.ipynb`)**
   - Uses historical generation, capacity, and emissions data from Ember's India Yearly Electricity dataset (2019–2024).
   - Computes 2024 starting capacities (anchored at **1,804.4 BU** demand), 3-year rolling average additions (`GW/yr`), empirical capacity utilization factors (`CUF`), and IPCC lifecycle emission factors per fuel, exported to `output/modelData.json`.

2. **Simulation (`frontend/src/utils/simulateGrid.js`)**
   - Runs annual stock-and-flow calculations directly in the browser from 2025 to 2040:
     - **Capacity:** `Capacity(t) = max(0, Capacity(t-1) + ΔCapacity)`
     - **Generation (BU):** `Capacity(t) × (CUF / 100) × 8.76`
     - **Emissions & Intensity:** Sums fuel-level `MT CO₂` and derives grid carbon intensity (`gCO₂/kWh`) and supply-demand gap (`BU`).

---

## Features

- **Scenario Presets:** Compare *Baseline (2022–24 Pace)*, *Accelerated Clean*, *Rapid Coal Phase-Down*, and *High-Demand Surge*.
- **Interactive Controls:** Tune annual demand growth (`3.5%–8.0%/yr`), individual fuel additions/retirements (`GW/yr`), coal phase-down shortcuts, and renewable CUF storage boosts.
- **Visualizations & Export:** Inspect **CO₂ Trajectory**, **Generation vs. Demand**, and **Installed Capacity Mix**, share custom scenarios via URL parameters, or download the 16-year projection table as CSV.

---



# Industrial Enzymatic Reaction Tank: Sliding Mesh and PBM Simulation

> **First-release contents:** reaction tank geometry, startup-phase results, and a reproducible post-processing workflow. Model parameters and solver files will be added in subsequent releases.

## Project Overview

This project uses **ANSYS Fluent sliding mesh and the population balance model (PBM)** to simulate gas–liquid flow and the volumetric mass transfer coefficient \(k_La\) in an industrial-scale stirred enzymatic reaction tank.

The tank is **10 m high**, with a **1.7 m radius** and a **3.4 m diameter**. Whether the 10 m refers to the total tank height, the cylindrical section height, or the working liquid level will be clarified in the geometry documentation.

The current release includes the initial and simplified STEP geometries, transient field animations, raw kLa output, and scripts for data conversion, checking, and plotting. These materials are intended to present the results and make the post-processing workflow reusable.

## Startup-Phase Results

The original report contains **301 records**, with time-step indices from 0 to 300, a flow time range of **0–3 s**, and a time interval of **0.01 s**. During this startup process, the reported kLa value increases from 0 to **0.05700247276581507**, showing the trend during the startup phase.

The current curve focuses on the **0–3 s startup phase**. In a later version, a longer time series can be used to analyze steady operating conditions, and the report units and averaging method can be added after the Fluent report settings are documented.

![Startup-phase kLa curve](results/figures/kla_startup_curve.png)

## Running Post-Processing

Python 3.10 or higher is recommended. Run the following commands from the repository root:

```bash
python -m pip install -r requirements.txt
python scripts/process_kla.py

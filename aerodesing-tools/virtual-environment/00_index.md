# AeroSandbox Beginner Guide

A hands-on guide to designing and optimizing aircraft in Python with **AeroSandbox**.
Every code block in this guide was run on **AeroSandbox 4.6.2** and uses the new
AeroSandbox 5 argument names (`alpha_deg`, `twist_deg`, ...), so it should run without warnings.

## Chapters

| # | File | What you learn |
|---|------|----------------|
| 1 | [01_introduction.md](01_introduction.md) | What AeroSandbox is, how it thinks, setup check |
| 2 | [02_numpy_and_conventions.md](02_numpy_and_conventions.md) | `aerosandbox.numpy`, units, naming rules |
| 3 | [03_airfoils.md](03_airfoils.md) | Airfoils, coordinates, NeuralFoil polars |
| 4 | [04_geometry.md](04_geometry.md) | Wings, tails, fuselages, airplanes |
| 5 | [05_atmosphere_operating_point.md](05_atmosphere_operating_point.md) | Atmosphere, flight condition, Re, Mach |
| 6 | [06_aerodynamic_analysis.md](06_aerodynamic_analysis.md) | AeroBuildup, VLM, polars, stability |
| 7 | [07_optimization_basics.md](07_optimization_basics.md) | `asb.Opti`: variables, constraints, objective |
| 8 | [08_mini_project_uav_wing.md](08_mini_project_uav_wing.md) | Full design: minimum-power UAV wing |
| 9 | [09_troubleshooting_reference.md](09_troubleshooting_reference.md) | Common errors, cheat sheet, links |

## How to use it

1. Activate the environment (see `README.txt`) or pick the **Python (AeroSandbox)** kernel.
2. Read the chapters in order; 1–6 are analysis, 7–8 are optimization.
3. Copy each code block into a notebook cell and run it. Then change numbers and re-run:
   that is where the learning happens.
4. Each chapter ends with short exercises.

## Prerequisites

- Basic Python (variables, functions, lists, dictionaries).
- Basic aerodynamics: lift, drag, CL, CD, Reynolds number, aspect ratio.

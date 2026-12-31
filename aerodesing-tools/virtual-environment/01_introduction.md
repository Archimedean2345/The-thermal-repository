# Chapter 1 — Introduction

## 1.1 What is AeroSandbox?

AeroSandbox (ASB) is a Python library for **aircraft design optimization**, created by
Peter Sharpe (MIT). It bundles in one place:

- **Geometry**: airfoils, wings, fuselages, complete airplanes.
- **Aerodynamics**: fast physics-based models (AeroBuildup), vortex lattice (VLM),
  lifting line, and NeuralFoil (a neural network trained on XFoil).
- **Atmosphere, propulsion, structures, weights**: simplified engineering models.
- **An optimizer** (`asb.Opti`) that can tune *all of the above at once*.

## 1.2 The core idea: describe, constrain, optimize

Traditional design is a loop: guess geometry → analyze → tweak → analyze again.
AeroSandbox turns that loop into a single mathematical problem:

```
Describe the airplane    ->  design variables  (span, chord, speed, ...)
Say what must hold       ->  constraints       (lift = weight, CL < 1.2, ...)
Say what should be best  ->  objective         (minimize drag, power, mass, ...)
```

The solver then finds the design that satisfies every constraint with the best objective.
It can do this quickly because every model in ASB is **differentiable**: under the hood it
uses CasADi to compute exact gradients automatically, so even problems with thousands of
variables solve in seconds.

## 1.3 Two ways to use the library

| Mode | You give | You get | Example |
|------|----------|---------|---------|
| **Analysis** | A fixed design | Its performance | "What is CL and CD of this wing at 5°?" |
| **Optimization** | Free variables + goals | The best design | "Which span and chord minimize drag for 5 kg?" |

Chapters 3–6 cover analysis. Chapters 7–8 cover optimization. The same code works for both:
replace a number by an optimization variable and the analysis becomes a design problem.

## 1.4 Main building blocks

```
asb.Airfoil            -> 2D section shape + NeuralFoil aerodynamics
asb.WingXSec           -> one cross-section of a wing (position, chord, twist, airfoil)
asb.Wing               -> list of WingXSecs
asb.FuselageXSec       -> one cross-section of a fuselage
asb.Fuselage           -> list of FuselageXSecs
asb.Airplane           -> wings + fuselages + reference point
asb.Atmosphere         -> air properties vs altitude
asb.OperatingPoint     -> flight condition (velocity, alpha, beta, atmosphere)
asb.AeroBuildup / asb.VortexLatticeMethod / asb.LiftingLine -> aerodynamic solvers
asb.Opti               -> the optimizer
```

## 1.5 Setup check

Run this in a notebook cell with the **Python (AeroSandbox)** kernel:

```python
import aerosandbox as asb
import aerosandbox.numpy as np

print("AeroSandbox", asb.__version__)

af = asb.Airfoil("naca0012")
aero = af.get_aero_from_neuralfoil(alpha_deg=5, Re=1e6)
print(f"NACA 0012 @ 5 deg: CL = {aero['CL']:.3f}, CD = {aero['CD']:.4f}")
```

Expected: `CL ≈ 0.553`, `CD ≈ 0.0085`. If you get that, you are ready.

## Exercises

1. Change the angle to 0° and 10°. Is CL roughly linear in alpha? What is the slope per degree?
2. Change `Re` to `1e5`. What happens to CD, and why?

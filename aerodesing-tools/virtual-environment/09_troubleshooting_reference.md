# Chapter 9 — Troubleshooting and reference

## 9.1 Common warnings and errors

| Message | Cause | Fix |
|---------|-------|-----|
| `AeroSandboxFutureWarning: the argument alpha is now alpha_deg` | Old argument name | Rename as the message says (`alpha_deg`, `twist_deg`, `beta_deg`) |
| `DeprecationWarning: This result is now a float ... needs no index` | `aero["CL"][0]` on a scalar result | Drop `[0]` |
| `ModuleNotFoundError: No module named 'aerosandbox'` | Wrong environment or kernel | Activate `.venv` / pick kernel "Python (AeroSandbox)" |
| `Activate.ps1 cannot be loaded ... scripts disabled` | PowerShell execution policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| Solver: `Infeasible_Problem_Detected` | Constraints cannot all hold | Loosen bounds/limits; check units |
| Solver: `Maximum_Iterations_Exceeded` | Bad initial guess or unbounded variable | Add bounds, better `init_guess`, `verbose=True` |
| `TypeError` mentioning `MX` or `SX` | Plain `numpy` or `if` used on an Opti variable | Use `aerosandbox.numpy`, `np.where`, `np.softmax` |
| `unsupported operand type(s) for ^` | `^` is XOR in Python | Use `**` for powers |

## 9.2 Cheat sheet

```python
import aerosandbox as asb
import aerosandbox.numpy as np

# Airfoil
af = asb.Airfoil("naca2412")
a = af.get_aero_from_neuralfoil(alpha_deg=5, Re=5e5, mach=0.05)   # CL, CD, CM ...

# Geometry
xsec = asb.WingXSec(xyz_le=[0, 0, 0], chord=0.3, twist_deg=0, airfoil=af)
wing = asb.Wing(symmetric=True, xsecs=[xsec, ...]).translate([dx, dy, dz])
fus  = asb.Fuselage(xsecs=[asb.FuselageXSec(xyz_c=[x, 0, 0], radius=r), ...])
ap   = asb.Airplane(xyz_ref=[x_cg, 0, 0], wings=[...], fuselages=[...])
wing.area(); wing.span(); wing.aspect_ratio(); wing.mean_aerodynamic_chord()
ap.draw_three_view()

# Condition
atm = asb.Atmosphere(altitude=0)
op  = asb.OperatingPoint(atmosphere=atm, velocity=20, alpha_deg=4, beta_deg=0)
op.dynamic_pressure(); op.reynolds(reference_length=c); op.mach()

# Analysis
r = asb.AeroBuildup(airplane=ap, op_point=op).run()                 # CL CD Cm L D ...
s = asb.AeroBuildup(airplane=ap, op_point=op).run_with_stability_derivatives()  # Cma, x_np ...
v = asb.VortexLatticeMethod(airplane=ap, op_point=op).run()

# Optimization
opti = asb.Opti()
x = opti.variable(init_guess=1, lower_bound=0, upper_bound=10)
opti.subject_to([...]); opti.minimize(...)        # or opti.maximize(...)
sol = opti.solve(verbose=False); sol(x); sol(ap)
```

## 9.3 Fidelity: know what you are trusting

| Model | Good for | Be careful with |
|-------|----------|-----------------|
| NeuralFoil | 2D polars, Re 1e4–1e7 | Deep stall (`analysis_confidence` low), very thin/odd shapes |
| AeroBuildup | Conceptual design, optimization | Detailed interference, high sweep, transonic |
| VLM | Lift distribution, induced drag, moments | Viscous drag (not included), stall |

ASB is a **conceptual and preliminary design** tool. Validate final designs with
CFD (e.g. your OpenFOAM/Fluent experience) or wind tunnel/flight tests.

## 9.4 Where to go next

- Official repository and README: https://github.com/peterdsharpe/AeroSandbox
- Tutorials (notebooks, in the repo's `tutorial/` folder): start with optimization,
  then geometry, aerodynamics and the full aircraft design examples.
- NeuralFoil: https://github.com/peterdsharpe/NeuralFoil
- Peter Sharpe's MIT thesis (AeroSandbox's theory): search "Sharpe AeroSandbox thesis MIT".

When the library and this guide disagree, **the library's warnings win**: follow them.

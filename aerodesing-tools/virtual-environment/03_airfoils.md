# Chapter 3 — Airfoils

## 3.1 Creating an airfoil

```python
import aerosandbox as asb
import aerosandbox.numpy as np
import matplotlib.pyplot as plt

af = asb.Airfoil("naca2412")       # NACA 4-digit: generated analytically
print(af.coordinates.shape)        # (n_points, 2): x/c, y/c
print("Max thickness:", af.max_thickness())
```

Names that work out of the box:

- Any **NACA 4-digit** (`"naca0012"`, `"naca4415"`, ...).
- Hundreds of airfoils from the UIUC database by name (`"e423"`, `"sd7037"`, `"clarky"`, ...).
- Your own coordinates: `asb.Airfoil(name="mine", coordinates=xy_array)`
  or a `.dat` file path: `asb.Airfoil(name="mine", coordinates="my_airfoil.dat")`.

## 3.2 Drawing it

```python
af.draw()                          # opens a matplotlib plot
```

## 3.3 Aerodynamics with NeuralFoil

NeuralFoil is a neural network trained on millions of XFoil runs. It gives XFoil-like results
in milliseconds and never "fails to converge".

```python
alphas = np.linspace(-5, 15, 21)
aero = af.get_aero_from_neuralfoil(alpha_deg=alphas, Re=5e5, mach=0.05)

print(list(aero.keys())[:10])
# main outputs: CL, CD, CM, analysis_confidence, Top_Xtr, Bot_Xtr, mach_crit
# (the rest of the keys are boundary-layer details)

LD = aero["CL"] / aero["CD"]
i = np.argmax(LD)
print(f"Best L/D = {LD[i]:.1f} at alpha = {alphas[i]:.1f} deg")
```

`analysis_confidence` (0 to 1) tells you how much to trust the result. Values below ~0.5
usually mean deep stall or very unusual conditions.

## 3.4 Plotting a polar

```python
fig, ax = plt.subplots(1, 3, figsize=(13, 4))
ax[0].plot(alphas, aero["CL"]);        ax[0].set(xlabel="alpha [deg]", ylabel="CL")
ax[1].plot(aero["CD"], aero["CL"]);    ax[1].set(xlabel="CD", ylabel="CL")
ax[2].plot(alphas, LD);                ax[2].set(xlabel="alpha [deg]", ylabel="L/D")
for a in ax: a.grid(alpha=0.3)
plt.tight_layout(); plt.show()
```

## 3.5 Comparing airfoils and Reynolds numbers

```python
for name in ["naca0012", "naca2412", "sd7037"]:
    a = asb.Airfoil(name).get_aero_from_neuralfoil(alpha_deg=alphas, Re=2e5)
    plt.plot(alphas, a["CL"] / a["CD"], label=name)
plt.xlabel("alpha [deg]"); plt.ylabel("L/D"); plt.legend(); plt.grid(alpha=0.3); plt.show()
```

```python
for Re in [1e5, 3e5, 1e6]:
    a = af.get_aero_from_neuralfoil(alpha_deg=alphas, Re=Re)
    plt.plot(alphas, a["CL"] / a["CD"], label=f"Re = {Re:.0e}")
plt.xlabel("alpha [deg]"); plt.ylabel("L/D"); plt.legend(); plt.grid(alpha=0.3); plt.show()
```

## Exercises

1. Find which of `naca0012`, `naca2412`, `naca4412` has the highest max L/D at Re = 3e5.
2. Plot CM vs alpha for a symmetric and a cambered airfoil. What is different?
3. At what Re does `sd7037` lose most of its performance? (Try 5e4 to 5e5.)

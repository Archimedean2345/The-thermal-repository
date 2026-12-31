# Chapter 6 — Aerodynamic analysis

This chapter uses the airplane from Chapter 4. Run this setup cell first:

```python
import aerosandbox as asb
import aerosandbox.numpy as np
import matplotlib.pyplot as plt

af, tail_af = asb.Airfoil("naca2412"), asb.Airfoil("naca0010")

wing = asb.Wing(name="Main wing", symmetric=True, xsecs=[
    asb.WingXSec(xyz_le=[0.00, 0.0, 0.00], chord=0.30, twist_deg=2, airfoil=af),
    asb.WingXSec(xyz_le=[0.05, 1.0, 0.05], chord=0.18, twist_deg=0, airfoil=af)])
htail = asb.Wing(name="HT", symmetric=True, xsecs=[
    asb.WingXSec(xyz_le=[0.00, 0.0, 0], chord=0.15, airfoil=tail_af),
    asb.WingXSec(xyz_le=[0.02, 0.3, 0], chord=0.10, airfoil=tail_af)]).translate([1.0, 0, 0])
vtail = asb.Wing(name="VT", xsecs=[
    asb.WingXSec(xyz_le=[0.00, 0, 0.0], chord=0.15, airfoil=tail_af),
    asb.WingXSec(xyz_le=[0.05, 0, 0.2], chord=0.08, airfoil=tail_af)]).translate([1.0, 0, 0])
fuselage = asb.Fuselage(name="Fus", xsecs=[asb.FuselageXSec(xyz_c=[x, 0, 0], radius=r)
    for x, r in zip([-0.2, -0.1, 0.2, 0.8, 1.2], [0.0, 0.04, 0.05, 0.03, 0.01])])

airplane = asb.Airplane(name="Demo", xyz_ref=[0.08, 0, 0],
                        wings=[wing, htail, vtail], fuselages=[fuselage])
atm = asb.Atmosphere(altitude=540)
```

## 6.1 Which solver?

| Solver | Speed | Captures | Use it for |
|--------|-------|----------|------------|
| `AeroBuildup` | Very fast | Lift, induced + profile + fuselage drag, moments, stall (approx.) | **Default choice**, and inside optimization |
| `VortexLatticeMethod` | Medium | Detailed lift distribution, induced drag; **no viscous drag** | Checking spanwise loading, unusual planforms |
| `LiftingLine` | Fast | Lift distribution + viscous drag from NeuralFoil | Straight, high-AR wings |

Start with AeroBuildup. Use VLM to cross-check lift and moments.

## 6.2 One flight condition

```python
op = asb.OperatingPoint(atmosphere=atm, velocity=20, alpha_deg=4)

aero = asb.AeroBuildup(airplane=airplane, op_point=op).run()

print(f"CL = {aero['CL']:.3f}   CD = {aero['CD']:.4f}   Cm = {aero['Cm']:.3f}")
print(f"L  = {aero['L']:.1f} N  D  = {aero['D']:.2f} N   L/D = {aero['L'] / aero['D']:.1f}")
print(f"Induced drag = {aero['D_induced']:.2f} N, profile drag = {aero['D_profile']:.2f} N")
```

Lift of ≈ 79 N means this airplane can carry about 8 kg at 20 m/s and 4°.

## 6.3 Cross-check with VLM

```python
vlm = asb.VortexLatticeMethod(airplane=airplane, op_point=op,
                              spanwise_resolution=8, chordwise_resolution=4).run()
print(f"VLM: CL = {vlm['CL']:.3f}  CD = {vlm['CD']:.4f} (induced only)")
```

VLM gives a lower CD because it does not include skin friction. Differences of 10–15% in CL
between methods are normal at this level of fidelity.

## 6.4 A full polar in one call

```python
alphas = np.linspace(-4, 12, 17)
ops = asb.OperatingPoint(atmosphere=atm, velocity=20, alpha_deg=alphas)
polar = asb.AeroBuildup(airplane=airplane, op_point=ops).run()

LD = polar["CL"] / polar["CD"]
print(f"Max L/D = {LD.max():.1f} at alpha = {alphas[np.argmax(LD)]:.1f} deg")

fig, ax = plt.subplots(1, 3, figsize=(13, 4))
ax[0].plot(alphas, polar["CL"]);      ax[0].set(xlabel="alpha [deg]", ylabel="CL")
ax[1].plot(polar["CD"], polar["CL"]); ax[1].set(xlabel="CD", ylabel="CL")
ax[2].plot(alphas, polar["Cm"]);      ax[2].set(xlabel="alpha [deg]", ylabel="Cm")
for a in ax: a.grid(alpha=0.3)
plt.tight_layout(); plt.show()
```

## 6.5 Static stability

```python
stab = asb.AeroBuildup(airplane=airplane, op_point=op).run_with_stability_derivatives()

x_np = stab["x_np"]                                  # neutral point [m]
SM = (x_np - airplane.xyz_ref[0]) / airplane.c_ref   # static margin
print(f"Cm_alpha = {stab['Cma']:.3f} /rad,  neutral point = {x_np:.3f} m,  static margin = {SM:.1%}")
```

- `Cma < 0` → pitch-stable.
- Static margin of 5–15% of the MAC is a typical target. Move `xyz_ref` (the CG)
  or the tail to adjust it.
- This demo airplane gives ≈ 48%: very stable but sluggish and with high trim drag.
  Moving the CG aft toward ~0.17 m brings it near 10% (try it in Exercise 4).

## Exercises

1. Find the angle of attack where L equals the weight of a 6 kg airplane at 20 m/s (sweep alpha).
2. Remove the horizontal tail. What happens to `Cma` and the static margin?
3. Compare AeroBuildup and VLM CL over the full polar on one plot.
4. Find the `xyz_ref` x-position that gives a 10% static margin.

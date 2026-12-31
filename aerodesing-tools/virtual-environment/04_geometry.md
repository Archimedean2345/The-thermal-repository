# Chapter 4 — Geometry: wings, fuselages, airplanes

## 4.1 Coordinate system

AeroSandbox uses the **geometry axes**:

- **x**: backwards (nose to tail)
- **y**: to the right wing
- **z**: up

Positions are in meters. `xyz_le` is the position of a section's **leading edge**.

## 4.2 A wing is a list of cross-sections

Each `WingXSec` is one "slice" of the wing. ASB connects consecutive slices with straight lines.

```python
import aerosandbox as asb
import aerosandbox.numpy as np
import matplotlib.pyplot as plt

af = asb.Airfoil("naca2412")

wing = asb.Wing(
    name="Main wing",
    symmetric=True,                     # mirror across y = 0 -> full wing
    xsecs=[
        asb.WingXSec(xyz_le=[0.00, 0.0, 0.00], chord=0.30, twist_deg=2, airfoil=af),  # root
        asb.WingXSec(xyz_le=[0.05, 1.0, 0.05], chord=0.18, twist_deg=0, airfoil=af),  # tip
    ],
)

print(f"Area      = {wing.area():.3f} m2")
print(f"Span      = {wing.span():.3f} m")
print(f"AR        = {wing.aspect_ratio():.2f}")
print(f"MAC       = {wing.mean_aerodynamic_chord():.3f} m")
```

What each tip coordinate does:

- `x = 0.05` → the tip is 5 cm aft of the root: **sweep**.
- `y = 1.0` → half-span 1 m, so full span ≈ 2 m (symmetric).
- `z = 0.05` → the tip is 5 cm higher: **dihedral**.
- `twist_deg` → washout: root at 2°, tip at 0°.

Add more `WingXSec`s for kinks, winglets or elliptical-like shapes.

## 4.3 Tails

Tails are just wings. Build them at the origin, then move them with `.translate()`:

```python
tail_af = asb.Airfoil("naca0010")

htail = asb.Wing(
    name="Horizontal tail",
    symmetric=True,
    xsecs=[
        asb.WingXSec(xyz_le=[0.00, 0.0, 0], chord=0.15, airfoil=tail_af),
        asb.WingXSec(xyz_le=[0.02, 0.3, 0], chord=0.10, airfoil=tail_af),
    ],
).translate([1.0, 0, 0])

vtail = asb.Wing(
    name="Vertical tail",
    symmetric=False,                    # a single fin: no mirror
    xsecs=[
        asb.WingXSec(xyz_le=[0.00, 0, 0.0], chord=0.15, airfoil=tail_af),
        asb.WingXSec(xyz_le=[0.05, 0, 0.2], chord=0.08, airfoil=tail_af),  # grows in z
    ],
).translate([1.0, 0, 0])
```

## 4.4 Fuselage

A fuselage is a list of circular (or rounded-square) cross-sections along x:

```python
stations = [-0.20, -0.10, 0.20, 0.80, 1.20]     # x positions [m]
radii    = [ 0.00,  0.04, 0.05, 0.03, 0.01]     # radius at each station [m]

fuselage = asb.Fuselage(
    name="Fuselage",
    xsecs=[asb.FuselageXSec(xyz_c=[x, 0, 0], radius=r) for x, r in zip(stations, radii)],
)
```

`xyz_c` is the **center** of each section.

## 4.5 Assembling the airplane

```python
airplane = asb.Airplane(
    name="Demo",
    xyz_ref=[0.08, 0, 0],               # reference point for moments (~ center of gravity)
    wings=[wing, htail, vtail],
    fuselages=[fuselage],
)

print("S_ref =", airplane.s_ref, "c_ref =", airplane.c_ref, "b_ref =", airplane.b_ref)

airplane.draw_three_view()              # top, front, side views (matplotlib)
```

The reference area, chord and span come from the **first wing** in the list, so put the main
wing first. `airplane.draw()` gives an interactive 3D view (may need extra packages).

## Exercises

1. Give the main wing 5° of dihedral using `z = 1.0 * np.tan(np.radians(5))` for the tip.
2. Add a third section to make a wing with a constant-chord center panel and a tapered outer panel.
3. Move the horizontal tail to x = 1.2 m and redraw the three-view.

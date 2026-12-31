# Chapter 5 — Atmosphere and operating point

## 5.1 Atmosphere

```python
import aerosandbox as asb
import aerosandbox.numpy as np

atm = asb.Atmosphere(altitude=540)      # meters; 540 m ~ Monterrey

print(f"rho = {atm.density():.4f} kg/m3")
print(f"T   = {atm.temperature():.2f} K")
print(f"a   = {atm.speed_of_sound():.2f} m/s")
print(f"mu  = {atm.dynamic_viscosity():.3e} Pa*s")
```

The default model is the International Standard Atmosphere (ISA). `altitude` can also be an array:

```python
h = np.linspace(0, 10000, 6)
print(asb.Atmosphere(altitude=h).density())
```

## 5.2 Operating point: the flight condition

```python
op = asb.OperatingPoint(
    atmosphere=atm,
    velocity=20,        # m/s, true airspeed
    alpha_deg=4,        # angle of attack
    beta_deg=0,         # sideslip
)

print(f"q    = {op.dynamic_pressure():.1f} Pa")
print(f"Re   = {op.reynolds(reference_length=0.25):.0f}   (chord 0.25 m)")
print(f"Mach = {op.mach():.3f}")
```

`velocity` and `alpha_deg` also accept arrays, which is how you run sweeps in Chapter 6.

## 5.3 Why this matters

- **Reynolds number** drives airfoil drag (Chapter 3). Small UAVs fly at Re ≈ 1e5–5e5,
  where airfoils behave very differently than on airliners.
- **Dynamic pressure** turns coefficients into forces: L = q · S · CL.
- **Altitude** changes density: the same airplane needs more speed or more CL to fly high.

## Exercises

1. At what speed does a wing with S = 0.5 m², CL = 0.8 lift 5 kg at sea level? And at 2,500 m?
2. Plot Reynolds number (chord 0.25 m) vs speed from 5 to 40 m/s.

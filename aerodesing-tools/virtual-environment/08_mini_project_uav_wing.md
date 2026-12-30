# Chapter 8 — Mini project: minimum-power UAV wing

## 8.1 The problem

Design the wing of a small electric UAV for **maximum endurance**, which means
**minimum power required** P = D · V.

- Payload 1.5 kg + fixed systems 0.8 kg.
- Wing mass grows with its area: 2 kg/m² (simple assumption).
- Fuselage drag: CD·A = 0.01 m² (assumed).
- Airfoil SD7037 (a classic low-Re sailplane airfoil).
- Design freedom: span, root chord, taper, speed, angle of attack.
- Limits: span ≤ 3 m, CL ≤ 1.0 (stall margin), AR (span/root chord) ≤ 15.

This is where optimization shines: a bigger wing lifts more efficiently but weighs more,
which needs more lift. The optimizer balances it all at once.

## 8.2 The code

```python
import aerosandbox as asb
import aerosandbox.numpy as np

# ---------------- Fixed data ----------------
g = 9.81
m_payload, m_systems = 1.5, 0.8          # kg
wing_areal_mass = 2.0                    # kg/m2  (assumed)
CDA_fuselage = 0.01                      # m2     (assumed)
af = asb.Airfoil("sd7037")
atm = asb.Atmosphere(altitude=540)

opti = asb.Opti()

# ---------------- Design variables ----------------
span  = opti.variable(init_guess=2.0,  lower_bound=0.5, upper_bound=3.0)
root  = opti.variable(init_guess=0.25, lower_bound=0.08)
taper = opti.variable(init_guess=0.6,  lower_bound=0.3, upper_bound=1.0)
V     = opti.variable(init_guess=15,   lower_bound=8,   upper_bound=30)
alpha = opti.variable(init_guess=4,    lower_bound=-5,  upper_bound=12)

# ---------------- Geometry ----------------
tip = root * taper
wing = asb.Wing(symmetric=True, xsecs=[
    asb.WingXSec(xyz_le=[0, 0, 0],                         chord=root, airfoil=af),
    asb.WingXSec(xyz_le=[0.25 * (root - tip), span / 2, 0], chord=tip,  airfoil=af),  # straight quarter-chord
])
airplane = asb.Airplane(wings=[wing])

# ---------------- Weights ----------------
S = wing.area()
m_total = m_payload + m_systems + wing_areal_mass * S
W = m_total * g

# ---------------- Aerodynamics ----------------
op = asb.OperatingPoint(atmosphere=atm, velocity=V, alpha_deg=alpha)
aero = asb.AeroBuildup(airplane=airplane, op_point=op).run()
D_fuselage = 0.5 * atm.density() * V**2 * CDA_fuselage
D = aero["D"] + D_fuselage
P = D * V                                # power required [W]

# ---------------- Constraints and objective ----------------
opti.subject_to([
    aero["L"] == W,                      # steady level flight
    aero["CL"] <= 1.0,                   # stall margin
    span / root <= 15,                   # structural limit
])
opti.minimize(P)

sol = opti.solve(verbose=False)

# ---------------- Results ----------------
for name, val, unit in [
    ("Span", span, "m"), ("Root chord", root, "m"), ("Taper", taper, "-"),
    ("Wing area", S, "m2"), ("Total mass", m_total, "kg"),
    ("Speed", V, "m/s"), ("Alpha", alpha, "deg"), ("CL", aero["CL"], "-"),
    ("L/D", aero["L"] / D, "-"), ("Power required", P, "W"),
]:
    print(f"{name:<16}{sol(val):>10.3f}  {unit}")
```

Expected (approximately):

```
Span                 3.000  m
Root chord           0.271  m
Taper                0.445  -
Wing area            0.587  m2
Total mass           3.474  kg
Speed                9.995  m/s
Alpha                7.428  deg
CL                   1.000  -
L/D                 18.118  -
Power required      18.798  W
```

## 8.3 Reading the answer

- **Span = 3.0 m**: it hit its upper bound. Longer is better for induced drag, so this limit
  (hangar, transport, structure) drives the design. Relaxing it is the most valuable change.
- **CL = 1.0**: also active. Minimum power wants slow flight at high CL; the stall margin stops it.
- **Taper ≈ 0.45**: close to the classic value for a near-elliptical lift distribution.
- **~19 W at the propeller shaft**. With propeller and motor efficiencies (~0.6 combined),
  battery power is ~31 W. A 50 Wh pack gives roughly 1.5 h of endurance.

Active constraints are the most important output of an optimization: they tell you
**which requirement is costing you performance**.

## 8.4 Extend it

1. **Trade study**: loop `span upper_bound` over 2.0, 2.5, 3.0, 3.5 m and plot power vs span limit.
2. **Endurance directly**: add battery mass as a variable, battery energy = 150 Wh/kg × mass,
   and maximize endurance = energy / (P / 0.6).
3. **Add a tail** and require a static margin of 10% (Chapter 6.5) as a constraint.
4. **Altitude**: re-run at 2,500 m. How much do speed and power change?

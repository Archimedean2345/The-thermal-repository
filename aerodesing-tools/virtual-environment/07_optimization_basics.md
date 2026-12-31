# Chapter 7 — Optimization with `asb.Opti`

## 7.1 The recipe

Every optimization problem has the same four steps:

```python
opti = asb.Opti()                          # 1. create the problem
x = opti.variable(init_guess=...)          # 2. design variables
opti.subject_to(...)                       # 3. constraints  ("what must hold")
opti.minimize(...)                         # 4. objective    ("what should be best")
sol = opti.solve()                         # solve
print(sol(x))                              # read the optimal value
```

`opti.variable(...)` is **not a number**: it is a symbol. Everything you compute from it is a
formula, and the solver (IPOPT) uses the exact gradients of that formula to find the optimum.
`sol(anything)` evaluates any variable or expression at the solution.

## 7.2 First example: the Rosenbrock function

A classic test with its minimum at x = 1, y = 1:

```python
import aerosandbox as asb
import aerosandbox.numpy as np

opti = asb.Opti()
x = opti.variable(init_guess=0)
y = opti.variable(init_guess=0)

opti.minimize((1 - x)**2 + 100 * (y - x**2)**2)

sol = opti.solve(verbose=False)            # verbose=True prints the solver log
print(sol(x), sol(y))                      # -> 1.0 1.0
```

## 7.3 Bounds and constraints

```python
opti = asb.Opti()
x = opti.variable(init_guess=1, lower_bound=0)   # bound: x >= 0
y = opti.variable(init_guess=1)

opti.subject_to(x + y >= 3)                      # constraint
opti.minimize(x**2 + y**2)

sol = opti.solve(verbose=False)
print(sol(x), sol(y))                            # -> 1.5 1.5
```

You can pass a list of constraints: `opti.subject_to([a >= 0, b <= 5, c == 2])`.

## 7.4 Vector variables

One call can create many variables, for example a chord at each wing station:

```python
opti = asb.Opti()
v = opti.variable(init_guess=np.ones(5))
opti.minimize(np.sum((v - np.arange(5))**2))
sol = opti.solve(verbose=False)
print(sol(v))                                    # -> [0. 1. 2. 3. 4.]
```

## 7.5 "Goal seek" with Opti

In Excel, Goal Seek changes one cell until another reaches a target. With Opti, a goal seek is
just an equality constraint. Example: the rotor diameter that gives 300 kgf
(T = C_T·ρ·A·V_tip², from the hover rotor model):

```python
opti = asb.Opti()
D = opti.variable(init_guess=2.0, lower_bound=0.5)

C_T, rho, V_tip = 0.12 * 0.09, 1.225, 200.0
A = np.pi * D**2 / 4
T = C_T * rho * A * V_tip**2

opti.subject_to(T == 300 * 9.81)       # the goal
sol = opti.solve(verbose=False)
print(f"D = {sol(D):.3f} m")           # -> 2.661 m
```

Unlike bisection, this generalizes to **many** variables and goals at once.

## 7.6 Your first aircraft optimization

Find the rectangular wing that carries 5 kg at 18 m/s with the **least drag**, with
aspect ratio ≤ 12:

```python
mass, g, V = 5.0, 9.81, 18.0
af = asb.Airfoil("naca2412")
atm = asb.Atmosphere(altitude=540)

opti = asb.Opti()
span  = opti.variable(init_guess=2.0,  lower_bound=0.5, upper_bound=3.0)
chord = opti.variable(init_guess=0.25, lower_bound=0.08)
alpha = opti.variable(init_guess=4,    lower_bound=-5,  upper_bound=12)

wing = asb.Wing(symmetric=True, xsecs=[
    asb.WingXSec(xyz_le=[0, 0, 0],        chord=chord, airfoil=af),
    asb.WingXSec(xyz_le=[0, span / 2, 0], chord=chord, airfoil=af),
])
airplane = asb.Airplane(wings=[wing])
op = asb.OperatingPoint(atmosphere=atm, velocity=V, alpha_deg=alpha)
aero = asb.AeroBuildup(airplane=airplane, op_point=op).run()

opti.subject_to([
    aero["L"] >= mass * g,              # must fly
    span / chord <= 12,                 # structural limit on aspect ratio
])
opti.minimize(aero["D"])

sol = opti.solve(verbose=False)
print(f"span = {sol(span):.2f} m, chord = {sol(chord):.3f} m, alpha = {sol(alpha):.2f} deg")
print(f"L = {sol(aero['L']):.1f} N, D = {sol(aero['D']):.2f} N, L/D = {sol(aero['L'] / aero['D']):.1f}")
```

Result: span ≈ 2.69 m, chord ≈ 0.224 m, AR = 12, L/D ≈ 30.

**Read the result like an engineer**: AR landed exactly on its limit (12). That constraint is
**active**, meaning the optimizer would like an even longer, thinner wing to cut induced drag.
The real trade-off is structural weight, which this model does not include yet. Chapter 8
adds it.

To get the optimized airplane object (for drawing or re-analysis):

```python
best = sol(airplane)
best.draw_three_view()
```

## 7.7 Tips

- **Good initial guesses** speed things up and avoid odd local optima.
- **Bounds on every variable** keep the solver in physical territory.
- If the solve fails, check with `verbose=True`; usually a constraint is impossible,
  or a variable has no bound and ran off.
- Use `aerosandbox.numpy` functions only (Chapter 2).

## Exercises

1. Raise the AR limit to 20. Does span hit its upper bound now?
2. Change the objective to minimize **power** `aero["D"] * V` with V also a variable (bounds 8–30 m/s).
3. Add a constraint `aero["CL"] <= 1.0`. Which constraints become active?

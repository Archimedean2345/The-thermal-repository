# Chapter 2 — `aerosandbox.numpy` and conventions

## 2.1 Always import ASB's numpy

```python
import aerosandbox as asb
import aerosandbox.numpy as np
```

`aerosandbox.numpy` behaves like normal NumPy with plain numbers and arrays, **but it also
works with optimization variables**. If you use regular `numpy` inside a model, the optimizer
cannot see through it and you will get errors in Chapter 7. Make the ASB import a habit from day one.

```python
x = np.linspace(0, 1, 5)
print(np.sin(x), np.sqrt(x), np.pi)
```

## 2.2 Units: SI everywhere, degrees only when named `_deg`

| Quantity | Unit |
|----------|------|
| Length | m |
| Mass | kg |
| Force | N |
| Velocity | m/s |
| Power | W |
| Angles | **radians**, unless the name ends in `_deg` |

AeroSandbox 5 renames every angle given in degrees with a `_deg` suffix:

| Old (warns) | New |
|-------------|-----|
| `alpha=5` | `alpha_deg=5` |
| `beta=0` | `beta_deg=0` |
| `twist=2` | `twist_deg=2` |

If you see an `AeroSandboxFutureWarning` saying *"the argument X is now Y"*, just rename it.

## 2.3 Scalars vs arrays

Most functions accept a single number **or** an array. You get back the same shape:

```python
af = asb.Airfoil("naca0012")

one = af.get_aero_from_neuralfoil(alpha_deg=5, Re=1e6)
print(one["CL"])                 # a float -> do NOT index with [0]

many = af.get_aero_from_neuralfoil(alpha_deg=np.linspace(0, 10, 6), Re=1e6)
print(many["CL"])                # an array of 6 values
```

This lets you compute a whole polar in one call, without loops.

## 2.4 Results come back as dictionaries

Analyses return a Python `dict`. List what is inside with:

```python
print(list(one.keys())[:10])
```

NeuralFoil returns many keys (boundary-layer data along the airfoil); the first ten are the
useful ones: `CL`, `CD`, `CM`, `analysis_confidence`, transition points, critical Mach.

## 2.5 Rules for code that will be optimized (preview of Chapter 7)

- Use `np.` functions from `aerosandbox.numpy`.
- Avoid `if x > 0:` on optimization variables: the optimizer needs smooth functions.
  Use `np.where(...)` or `np.softmax(...)` (a smooth maximum) instead.
- Avoid `int()`, `round()`, and other jumps.

## Exercises

1. Compute CL for alpha from −4° to 14° in one call and find the angle of maximum CL with `np.argmax`.
2. Convert 0.1 rad to degrees with `np.degrees` and back with `np.radians`.

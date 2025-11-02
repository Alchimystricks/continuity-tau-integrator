[README.md](https://github.com/user-attachments/files/23287519/README.md)
# Continuity-Tau-Integrator v2.0
**Proper-time Integrator for Orbital Trajectories (up to O(1/c⁴))**

Author: **Doktor**  
License: **Apache-2.0**  
Upload type: **Software**

This package computes the proper time τ along orbital worldlines and provides a robust inversion τ→t.
It implements exact Schwarzschild-rate models (tangential and general) and weak-field expansions up to 1/c⁴.

---

## Format
**Markdown (.md)** — this file is `README.md`.

---

## Features
- Four rate models:
  - `tangential_exact`: \(\frac{d\tau}{dt}=\sqrt{1-\tfrac{2\mu}{rc^2}-\tfrac{v^2}{c^2}}\) for dr/dt=0
  - `general_exact`: \(\frac{d\tau}{dt}=\sqrt{(1-2u)-\frac{v_r^2/c^2}{1-2u}-\frac{v_t^2}{c^2}}\), with \(u=\mu/(rc^2)\)
  - `weak_o2`: \(1+\phi/c^2 - v^2/(2c^2)\), \(\phi=-\mu/r\)
  - `weak_o4`: \(1+\phi/c^2 - v^2/(2c^2) - \tfrac12\phi^2/c^4 + \tfrac12\phi v^2/c^4 - \tfrac18 v^4/c^4\)
- Composite trapezoid integration of τ(t)
- Inversion of τ to coordinate time by linear interpolation
- Python (NumPy) implementation with type hints
- Command line demo (`cti-demo`)

---

## Installation
**Format:** shell

```bash
# From source
pip install .

# Or build wheel/sdist
pip install build
python -m build
```

---

## Quickstart
**Format:** Python

```python
import numpy as np
from continuity_tau_integrator import integrate_tau, invert_tau

t = np.linspace(0, 5400, 2000)   # 90 min
r = np.full_like(t, 6.78e6)      # m
v = np.full_like(t, 7.7e3)       # m/s

tau = integrate_tau(t, r, v, model="tangential_exact")
t_at_tau100 = invert_tau(100.0, tau, t)
print(tau[-1], t_at_tau100)
```

**Format:** shell (C.L.I.)
```bash
cti-demo --model tangential_exact --r 6.78e6 --v 7.7e3 --duration 5400 --samples 2000
```

---

## API
**Format:** Python docstrings

```text
integrate_tau(t, r, v, *, model='tangential_exact', mu=MU_EARTH, c=C, vr=None, vt=None) -> np.ndarray
    Integrate proper time τ along a sampled trajectory.
    Models: 'tangential_exact' | 'general_exact' | 'weak_o2' | 'weak_o4'.

invert_tau(tau0, tau, t) -> float
    Invert τ(t) to t(τ0) via linear interpolation.
```

Auxiliary rate functions:
- `rate_f_tangential_exact(r, v, mu=..., c=...)`
- `rate_f_general(r, vr, vt, mu=..., c=...)`
- `rate_f_weak_o2(r, v, mu=..., c=...)`
- `rate_f_weak_o4(r, v, mu=..., c=...)`

---

## Validation
**Format:** table

| Scenario | r [m] | v [m/s] | Duration [s] | Model A | Model B | |τ_A−τ_B| [s] |
|---|---:|---:|---:|---|---|---:|
| LEO | 6.78e6 | 7.7e3 | 5400 | tangential_exact | weak_o4 | < 1e-12 |

---

## License
**Apache-2.0** (see `LICENSE`).

---

## How to cite
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17503835.svg)](https://doi.org/10.5281/zenodo.17503835)  
Geisbauer, J. (2025). *Beyond Relativity V — Groundbreaking Relativistic Time Correction for GNSS, Space-Time Navigation and Autonomous Systems.* Zenodo. https://doi.org/10.5281/zenodo.17503835

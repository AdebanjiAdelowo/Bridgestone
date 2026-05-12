# Bézier Curve — Closest Point Problem

Numerical solution to finding the closest point on a cubic Bézier curve to an arbitrary query point, implemented in Python using scalar minimization.

Developed during a Digital Engineering internship at **Bridgestone EMIA** (Rome, Italy), as part of work on geometric algorithms for tire engineering and simulation workflows.

---

## Problem

Given a cubic Bézier curve defined by four control points **P₀, P₁, P₂, P₃**, and a query point **q**, find the point on the curve closest to **q**:

```
B(t) = (1−t)³ P₀ + 3(1−t)²t P₁ + 3(1−t)t² P₂ + t³ P₃,   t ∈ [0, 1]
```

Minimise the Euclidean distance `‖B(t) − q‖` over `t ∈ [0, 1]` using `scipy.optimize.minimize_scalar` with bounded Brent's method.

---

## Contents

```
Bridgestone/
├── Adebanji_Bridgestone.ipynb              # Implementation and visualisation
└── Deepcopy Function Efficiency Improvement.pdf  # Supplementary analysis
```

---

## Usage

```python
import numpy as np
from Adebanji_Bridgestone import Bezier   # or run the notebook

bezier = Bezier(
    np.array([0, 0]),
    np.array([1, 1]),
    np.array([2, 1]),
    np.array([3, 0]),
)

closest = bezier.findClosestPoint(np.array([0.5, 0.8]))
print(closest)   # → array near [0.5, 0.57])
```

## Requirements

```
numpy
scipy
matplotlib
```

---

## License

MIT

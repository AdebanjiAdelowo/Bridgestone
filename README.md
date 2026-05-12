# Bridgestone — Digital Engineering Internship

Work completed during a Digital Engineering internship at **Bridgestone EMIA** (Rome, Italy, 2022), contributing to a Python-based tire digital twin platform used for FEA meshing and simulation.

---

## Project: Geometry Map DeepCopy Function Efficiency Improvement

### Background

Bridgestone's tire simulation platform represents tire cross-section geometry as a **`GeometryMap`** — a half-edge data structure where each edge is a cubic Bézier curve (`PathBezier`). The structure encodes:

- **`HalfEdge`** — directed edge backed by a `PathBezier`, with twin/next/previous links and face membership
- **`Face`** — a closed loop of half-edges (analogous to elements in FEA meshes)
- **`GeometryMap`** — a collection of faces and half-edges representing the full tire cross-section

For symmetric tires, the outboard side is produced by deep-copying the inboard `GeometryMap` and mirroring it:

```python
outboardConstructed = copy.deepcopy(inboardConstructed)
outboardConstructed.mirror()
```

Because `GeometryMap` objects are large and deeply nested (Bézier curves → half-edges → faces → geometry map), Python's default `copy.deepcopy` was a bottleneck in the tire build pipeline.

### Work Done

- Profiled `deepcopy` performance on `GeometryMap` objects in the tire build pipeline
- Analysed the `GenericTAM` (Generic Tire Assembly Machine) multi-stage build process: `BeadAssembly → DownTurn → FirstStage → SecondStage → Tread → TurnUp`
- Investigated the `GeometryMap`, `HalfEdge`, `Face`, and `PathBezier` class hierarchies to identify copy bottlenecks
- Implemented and presented efficiency improvements to the deepcopy operation

### Bézier Closest-Point Utility

As part of understanding the `PathBezier` geometry, a utility was developed for finding the closest point on a cubic Bézier curve to an arbitrary query point — relevant for geometry projection and meshing operations.

```python
bezier = Bezier(
    np.array([0, 0]),
    np.array([1, 1]),
    np.array([2, 1]),
    np.array([3, 0]),
)
closest = bezier.findClosestPoint(np.array([0.5, 0.8]))
```

The closest point is found by minimising `‖B(t) − q‖` over `t ∈ [0, 1]` using `scipy.optimize.minimize_scalar` with bounded Brent's method.

---

## Contents

```
Bridgestone/
├── Adebanji_Bridgestone.ipynb                        # Bézier closest-point utility
└── Deepcopy Function Efficiency Improvement.pdf      # Internship presentation (20 slides)
```

*Note: the proprietary Bridgestone simulation codebase (`GeometryMap`, `GenericTAM`, etc.) is not included in this repository.*

---

## Requirements (for the notebook)

```
numpy
scipy
matplotlib
```

---

## License

MIT

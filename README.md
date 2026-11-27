# fem2d — 2D Finite Element Solver for the Poisson Equation

A finite element solver written from scratch in Python (NumPy + SciPy, no FEM library),  
applied to the steady-state temperature of a heated plate.

> 🚧 **Work in progress** — under active development.

## Problem

Find the temperature field $u$ on a rectangular plate $\\Omega$ such that

```math
-\Delta u = f \quad \text{in } \Omega, \qquad u = g \quad \text{on } \partial\Omega
```

where $f$ is an internal heat source and the plate edges are held at a fixed temperature $g$.

## Planned features

*   Structured triangular mesh generated with NumPy
*   Linear (P1) triangular elements, hand-written assembly of the stiffness matrix and load vector
*   Dirichlet boundary conditions, sparse solve with `scipy.sparse`
*   Verification with a manufactured solution and a convergence study (L2 and H1 errors)
*   Unit tests with `pytest`

## Quick start

```
python -m venv .venv
pip install -e ".[dev]"
pytest
```

## License

MIT
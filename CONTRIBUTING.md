# Contributing

Contributions are welcome. Please follow the guidelines below.

## Reporting Issues

Open a GitHub issue and include:
- Python version (`python --version`)
- Package versions (`pip freeze | grep -E "numpy|scipy|pyvista"`)
- A minimal reproducible example
- The full error traceback

## Submitting Changes

1. Fork the repository and create a feature branch from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Make your changes. For notebook changes, clear all outputs before committing:
   ```bash
   jupyter nbconvert --clear-output --inplace surface_fit.ipynb
   ```
3. Test that the notebook runs end-to-end without errors.
4. Open a pull request with a clear description of what was changed and why.

## Code Style

- Follow PEP 8 for Python code inside notebook cells.
- Use descriptive variable names consistent with the existing conventions
  (`zgrid`, `xnodes`, `ynodes`, `npoints`, etc.).
- Add docstrings to any new functions using the NumPy docstring format.
- Keep notebook cells focused on a single logical step.

## Adding New Analyses

New geometric analyses should:
- Accept `zgrid`, `xnodes`, `ynodes` as the first three arguments
- Return a dict of scalar statistics plus any spatial arrays
- Follow the pattern of `compute_curvature()` / `analyze_membrane()`
- Be registered in `analyze_membrane()` so they appear in the summary table

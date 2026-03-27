# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] — 2026

### Added
- `surface_fit()` — core regularized least-squares surface fitting algorithm
  (Python port of original C++/MKL/PARDISO implementation)
- `make_grid()` — convenience constructor for uniformly-spaced output grids
  from physical parameters (xmin, xmax, dx, ymin, ymax, dy)
- Spreadsheet-driven workflow via `membrane_measurements_template.xlsx`:
  - `measurements` sheet for experimental (x, y, z) point data
  - `grid_parameters` sheet for fitting parameters
- Three interpolation/regularization options:
  - Interpolation: bilinear (`'b'`) or triangular (`'t'`)
  - Regularizer: Laplacian (`'l'`), gradient (`'g'`), biharmonic (`'b'`)
- Interactive 3-D visualization via PyVista + pyvistaqt:
  - Height-coloured surface with measurement point overlay
  - Mean-curvature-coloured surface with contour lines
  - Offscreen PNG/SVG export
- Geometric analysis suite (Section 8):
  - `compute_curvature()` — mean and Gaussian curvature maps
  - `compute_psd()` — 2-D power spectral density with radial averaging
  - `compute_height_correlation()` — height-height structure function
    with saturating power-law model fit (σ, ξ, α)
  - `compute_bending_energy()` — Helfrich bending energy, Gaussian
    bending energy, surface area, and excess area
  - `analyze_membrane()` — wrapper returning all scalar statistics
    as a flat dict for DataFrame assembly
- User guide (Word document) covering all geometric analyses
- Dependency checker cell with per-package version reporting

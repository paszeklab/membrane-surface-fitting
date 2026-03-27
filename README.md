# Membrane Surface Fitting

A Jupyter notebook for reconstructing membrane topography from scattered height measurements, originally developed for cryo-electron microscopy data analysis.

The algorithm fits a smooth 2-D surface to a set of experimentally measured **(x, y, z)** points — where **z** is the membrane height above a reference plane — by solving a regularized least-squares problem on a structured grid. It is a Python port of a C++ algorithm originally built on Intel MKL and PARDISO.

---

## Features

- **Flexible interpolation** — bilinear or triangular interpolation within each grid cell
- **Three regularizers** — Laplacian, gradient, or biharmonic smoothness constraints
- **Spreadsheet-driven workflow** — load experimental data and fitting parameters directly from Excel, no Python editing required between experiments
- **Interactive 3-D visualization** — PyVista pop-out window with height and curvature coloring
- **Geometric analysis suite** — curvature maps, 2-D power spectral density, height-height correlation function, and Helfrich bending energy

---

## Repository Structure

```
membrane-surface-fitting/
├── surface_fit.ipynb                       # Main Jupyter notebook
├── membrane_measurements_template.xlsx     # Spreadsheet template for experimental data
├── docs/
│   └── membrane_surface_fitting_user_guide.docx   # User guide (Word)
├── requirements.txt                        # Python dependencies
├── environment.yml                         # Conda environment
├── LICENSE
└── README.md
```

---

## Quick Start

### 1. Install dependencies

**pip:**
```bash
pip install -r requirements.txt
```

**conda:**
```bash
conda env create -f environment.yml
conda activate membrane-surface-fitting
```

### 2. Launch the notebook
```bash
jupyter notebook surface_fit.ipynb
```

### 3. Run with your own data

1. Open `membrane_measurements_template.xlsx`
2. Replace the demo data in the **`measurements`** sheet with your experimental (x, y, z) points
3. Adjust the grid and fitting parameters in the **`grid_parameters`** sheet if needed
4. In the notebook, update `SPREADSHEET_PATH` in **Section 6** to point to your file
5. Run Sections 1–6 to fit the surface
6. Run **Section 7** for interactive 3-D visualization
7. Run **Section 8** for geometric analysis

---

## Notebook Sections

| Section | Description |
|---------|-------------|
| 1 | Imports |
| 2 | `make_grid` — build output grid from physical parameters |
| 3 | `surface_fit` — core fitting algorithm |
| 4 | Demo: synthetic Gaussian bump with known ground truth |
| 5 | Demo: effect of smoothness and regularizer choice |
| 6 | **Fitting your own data** from a spreadsheet |
| 7 | Interactive 3-D rendering with PyVista |
| 8 | Geometric analysis: curvature, PSD, height-height correlation, bending energy |

---

## Geometric Analyses (Section 8)

### 8.1 Curvature Maps
Mean curvature **H** and Gaussian curvature **K** computed from exact height-field formulas. RMS curvature is the primary scalar readout for comparing membrane smoothness across conditions.

### 8.2 Power Spectral Density
2-D FFT-based PSD with radial averaging. Reveals the spatial frequency content of height fluctuations. The spectral slope is compared against the Helfrich **q⁻⁴** reference for a freely fluctuating membrane.

### 8.3 Height-Height Correlation Function
Structure function S(r) = ⟨(Δz)²⟩ with saturating power-law model fit. Extracts RMS roughness **σ**, correlation length **ξ** (characteristic wrinkle size), and Hurst exponent **α**.

### 8.4 Bending Energy
Helfrich bending energy E = (κ/2)∫H² dA integrated over the true surface area element. Also computes excess area (surface area minus projected area) as a model-free wrinkling signature.

See the [User Guide](docs/membrane_surface_fitting_user_guide.docx) for a full description of each analysis and guidance on interpreting results.

---

## Dependencies

### Required
| Package | Version |
|---------|---------|
| numpy | ≥ 1.24 |
| scipy | ≥ 1.10 |
| matplotlib | ≥ 3.7 |
| pandas | ≥ 2.0 |
| openpyxl | ≥ 3.1 |

### Optional (Sections 7 & 8 visualization)
| Package | Purpose |
|---------|---------|
| pyvista | VTK-based 3-D rendering |
| pyvistaqt | Pop-out interactive Qt window |
| PyQt5 / PyQt6 | Qt windowing backend |

> **Note on Mayavi:** Mayavi is not used in this notebook. As of early 2026, Mayavi 4.8.3 fails to build on Python ≥ 3.13 due to a VTK 9.6 incompatibility. PyVista + pyvistaqt is recommended instead.

---

## Algorithm

The surface fitting algorithm builds a sparse matrix **A** encoding two sets of equations:

1. **Interpolation equations** — for each measured point (xᵢ, yᵢ, zᵢ), a row in A expresses zᵢ as a bilinear (or triangular) interpolation of the four surrounding grid nodes.
2. **Regularization equations** — additional rows encode finite-difference smoothness constraints (Laplacian, gradient, or biharmonic) weighted by the `smoothness` parameter.

The normal equations **AᵀA · z = Aᵀ · rhs** are solved as a sparse symmetric positive-definite system using SciPy's direct sparse solver (SuperLU), analogous to Intel PARDISO in the original C++ implementation.

---

## Citation

If you use this software in your research, please cite:

```
Paszek, M. (2026). Membrane Surface Fitting.
GitHub: https://github.com/<your-username>/membrane-surface-fitting
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.

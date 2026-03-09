# Asteroid and Comet Orbit Determination

This project contains a single Jupyter notebook, `ACOD.ipynb`, that performs orbit analysis for asteroids and comets using MPC orbital elements and Skyfield propagation.

## What This Notebook Does

The notebook includes:

1. Orbit loading from MPC data (asteroids + comets)
2. Orbit propagation across a date range
3. Closest-approach detection to Earth
4. 3D orbit plotting and distance-vs-time plotting
5. Observer-based altitude/azimuth visibility analysis
6. Observation residual analysis (Observed - Predicted)
7. 3D orbit animation
8. Monte Carlo impact-probability estimation
9. Ground-track plotting on world map
10. Ephemeris export to CSV and JSON

## Notebook Structure (`ACOD.ipynb`)

The notebook has 4 cells:

1. Title markdown cell
2. Dependency install cell:
   - `!pip install numpy astropy skyfield pandas plotly`
3. Main implementation and `main()` workflow:
   - Core data loading and propagation logic
   - Extensions 1 to 3 (comet analysis, observer alt-az, residuals)
4. Advanced features and `main_extended()` workflow:
   - Extensions 4 to 7 (animation, Monte Carlo, ground track, export)

## Required Libraries

Install these Python packages:

- `numpy`
- `astropy`
- `skyfield`
- `pandas`
- `plotly`

Python standard library modules used:

- `gzip`
- `json`

Recommended environment:

- Python 3.9+
- Jupyter Notebook / JupyterLab

## Data Sources and External Downloads

No manual data file download is required for asteroid/comet orbital elements. The notebook downloads data at runtime using Skyfield:

- MPC asteroid orbit catalog (`MPCORB`)
- MPC comet catalog
- JPL ephemeris file (`de421.bsp`)

This means internet access is required when running the notebook (especially first run, or when cache is missing).

## API Keys Required?

No API keys are required.

The project does not use paid or authenticated APIs. It only uses public orbital catalogs and ephemerides via Skyfield/MPC endpoints.

## How To Run

1. Open `ACOD.ipynb` in Jupyter.
2. Run the install cell (or install dependencies in your environment beforehand).
3. Run all cells in order.
4. The notebook executes both:
   - `main()`
   - `main_extended()`

## Default Object and Time Ranges

Default asteroid:

- `(99942) Apophis`

Default comet in Extension 1:

- `C/2023 A3` (Tsuchinshan-ATLAS)

Typical date windows in code:

- Asteroid close-approach analysis: 2025-2030
- Comet example analysis: 2024-2025
- Observer visibility example: 2029-2030

## Inputs Expected by Specific Features

Most features run with no local input files.

Only residual analysis expects local observation input:

- File: `observations.csv`
- Columns:
  - `date` (ISO UTC, e.g. `2029-04-13T12:00:00`)
  - `ra` (degrees)
  - `dec` (degrees)

Residual-analysis block is currently provided as commented example code. Uncomment it after you create `observations.csv`.

## Outputs Produced

Interactive outputs (Plotly):

- 3D orbit plot
- Earth-object distance vs time
- Altitude vs time
- Sky-path polar plot
- Orbit animation
- Monte Carlo histogram
- Ground-track map

File outputs (Extension 7):

- `(<designation>)_ephemeris.csv`
- `(<designation>)_ephemeris.json`

For Apophis, this becomes:

- `(99942)_Apophis_ephemeris.csv`
- `(99942)_Apophis_ephemeris.json`

## Notes for Users

- The notebook is computationally heavier in Monte Carlo mode (`n_simulations=1000` by default).
- First execution may take longer due to downloading catalogs/ephemeris.
- If a designation is not present in the downloaded catalog, the code raises a clear `ValueError`.

## Future Update Plan

1. Configuration cleanup:
   Move hardcoded designation/date/location parameters into a single config section or YAML file.
2. Robust I/O:
   Add schema validation and clear error messages for `observations.csv`.
3. Performance upgrades:
   Add optional vectorization/parallelization for Monte Carlo simulation.
4. Reproducibility:
   Add random seed control and environment lock file (`requirements.txt` or `pyproject.toml`).
5. Testing:
   Add unit tests for orbit loading, propagation, and residual calculations.
6. CLI support:
   Add a command-line script for batch runs without Jupyter.
7. Data caching controls:
   Add explicit cache path and refresh options for MPC/JPL data.
8. Physics/model improvements:
   Add uncertainty propagation from orbital covariance (if available) instead of simple Gaussian perturbation.
9. Visualization polish:
   Add consistent plotting themes, legends, and export-to-image options.
10. Documentation expansion:
   Add examples for multiple objects and a troubleshooting section.


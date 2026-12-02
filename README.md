# fits_data_reduction

Python scripts and Jupyter notebooks for reducing, calibrating, and visualizing astronomical observational data in the `.fits` format.

## What's Inside

* **Custom Reduction & Visualization (`functions.py`):** Modular functions for stacking raw `.fits` frames into Master Bias and Master Dark frames without external reduction pipelines, along with tools for plotting pixel value histograms.
* **Exploratory Analysis (`example.ipynb`):** Demonstration notebook showing how to use the custom functions and visualize differences in raw frames caused by varying exposure times and sensor temperatures.
* **Automated `ccdproc` Calibration Pipeline:** Streamlined workflow built with `astropy` and `ccdproc` for generating and saving complete calibration sets:
  * **Master Bias & Master Dark:** Sigma-clipped averaging with automatic bias subtraction from dark frames.
  * **Multi-Filter Master Flats:** Automated grouping by filter (`FILTER` header keyword), dark scaling by exposure time (`EXPTIME`), median normalization, and individual file export (`master_flat_<filter>.fits`).
  * **Execution Logging:** Configurable `logging` setup (`INFO` / `DEBUG` / `ERROR`) to track pipeline progress and processing times.

## Usage

### 1. Custom Functions & Visualization (`functions.py` / `example.ipynb`)
1. Create a `path.txt` file containing the paths to your raw `.fits` directories.
2. Import the functions from `functions.py` to combine frames and optionally plot histograms to inspect thermal noise and bias levels across different temperatures and exposure times.

### 2. Full Master Calibration via `ccdproc`
1. Set your input directories (`Bias`, `Dark`, `Flat`) and output directory (`Masters`).
2. Run the calibration cells to generate and save:
   * `master_bias.fits`
   * `master_dark.fits`
   * `master_flat_<filter>.fits` (one normalized master flat per filter)
3. Reload saved master frames directly from the `Masters` folder using `ccdproc.CCDData.read()` for subsequent science frame calibration.

## Requirements

* `numpy`
* `astropy`
* `ccdproc`
* `matplotlib`

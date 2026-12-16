<!-- [![DOI](https://zenodo.org/badge/DOI/... .svg)](https://doi.org/...) -->

# Source code and data for

The two-dimensional filtering in the SWOT 2-km product shapes small-scale along-track spectra. Submitted.

# Abstract

The Surface Water and Ocean Topography (SWOT) mission provides two-dimensional observations of sea surface height (SSH) at unprecedented spatial resolution, enabling exploration of ocean variability down to scales of O(10 km). At these scales, however, interpreting SSH variability is challenging because ocean dynamical signals overlap with measurement noise, and their respective spectral signatures are not yet fully understood.
Recent analyses of SWOT 2-km posting observations have shown that along-track spectra transition to flatter but still red spectra at scales around 30 km. These flatter portions of the spectra have a power-law-like behavior and spectral slopes of approximately −1 or steeper, and their magnitudes and slopes are correlated with SWOT measurement noise magnitude.
Here, we investigate the hypothesis that these flatter but still red along-track small-scale spectra can arise from two-dimensional filtering and aliasing of spatially uncorrelated (white) noise. Using synthetic experiments, we show that the resulting one-dimensional along-track spectra exhibit a similar transition to red, power-law-like behavior at scales of 15–50 km, qualitatively similar to spectral behavior reported in SWOT observations. The transition scale and apparent spectral slopes depend on the noise level, its cross-track variability, and the background ocean signal.
This finding highlights the importance of carefully accounting for measurement noise and processing effects when interpreting SWOT spectra, and suggests that a white noise model should serve as a baseline null hypothesis for small-scale spectral analyses.

# Authors

* [Ryan Shìjié Dù](https://www.ryandu.org/) <ryan.du@mines.edu>
* [Momme Hell](https://mochell.github.io/)
* [Luc Lenain](https://airsea.ucsd.edu/people/)
* Fabrice Ardhuin
* [A. B. Villas Bôas](https://mines-oceanography.github.io/)

# Data

`data/SSHnoise_crosstrack.nc` contains the prescribed cross-track SSH noise amplitude profiles based on Fig. 30a of Peral et al. (2024).

# Funding

RSD, LL, MH, and ABVB are supported by NASA award 80NSSC24K1647 through the SWOT Science Team. ABVB received additional support from the ONR MURI program (Grant N00014-24-1-2554). LL received support from NASA award 80NSSC23K0985.

# How to use this repository

The notebooks in this repository run the synthetic experiments and generate Figures 1–3.

1. Make a local copy of this repository by cloning or downloading it. The main directories are:

   ```text
   SWOT_2kmdata_2Dfilter/
   ├── data/          # Input noise profiles
   ├── figs/          # Generated figures
   ├── notebooks/
   │   ├── analysis/  # Synthetic experiments
   │   └── figures/   # Figure notebooks
   ├── src/           # Shared Python functions
   └── pyproject.toml # Python package and Pixi environment
   ```

2. Install [Pixi](https://pixi.sh/latest/), then run the following commands from the repository root to set up the environment:

   ```bash
   pixi install
   ```

3. Run the desired analysis notebook in `notebooks/analysis/`, followed by the corresponding plotting notebook in `notebooks/figures/`:

   | Analysis notebook | Plotting notebook | Output |
   | --- | --- | --- |
   | `Hamm_rednoise.ipynb` | `Fig1.ipynb` | `figs/Fig1.pdf` |
   | `crosstrack_slope.ipynb` | `Fig2.ipynb` | `figs/Fig2.pdf` |
   | `GM_case.ipynb` | `Fig3.ipynb` | `figs/Fig3.pdf` |

Analysis notebooks save spectra in `notebooks/figures/analysis_output/`; plotting notebooks read these files, so figures can be regenerated without rerunning the simulations.

# How to cite this code

DOI coming soon.

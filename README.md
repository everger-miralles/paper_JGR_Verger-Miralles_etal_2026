# 3D Reconstruction and Vertical Velocity Decomposition of an Intrathermocline Eddy from SWOT Altimetry

Code to reproduce the reconstruction and the published figures of the manuscript from the raw
glider, CTD, ADCP and SWOT L3 observations.

**Author:** Elisabet Verger-Miralles, IMEDEA (CSIC-UIB)

## What this repository does

`reconstruction_and_figures.ipynb` runs the full pipeline once and produces Figures 1-8:

1. Builds an EOF (PCA) basis of glider dynamic height and projects its leading mode onto SWOT L3
   sea-surface height to reconstruct the 3-D density and geostrophic velocity field of the eddy.
2. Solves the QG omega equation to obtain the frontogenetic vertical velocity `w_fg`.
3. Decomposes the Q-vector forcing into natural-coordinate terms (curvature, confluence, shear,
   along-stream stretching) and inverts each term separately.
4. Validates the reconstruction against independent CTD (density) and ADCP (velocity) transects
   from Leg 1 / transect T6.
5. Samples the reconstruction along the glider Section-4 track and compares reconstructed `w`
   against independent glider observations of the water properties anomalies (oxygen, spiciness, chlorophyll) in isopycnal coordinates.

The notebook is organized in five parts: **(1)** libraries, **(2)** configuration (edit the data
paths here), **(3)** core functions, **(4)** data import and the reconstruction pipeline, and
**(5)** the eight figure-generation cells. Only the calculations required to reproduce the
published figures are included.

## Data availability

This code expects the following inputs, laid out under a `data/` directory (edit the paths in the
Configuration cell if your layout differs):

| Path (relative to `data/`)          | Content                                                        |
|--------------------------------------|------------------------------------------------------------------|
| `glider/DH_glider.mat`               | Glider dynamic-height profiles used to build the EOF basis      |
| `glider/dep0007_..._data_dt.nc`      | Glider Section-4 L2 data set (T, S, O2, chlorophyll)             |
| `swot_l3/*.nc`                       | SWOT L3 LR SSH Expert products, pass 016, covering the eddy box  |
| `ctd/leg1/HM/dstation_0[2-5].cnv`    | Seabird CTD casts, Leg 1, transect T6                            |
| `adcp/ADCP_OS150_FaSt-SWOT_LEG1_V3.nc` | Shipboard ADCP velocities, Leg 1                               |

These are the in-situ and satellite observations collected during the FaSt-SWOT cruise (2023).
Refer to the manuscript's Data Availability Statement for the archive / DOI where they are
deposited.

Figure 1 additionally fetches NOAA ETOPO1 bathymetry from a remote THREDDS server for shaded relief;
this step is optional and degrades gracefully (no shading) if the server is unreachable.

## Setup

```bash
conda env create -f environment.yml
conda activate eof-reconstruction
jupyter lab reconstruction_and_figures.ipynb
```

Edit the paths in the **Configuration** cell (Section 2) to point at your local copy of the data,
then run all cells top to bottom. Figures are written to `figures/`.

## Figures produced

| # | Output file | Description |
|---|---|---|
| 1 | `fig1_adt_glider_section_v3.png` | Regional ADT map + glider sigma0 section (context) |
| 2 | `fig_qdecomp_2x5_v3.png` | Q-vector natural-coordinate decomposition (schematic) |
| 3 | `fig2_sigma0_Ro_wfg_3x3_8km_all_profiles_v2.png` | sigma0 / Rossby number / w_fg at 100, 300, 500 m |
| 4 | `figure_ctd_validation_T6_2panel_def.png` | CTD density validation, transect T6 |
| 5 | `figure_velocity_validation_T6_allprofs.png` | ADCP velocity validation, transect T6 |
| 6 | `fig_dav_vs_density_vs_recon_sec4.png` | DAV cross-section velocity validation, Section 4 (dives 180-245) |
| 7 | `tracers_depth_merged_<date>.png` | Chl', O2', spice' and w_QG sections along the glider track |
| 8 | `wfg_decomposition_FWHM8km_<date>_3panels.png` | w_fg total / curvature / confluence maps |

## Citation

If you use this code, please cite the preprint:

> Verger-Miralles, E. et al. (2026). 3D Reconstruction and Vertical Velocity Decomposition of an
> Intrathermocline Eddy from SWOT and Glider Observations. ESS Open Archive.
> https://essopenarchive.org/doi/full/10.22541/essoar.15008927/v1

This entry will be updated with the final journal reference once the paper is published.

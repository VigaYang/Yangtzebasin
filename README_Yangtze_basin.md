# Reproducing the Yangtze River Basin climate–energy attribution study

This archive supports the manuscript **“Attributing power-system stress to climate change during compound droughts and heatwaves”**. The analysis examines the 2022 Yangtze River Basin compound drought and heatwave using observationally constrained statistical attribution (WWA), HadGEM large ensembles, and a compound energy stress index.

## 1. Scope and important distinctions

- **Cooling-demand proxy:** population-weighted June–August cooling degree days above 26 °C (CDD26).
- **Hydropower-generation proxy:** standardised hydropower anomaly (SHA), predicted from a lagged six-month Standardised Precipitation Index (SPI6) response relationship.
- **Compound energy stress:** standardised CDD26 minus predicted SHA. This is a climate-sensitive stress indicator, **not** a direct measurement of electricity shortages or load shedding.
- **Reference period:** 1961–2022 for observational CDD26 standardisation and SPI6 reference distributions.
- **HadGEM quantile-mapping calibration:** 1961–2013, using 15 historical members.
- **2022 HadGEM attribution:** 525 factual and 525 counterfactual members for each of six regions (five provinces and the combined region).
- **Calendar harmonisation:** 90-day HadGEM JJA CDD26 totals are scaled by 92/90 when compared with 92-day observational JJA totals. Precipitation is harmonised to millimetres per 30 days for SPI6; do not apply the CDD calendar factor to SPI6.

## 2. Folder structure

```text
Yangtze_basin/
├── demand_code/       # Cooling-demand preparation, attribution and comparison notebooks
├── demand_data/       # CN05.1 temperature inputs
├── demand_result/     # Intermediate and final cooling-demand outputs
├── gen_code/          # Hydropower, SPI6–SHA and generation attribution notebooks
├── gen_data/          # Precipitation and hydropower source inputs
├── gen_result/        # Intermediate and final generation outputs
├── geo_info/          # Province boundaries, basin boundaries, population, GMST
├── outage/            # Compound energy stress notebook and outputs
├── panel_result/      # Final manuscript panels and comparative tables
└── rwwa/              # R functions supporting the statistical WWA workflow
```

Some intermediate and final result files are already included. Rerunning notebooks may overwrite them; retain an untouched copy of the archive for comparison.

## 3. Software and data access

The workflows were developed in a Linux/JASMIN environment with Python Jupyter notebooks and supporting R scripts. Common Python dependencies include `numpy`, `pandas`, `xarray`, `scipy`, `matplotlib`, `seaborn`, `geopandas`, `dask` and NetCDF readers; the WWA components also use R. Exact package versions have not been verified from the screenshots and should be recorded from the original environment before archival release.

**Important:** Some notebooks contain absolute JASMIN paths, for example `/home/users/weijia_6/Yangtze_basin`, and HadGEM model paths under `/gws/...`. Replace these with paths appropriate to your environment. Confirm whether all required HadGEM files are included or must be obtained separately, and observe third-party data redistribution conditions.

Open the notebooks in JupyterLab and execute cells **top to bottom**. The sequence below describes the intended workflow; individual notebooks may have additional local prerequisites or saved-result dependencies.

## 4. Recommended execution sequence and manuscript mapping

| Order | Notebook or directory | Main task | Related manuscript content |
|---|---|---|---|
| 1 | `demand_code/demand_anomaly.ipynb` | Prepare historical/2022 temperature and CDD26 anomaly products | Climate context and spatial anomaly figure (Figure 1) |
| 2 | `gen_code/Gen_anomaly.ipynb` | Prepare precipitation and hydropower anomaly products | Climate context and spatial anomaly figure (Figure 1) |
| 3 | `gen_code/SPI_SHA.ipynb` | Construct SPI6 and fit the lagged SPI6–SHA response (selected L0123 model) | Methods: hydropower response function; regression sensitivity |
| 4 | `demand_code/demand_WWA_prep.ipynb` | Prepare observational cooling-demand series for WWA | Methods: statistical attribution |
| 5 | `demand_code/demand_WWA.ipynb` | Fit WWA demand attribution and calculate PR/RIC | Results: cooling-demand attribution (Figure 2) |
| 6 | `demand_code/demand_HadGEM.ipynb` | Calibrate temperature QM; calculate bias-corrected 2022 CDD26 ensembles; fit lognormal distributions and bootstrap attribution | Methods: QM; Results: cooling-demand attribution (Figure 2) |
| 7 | `gen_code/Gen_WWA_prep.ipynb` | Prepare generation anomaly series for WWA | Methods: statistical attribution |
| 8 | `gen_code/Gen_WWA.ipynb` | Fit WWA generation attribution and calculate PR/modified RIC | Results: hydropower-generation attribution (Figure 3) |
| 9 | `gen_code/Gen_HadGEM.ipynb` | Calibrate precipitation QM; derive SPI6, predict SHA for 2022 ensembles and fit generation attribution | Methods: QM and SPI6–SHA; Results: hydropower attribution (Figure 3) |
| 10 | `outage/outage_attri.ipynb` | Align member-level HadGEM demand and generation, standardise CDD26, calculate compound stress and bootstrap changes | Results: compound energy stress (Figure 4) |
| 11 | `demand_code/demand_compare.ipynb` and `gen_code/Gen_compare.ipynb` | Compare WWA and HadGEM attribution estimates | Results: Figures 2 and 3; attribution table |
| 12 | `panel_result/panel_result.ipynb` | Generate manuscript panels and combined attribution tables | Manuscript figures and summary tables |

**Note on notebook order:** `demand_WWA_prep.ipynb` and `Gen_WWA_prep.ipynb` may also depend on their respective historical indicator-preparation outputs. The generation HadGEM notebook relies on the SPI6–SHA response fitted earlier. The compound stress notebook must be run **after** both HadGEM demand and generation member-level outputs exist.

### Additional notebooks

- `demand_code/demand_WWA.ipynb`, `demand_code/demand_WWA_prep.ipynb`: observational demand attribution and preprocessing.
- `gen_code/Gen_WWA.ipynb`, `gen_code/Gen_WWA_prep.ipynb`: observational generation attribution and preprocessing.
- `rwwa/`: supporting WWA R functions (`model-fitting.R`, `model-results.R`, `changing-prob-or-intensity.R`, and related utilities). Preserve this directory when reproducing WWA calculations.

## 5. Manuscript figure reproduction

| Figure | What it shows | Main code location | Expected output location |
|---|---|---|---|
| Figure 1 | 2022 climate and energy-related anomalies | `demand_anomaly.ipynb`, `Gen_anomaly.ipynb`, `panel_result.ipynb` | `panel_result/figure1/` |
| Figure 2 | Cooling-demand attribution: WWA versus HadGEM | `demand_WWA.ipynb`, `demand_HadGEM.ipynb`, `demand_compare.ipynb`, `panel_result.ipynb` | `panel_result/figure2/` |
| Figure 3 | Hydropower-generation attribution: WWA versus HadGEM | `SPI_SHA.ipynb`, `Gen_WWA.ipynb`, `Gen_HadGEM.ipynb`, `Gen_compare.ipynb`, `panel_result.ipynb` | `panel_result/figure3/` |
| Figure 4 | Spatial compound energy stress, demand/generation contributions, ensemble distributions and bootstrap uncertainty | `outage/outage_attri.ipynb` | `outage/outage_result/` |

Other tables and diagnostics can be found in `demand_result/`, `gen_result/`, `panel_result/` and `outage/outage_result/`. Check the notebook cells for the exact output filenames.

## 6. Suggested checks when reproducing results

1. Confirm all input files exist and geographic grids, units and calendars match the assumptions in each notebook.
2. Check that the HadGEM ensemble contains **525 factual and 525 counterfactual members** per region and that demand/generation member IDs are aligned before constructing compound stress.
3. Verify that the demand HadGEM attribution uses **lognormal** fitting and the generation attribution uses **normal** fitting. The WWA demand workflow fits a model on log-transformed demand.
4. Confirm the observational reference period is **1961–2022** for the final compound index; do not accidentally use older intermediate files labelled `1961_2013`.
5. Reproduce the stored point estimates and 95% confidence intervals before regenerating the manuscript figures. Bootstrap results use fixed random seeds in the relevant notebooks.
6. Treat the 91.2% cooling-demand share as a contribution **within the defined compound stress index**, not a measured percentage of an electricity shortfall.

## 7. Data provenance and redistribution

Input datasets include CN05.1 temperature/precipitation, HadGEM climate simulations, hydropower observations, population data, administrative/basin boundaries and global mean surface temperature. Consult the manuscript's Data Availability statement and the original providers for licensing, access and citation requirements. The presence of a file in this archive does not imply permission for unrestricted redistribution.

## 8. Reproducibility limitations

The notebook names and folder relationships above were identified from the supplied directory screenshots and the documented analysis workflow. They have **not** been verified by executing the archived notebooks end to end. Before public release, the authors should confirm notebook filenames, exact execution order, external paths, required package versions, and the availability of all raw model inputs.

## 9. Citation and contact

Please cite the associated manuscript and the final Zenodo record (DOI to be added after publication). Link the corresponding public GitHub repository here when available.

- Manuscript: *Attributing power-system stress to climate change during compound droughts and heatwaves*
- Zenodo DOI: **[add DOI]**
- GitHub repository: **[add repository URL]**
- Corresponding author/contact: **[add preferred contact]**

# Yangtze River Basin climate–energy attribution

This archive accompanies the manuscript **“Attributing power-system stress to climate change during compound droughts and heatwaves”**. It contains analysis notebooks, supporting processed data and saved results for the 2022 Yangtze River Basin study. The work compares observationally constrained World Weather Attribution (WWA) and HadGEM large-ensemble estimates of cooling-demand and hydropower-generation stress, and constructs a HadGEM-based compound energy stress index.

## Folder guide

| Folder | Contents |
|---|---|
| `demand_code/`, `gen_code/` | Cooling-demand and hydropower analysis notebooks, including supplementary diagnostics |
| `demand_data/`, `gen_data/`, `geo_info/` | Supporting input data, geographical boundaries and covariates |
| `demand_result/`, `gen_result/` | Processed indicators, fitted attribution results and intermediate outputs |
| `panel_result/` | Notebook and outputs for the main climate-anomaly and comparative attribution panels and tables |
| `outage/` | Compound energy stress notebook and outputs |
| `rwwa/` | Supporting R scripts for WWA statistical attribution |

## Reproduce the main manuscript results

Start from the **processed data and saved results supplied in this archive**. Open each Jupyter notebook and run its cells in order. Some steps may overwrite saved outputs, so retain an untouched copy of the archive.

| Order | Notebook | Main output | Manuscript connection |
|---|---|---|---|
| 1 | `gen_code/SPI_SHA.ipynb` | Lagged SPI₆–SHA hydropower response function (selected L0123 specification) | Methods: hydropower response model and lag-selection analysis |
| 2 | `panel_result/panel_result.ipynb` | **Figure 1:** spatial climate and energy-indicator anomalies; **Figure 2:** cooling-demand attribution; **Figure 3:** hydropower-generation attribution; combined demand–generation attribution summary table | Main Results: climate anomalies, demand attribution and generation attribution |
| 3 | `outage/outage_attri.ipynb` | **Figure 4:** compound energy stress, regional contributions and bootstrap uncertainty | Main Results: compound energy stress attribution |

**Dependencies:** Step 2 uses the demand and generation attribution outputs already present in `demand_result/` and `gen_result/`. Step 3 uses the saved HadGEM demand and generation member-level outputs. The sequence above is intended to reproduce the **main manuscript outputs from archived processed results**; it is not a complete rerun of all original climate-model preprocessing and attribution fitting.

## Supplementary and appendix analyses

The remaining notebooks in `demand_code/` and `gen_code/` provide the underlying WWA and HadGEM attribution workflows and additional diagnostics, including **quantile-mapping/bias-correction validation, fitted distributions, bootstrap analyses and return-period plots**. The `rwwa/` directory contains supporting WWA R scripts. Refer to the relevant notebooks when reproducing appendix figures or recomputing attribution outputs from their prerequisites.

## Data availability and paths

The archive **does not include raw JASMIN-hosted HadGEM model files** (including historical 15-member data and other inputs stored under `/gws/...`). The processed data and result files supplied here are intended to support regeneration of the principal figures and tables without downloading those raw model archives. A full end-to-end rerun of original HadGEM preprocessing would require separately obtaining the raw inputs and meeting their access and licensing conditions.

Some notebooks contain environment-specific absolute paths, including `/home/users/weijia_6/Yangtze_basin` and `/gws/...`. Update the project root and any relevant input paths to match the extracted archive before execution. Python/Jupyter and scientific packages (for example NumPy, pandas, xarray, SciPy, Matplotlib and seaborn) are required; selected WWA analyses also require R. Exact software versions are not specified in this archive.

## Interpretation and key settings

- Observational CDD₂₆ and SPI₆ reference period: **1961–2022**; HadGEM quantile-mapping calibration: **1961–2013**.
- HadGEM attribution: **525 factual and 525 counterfactual members**; reported uncertainty uses **1,000 bootstrap replicates**.
- HadGEM JJA CDD₂₆ uses a **92/90 calendar adjustment**; precipitation is harmonised to **mm per 30 days** for SPI₆, without that JJA adjustment.
- Compound energy stress is defined as **standardised summer CDD₂₆ minus predicted summer SHA**. It is a climate-sensitive proxy, **not a direct measurement of electricity shortages or load shedding**.

For reproducibility, retain the original directory names and check notebook input paths before running. Cite the accompanying manuscript and Zenodo record when using these materials.

## Citation

If you use the code or data provided in this repository, please cite the following resources.

### Analysis code (GitHub)

Yang, W. *et al.* (2026). *Attributing power-system stress to climate change during compound droughts and heatwaves: Analysis code*. GitHub.

https://github.com/VigaYang/Yangtzebasin

### Research data and code (Zenodo)

Yang, W. *et al.* (2026). *Attributing power-system stress to climate change during compound droughts and heatwaves: Analysis code and data*. Zenodo.

[https://doi.org/10.5281/zenodo.24564432]

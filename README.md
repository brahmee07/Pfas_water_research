# PFAS Drinking Water Contamination Analysis
### U.S. PFOA & PFOS Exposure and Treatment Cost Estimates Using EPA UCMR5 Data

## What This Project Does

This project analyzes PFOA and PFOS contamination in U.S. public drinking water using the EPA's most recent national monitoring data. It estimates how many Americans may be exposed above various regulatory thresholds and what it would cost to treat affected water systems nationally.

## Background

PFOA and PFOS are per- and polyfluoroalkyl substances (PFAS), synthetic chemicals linked to cancer, immune suppression, and other health harms. They persist in the environment and accumulate in the body, which is why they are called "forever chemicals."

The EPA's Fifth Unregulated Contaminant Monitoring Rule (UCMR5) required public water systems across the U.S. to test for PFAS from 2023 to 2025, producing the most comprehensive national dataset on PFAS in drinking water to date.

## Data Sources

| Source | What It Contains | How It's Used |
|---|---|---|
| **EPA UCMR5** | PFAS measurements at public water systems nationwide | Primary contamination data |
| **EPA SDWIS** | National inventory of all public water systems and population served | Used to scale UCMR5 sample to national estimates |
| **Black & Veatch / Corona (2024)** | Treatment cost estimates by system size | Used to estimate national treatment costs |

**Primary data citation:**
> U.S. Environmental Protection Agency. (January 2026). *The Fifth Unregulated Contaminant Monitoring Rule (UCMR 5) Data Summary: January 2026.* Office of Water (MS-140). EPA 815-S-26-001.

The January 2026 release represents approximately 95% of total expected results. Data are publicly available via the [UCMR 5 Data Finder](https://www.epa.gov/dwucmr/occurrence-data-unregulated-contaminant-monitoring-rule).

## Repository Structure

```
project/
├── SDWA_PUB_WATER_SYSTEMS.xlsx                  # raw SDWIS data (download separately, not in repo)
├── current_work/                                # ← CURRENT ANALYSIS: use this
│   ├── 01_filter_clean.ipynb                    #   EPs binned by system (PWS) population
│   ├── 02_analysis.ipynb                        #   national systems: CWS + NTNCWS
│   ├── 03_scaling.ipynb
│   └── 04_cost_risk_treatment_analysis.ipynb
└── archive/                                     # previous versions, kept for reference only
    ├── binned_by_system_PWS_population/         #   EPs binned by system (PWS) population, CWS only
    ├── population_per_ep_binning_cws/           #   EPs binned by population per entry point, CWS only
    ├── old_scaling_updated_dataset/             #   old scaling method, updated UCMR5 dataset
    └── initial_data_set/                        #   PWSID-level analysis, initial UCMR5 dataset
```

### Version summary

| Folder | Population binning | National systems | Cost at 4 ng/L |
|---|---|---|---|
| `current_work/` (current) | System (PWS) population | CWS + NTNCWS (66,493) | $2,631M |
| `archive/binned_by_system_PWS_population/` | System (PWS) population | CWS only (49,369) | $2,460M |
| `archive/population_per_ep_binning_cws/` | Population per entry point | CWS only (49,369) | $2,598M |

## Getting the Data

The two raw input files are not included in the repository (they exceed GitHub's file size limits) and must be downloaded before running the notebooks.

**1. UCMR5 occurrence data**
1. Go to the [UCMR 5 Data Finder](https://www.epa.gov/dwucmr/occurrence-data-unregulated-contaminant-monitoring-rule)
2. Under "UCMR 5 (2023–2025) Occurrence Data", download **UCMR 5 Occurrence Data Text Files (zip)**
3. Extract the zip — the file you need is `UCMR5_All.txt` (note: this file is too large to open in Excel)
4. Place it inside the folder you are running, e.g. `current_work/ucmr5-occurrence-data/UCMR5_All.txt`

**2. SDWIS public water systems data**
1. Go to the [SDWA Data Downloads page](https://echo.epa.gov/tools/data-downloads/sdwa-download-summary)
2. Download the SDWA ZIP file
3. Extract it and locate `SDWA_PUB_WATER_SYSTEMS.csv`
4. Open it in Excel and save as `SDWA_PUB_WATER_SYSTEMS.xlsx`
5. Place it in the top-level project folder (`project/SDWA_PUB_WATER_SYSTEMS.xlsx`). The notebooks in `current_work/` read it from there.

## Running the Notebooks

Run the notebooks from inside `current_work/`, in order: 01 → 02 → 03 → 04.

To re-run a previous version in `archive/`, run it from inside that version's folder. Because those folders are one level deeper, change the SDWIS file path in `02_analysis.ipynb` and `03_scaling.ipynb` to `"../../SDWA_PUB_WATER_SYSTEMS.xlsx"`.

### 1. `01_filter_clean.ipynb`

Loads the full UCMR5 dataset (1,928,117 rows) and filters to PFOA and PFOS only. Drops three columns that are entirely empty. Exports the cleaned dataset for use in the next notebook.

Output: `ucmr5_pfoa_pfos.csv` with 128,400 samples and 8,648 detections.

### 2. `02_analysis.ipynb`

Averages PFOA and PFOS concentrations per entry point (PWSID + FacilityID). Removes one PWS (NV0000167) with a missing FacilityID. Merges with SDWIS population data (systems without population data are excluded).

- **Population per entry point (`Ep_Population`):** each system's population is divided equally across its entry points. This is used to estimate exposure.
- **Population bin:** each entry point is assigned to a bin based on the total population served by its water system (PWS), consistent with the national system counts and the system-size cost estimates.
- **EPs per system:** calculates the average number of entry points per system in each population bin.

Outputs:
- `ep_table.csv`: 26,274 unique entry points across 10,187 systems, with average concentrations, population, and population bin
- `eps_per_pws_by_bin.csv`: average entry points per system in each population bin

### 3. `03_scaling.ipynb`

Scales UCMR5 findings to national estimates. Filters SDWIS to active Community Water Systems (CWS) and Non-Transient Non-Community Water Systems (NTNCWS) with a valid water source, and counts them by population bin (66,493 systems total). Calculates the percent of entry points exceeding each threshold per bin, then applies:

National PWS count in bin × average EPs per PWS in that bin × exceedance rate in that bin

Output: `final_national_impact.csv` with estimated EPs requiring treatment per bin for thresholds of 4, 8, 12, 20, and 40 ng/L.

### 4. `04_cost_risk_treatment_analysis.ipynb`

Uses `ep_table.csv` and `final_national_impact.csv` to estimate national treatment costs and exposure reduction. Assumes 2 L/day water intake for exposure calculations. Maps national EP counts to annualized cost per EP from the Corona memo by population bin. Also calculates cost-effectiveness as million dollars per gram of PFAS removed.

Thresholds: 4, 8, 12, 20, and 40 ng/L.

Key results (`current_work/`):

| Threshold | Annual cost ($M) | PFAS removed (mg/day) | Cost-effectiveness ($M per gram) |
|---|---|---|---|
| 4 ng/L | 2,631 | 965 | 7.47 |
| 8 ng/L | 1,207 | 683 | 4.84 |
| 12 ng/L | 678 | 522 | 3.56 |
| 20 ng/L | 269 | 300 | 2.45 |
| 40 ng/L | 96 | 86 | 3.05 |

## Output Files

| File | Produced By | Contents | In Repo |
|---|---|---|---|
| `ucmr5_pfoa_pfos.csv` | `01_filter_clean.ipynb` | Cleaned PFOA/PFOS sample data | Yes |
| `ep_table.csv` | `02_analysis.ipynb` | Entry point summary with population and bin | Yes |
| `eps_per_pws_by_bin.csv` | `02_analysis.ipynb` | Average entry points per system by population bin | Yes |
| `final_national_impact.csv` | `03_scaling.ipynb` | National scaling estimates by threshold | Yes |
| Figures (`.png`) | `04_cost_risk_treatment_analysis.ipynb` | Cost–risk curve, concentration, and exceedance figures | Yes |

## Dependencies

- Python 3.11
- pandas, numpy, matplotlib, seaborn, jupyter, openpyxl, scipy

Use `environment.yml` to set up the conda environment:

```bash
conda env create -f environment.yml
conda activate pfas_analysis
```

# Singapore Housing Data Analysis and Tableau Preparation

A data engineering and exploratory analysis project preparing Singapore property transactions, amenities, points of interest and spatial information for housing-market visualisation in Tableau.

**Technologies:** Python, pandas, NumPy, Matplotlib, Seaborn; Tableau (downstream visualisation)

**Academic module:** Data Analysis and Visualisation (Singapore Polytechnic)

## Approach

- Explore property transactions, spatial metrics, amenities, points of interest and subzones; audit missing records, duplicate IDs and inconsistent values.
- Standardise property and amenity information, derive transaction years, convert transport times from seconds to minutes and calculate an amenity score.
- Merge spatial information and planning-area names into a transaction-level dataset, preserving transactions without matching supporting records.
- Apply a targeted haversine-distance check to suspicious missing or zero MRT proximity counts and document before-and-after results.
- Export the master dataset and audit charts for downstream analysis.

## Results

The final notebook exports **517,588 transaction records with 23 columns and no duplicate rows** to `datasets/cleaned_master.csv`. The audit shows missing spatial metrics on 330 transaction rows, and missing amenity data is represented as an amenity score of zero rather than confirmed lack of amenities. The MRT correction applies only to the selected suspicious areas, not to every spatial record.

See the [final dataset visual audit](visuals/cleaned_master_audit.png) for price trends, planning-area comparisons, amenity relationships and missing-data coverage.

## Repository structure

- [`davi_ca1.ipynb`](davi_ca1.ipynb) — cleaning, merging, geospatial correction and audit.
- `datasets/` — five original CSV inputs plus `cleaned_master.csv`.
- `visuals/` — exploratory and validation charts exported by the notebook.

## Getting started

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn
jupyter notebook davi_ca1.ipynb
```

Run the notebook from the repository root with the supplied datasets and `visuals/` directory in place. Alternatively, connect to `datasets/cleaned_master.csv` as a text-file data source in Tableau to create the visual analysis directly.

The Tableau workbook is not included in this repository; the cleaned dataset and Python preparation workflow are available.

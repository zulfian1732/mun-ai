# Reference datasets

These datasets are used by the developer test mode (`mun-ai -t DATASET CATEGORY`).

**The data files are not included in this repository.** Download each dataset from its source, convert it to Parquet (Parquet is recommended; [Munquet](https://gitlab.com/zulfian1732/munquet) can convert CSV), and place it in this folder with the exact file name below. Please follow each source's license and terms.

| `-t` name | Expected file name | Source | License |
|---|---|---|---|
| `gold` | `gold.parquet` | Financial Time Series Course Dataset (Prof. Alex Trindade) | Not specified |
| `covid` | `covid_data.parquet` | Datasets, COVID-19 Dataset | ODC-PDDL |
| `enthalpy` | `enthalpy_files.parquet` | CRAFTED Dataset 2.0.1 (Zenodo) | CDLA-Sharing-1.0 |
| `yellow_trip` | `yellow_tripdata_2023-01.parquet` | NYC TLC Yellow Taxi Trip Records | NYC Open Data Terms of Use |
| `bike_hour` | `bike_hour.parquet` | Bike Sharing Dataset (UCI) | CC BY 4.0 |
| `rossmann_train` | `rossmann_train.parquet` | fast.ai course data archive | Not specified |
| `online_retail` | `online_retail_II.parquet` | Online Retail II (UCI) | CC BY 4.0 |

---

## 01 — Gold Daily Fixing Price (`gold`)

- **Source:** Financial Time Series Course Dataset, curated by Prof. Alex Trindade, Texas Tech University (`Gold.csv`). <https://alextrindade1.github.io/tsdata/>
- **Direct link:** <https://alextrindade1.github.io/tsdata/FTSdatasets/Gold.csv>
- **Data description:** Daily Gold Fixing Price at 10:30 AM London time, denominated in USD per Troy Ounce, covering January 3, 1995, to November 10, 2016.
- **License:** No explicit license specified by the source repository.
- **Data preparation:** The original CSV file (`Gold.csv`) was converted to Apache Parquet format. All original columns and data values were retained without modification.

## 02 — COVID-19 Aggregated Data (`covid`)

- **Source:** Datasets, COVID-19 Dataset (`countries-aggregated.csv`). <https://github.com/datasets/covid-19/blob/main/data/countries-aggregated.csv>
- **License:** Open Data Commons Public Domain Dedication and License (ODC-PDDL).
- **Data preparation:** The COVID-19 CSV was converted to Apache Parquet, with no values changed.
- **Note:** `Confirmed` and `Deaths` are cumulative running totals. Use "maximum", not "sum", when asking about them.

## 03 — CRAFTED Enthalpy (`enthalpy`)

- **Source:** CRAFTED Dataset (Version 2.0.1), Zenodo. <https://doi.org/10.5281/zenodo.10120180>
- **Direct link:** <https://zenodo.org/records/10120180/files/CRAFTED-2.0.1.tar.xz?download=1>
- **License:** Community Data License Agreement – Sharing, Version 1.0 (CDLA-Sharing-1.0). <https://cdla.dev/sharing-1-0/>
- **Data preparation:** The Enthalpy CSV files were consolidated into one dataset. The leading `#` of each header line was removed. Three columns (`Gas`, `Temperature_K`, `File`) were extracted from the file names. The measurement values were left unchanged. The result was converted to Apache Parquet. The folder also contains hidden files (names starting with `.`) that hold no data. They were skipped. The Parquet file is built from the other 97,704 CSV files.
- **Columns in the Parquet file used for testing:** `Pressure_Pa`, `Enthalpy_kj/mol`, `Uncertainty_kj/mol`, `Gas`, `Temperature_K`, `File`.
- **Note for reproducing:** The three extra columns are not in the original files. You can create them with the script below, run inside the `ENTHALPY_FILES` folder of CRAFTED-2.0.1 (it needs `pandas` and `pyarrow`). To run the test questions as I did, use the same column names.

<details>
<summary>Script to build <code>enthalpy_files.parquet</code></summary>

```python
"""
Build enthalpy_files.parquet from the CRAFTED ENTHALPY_FILES CSV files.
Run it inside the ENTHALPY_FILES folder (CRAFTED-2.0.1 root).
Requires: pandas and pyarrow.
Assumes every file name ends with _<Gas>_<Temperature_K>.csv
Hidden files (names starting with ".") are skipped.
"""
from io import StringIO
from pathlib import Path

import pandas as pd

frames = []

for f in sorted(Path(".").glob("*.csv")):
    if f.name.startswith("."):
        continue  # hidden files hold no data
    
    parts = f.stem.split("_")
    gas = parts[-2]
    temperature = int(parts[-1])
    
    with open(f, "r", encoding="utf-8", errors="ignore") as fh:
        lines = fh.readlines()
        
    # Remove the leading "# " from the header line only
    lines[0] = lines[0].lstrip("# ").strip() + "\n"
    df = pd.read_csv(StringIO("".join(lines)))
    
    if df.empty:
        continue
    
    # Three extra columns taken from the file name
    df["Gas"] = gas
    df["Temperature_K"] = temperature
    df["File"] = f.name
    frames.append(df)
        
if frames:
    data = pd.concat(frames, ignore_index=True)
    data.to_parquet("enthalpy_files.parquet", index=False)
    print("Done. Total rows:", len(data))
else:
    print("No valid data found.")
```

</details>

## 04 — NYC Yellow Taxi Trip Records (`yellow_trip`)

- **Source:** New York City Taxi and Limousine Commission (NYC TLC), Yellow Taxi Trip Records (January 2023). <https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page>
- **Direct link:** <https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2023-01.parquet>
- **Usage terms:** NYC Open Data Terms of Use.
- **Data selection:** Only Yellow Taxi trip records from January 2023 were selected from the original dataset.
- **Note:** The file is already in Parquet format. It contains pickup dates outside January 2023 (some as early as 2008).

## 05 — Bike Sharing, Hourly (`bike_hour`)

- **Source:** Fanaee-T, H. (2013). *Bike Sharing Dataset*. UCI Machine Learning Repository. <https://doi.org/10.24432/C5W894>
- **Direct link:** <https://archive.ics.uci.edu/static/public/275/bike+sharing+dataset.zip>
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Data selection:** Only the hourly dataset (`hour.csv`) was selected. The daily dataset (`day.csv`) was excluded.
- **Data preparation:** The original hourly CSV file (`hour.csv`) was converted to Apache Parquet format. All original columns and measurement values were retained without modification.

## 06 — Rossmann Store Sales, Train (`rossmann_train`)

- **Source:** fast.ai course data archive (`rossmann.tgz`). <https://files.fast.ai/part2/lesson14/rossmann.tgz>
- **License:** No explicit license specified by the source.
- **Data selection:** Only the training file (`train.csv`) was selected from the archive. All other files in the archive were excluded.
- **Data preparation:** The original CSV file (`train.csv`) was converted to Apache Parquet format. All original columns and data values were retained without modification.

## 07 — Online Retail II (`online_retail`)

- **Source:** Chen, D. (2012). *Online Retail II*. UCI Machine Learning Repository. <https://doi.org/10.24432/C5CG6D>
- **Direct link:** <https://archive.ics.uci.edu/static/public/502/online+retail+ii.zip>
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0).
- **Data description:** Transactions of a UK-based, non-store online retailer, covering December 1, 2009, to December 9, 2011.
- **Data preparation:** The two worksheets of the original Excel file (`online_retail_II.xlsx`, 2009-2010 and 2010-2011) were combined into one table and saved as Parquet. No rows or values were changed.


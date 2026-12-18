# European Airbnb Market Analysis - DWH Project

## Overview
This project builds an end-to-end Data Warehouse for analyzing 51,707 cleaned Airbnb records across 10 European cities. The architecture follows the **Medallion Architecture** (Bronze, Silver, Gold).

## Project Structure
- **`1_bronze_layer/`**: Raw CSV data ingestion.
- **`2_silver_layer/`**: Data cleaning, handling missing values, and building the master dataset.
- **`3_gold_layer/`**: SQL scripts defining the Star Schema (Fact and Dimension tables).
- **`4_powerbi_dashboard/`**: The final interactive Power BI dashboard.
- **`other_scripts/`**: Additional exploratory and web scraping scripts.

## How to Run

From the repository root, with Python and `pandas` installed:

```sh
python -m pip install pandas
(cd 1_bronze_layer && python ingest_bronze.py)
(cd 2_silver_layer && python process_silver.py)
(cd 3_gold_layer && python build_gold_dwh.py)
```

These commands regenerate the Bronze and Silver outputs, the Gold fact dataset, and a grouped summary. The Gold output was verified locally: 51,707 records across 10 cities. The SQL file is a reference schema and is not needed to reproduce the CSV pipeline. The included city enrichment is reused; a live scraping run is not required.

Open `4_powerbi_dashboard/powerbi_dashboard_airbnb.pbix` in Power BI Desktop to inspect the dashboard. If refreshing the existing report, point its Power Query sources at the local files after cloning. The CSV pipeline here was tested independently; rendering the PBIX was not tested in this environment.

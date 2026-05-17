# 🚕 Optimising NYC Taxi Operations
### End-to-end data analysis of 2023 NYC Yellow Taxi trip records — uncovering demand patterns, revenue insights, and operational strategies.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Key Findings](#-key-findings)
- [Methodology](#-methodology)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Results & Recommendations](#-results--recommendations)

---

## 🗽 Project Overview

This project performs a comprehensive analysis of NYC Yellow Taxi trip data for the full year of 2023. The goal is to extract actionable insights that can help optimise:

- **Routing & Dispatching** — reduce idle time and congestion exposure
- **Zone-level Cab Positioning** — meet demand where and when it exists
- **Pricing Strategy** — maximise revenue per mile across trip types

The analysis spans data cleaning, exploratory data analysis, geospatial mapping, and strategic recommendations — all grounded in data from over **286,000 cleaned trip records** sampled across 12 monthly files.

---

## 📦 Dataset

The raw dataset is **not included** in this repository due to file size constraints.

Download the NYC TLC Yellow Taxi trip records (2023) directly from the official source:

🔗 [NYC Taxi & Limousine Commission — Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

> Download all 12 monthly `.parquet` files for Yellow Taxis (2023) and place them in a folder called `data/raw/`.

The taxi zone shapefile used for geospatial mapping is included in this repo under `data/taxi_zones/`.

---

## 📁 Project Structure

```
nyc-taxi-operations/
│
├── raw/                        # ⚠️ Not included — download from TLC (see above)
│   ├── yellow_tripdata_2023-01.parquet
│   ├── yellow_tripdata_2023-02.parquet
│   └── ... (12 files total)
│ 
├── taxi_zones/                 # ✅ Included — NYC taxi zone shapefile
│   ├── taxi_zones.shp
│   ├── taxi_zones.dbf
│   ├── taxi_zones.prj
│   └── taxi_zones.shx
├── nyc_taxi_analysis.ipynb     # ✅ Main analysis notebook
│
├── requirements.txt                # ✅ Python dependencies
├── .gitignore                      # ✅ Excludes raw parquet files
└── README.md                       # ✅ You are here
```

---

## 🔍 Key Findings

### ⏱️ Demand Patterns
| Dimension | Finding |
|-----------|---------|
| Busiest hour | **6 PM** (~404,640 estimated city-wide trips) |
| Peak window | **3 PM – 8 PM** consistently highest across weekdays |
| Busiest months | **May** and **October** |
| Slowest months | **July – September** (summer dip) |
| Weekday vs Weekend | Weekdays have a sharp 7–9 AM commuter spike; weekends peak late night |

### 📍 Top Pickup Zones
| Rank | Zone | Borough |
|------|------|---------|
| 1 | JFK Airport | Queens |
| 2 | Upper East Side South | Manhattan |
| 3 | Midtown Center | Manhattan |
| 4 | Upper East Side North | Manhattan |
| 5 | Penn Station / Madison Sq West | Manhattan |

### 💰 Revenue
| Quarter | Revenue Share |
|---------|--------------|
| Q4 | **26.9%** |
| Q2 | **26.7%** |
| Q1 | 23.9% |
| Q3 | 22.6% (summer dip) |

### 🚦 Correlations
- **Trip distance ↔ Fare amount**: Pearson r = **0.953** (very strong)
- **Trip duration ↔ Fare amount**: r = **0.844**
- **Passenger count ↔ Fare amount**: r = **0.038** (negligible)
- **Distance ↔ Tip (credit card only)**: r = **0.729**

---

## 🧪 Methodology

### 1. Data Preparation
- Loaded 12 monthly `.parquet` files; sampled **1% per file** for memory efficiency
- Combined into a single dataframe (capped at 300,000 rows)

### 2. Data Cleaning
- Reset index, dropped `store_and_fwd_flag`
- Merged inconsistently-cased `Airport_fee` / `airport_fee` columns
- Imputed missing values: `passenger_count` and `RatecodeID` → median/mode; `congestion_surcharge` → 0
- Removed outliers: >6 passengers, >250 mile trips, fares >$500, payment type 0
- Derived features: `pickup_hour`, `pickup_day`, `pickup_month`, `trip_duration`
- Removed trips under 1 min or over 300 mins
- **Final cleaned dataset: 286,507 rows × 21 columns**

### 3. Exploratory Data Analysis
- Temporal analysis: hourly, daily, monthly, quarterly trends
- Spatial analysis: choropleth map of trip volumes by NYC taxi zone
- Correlation analysis: fare vs distance, duration, passenger count, tips
- Vendor comparison: Creative Mobile Tech vs VeriFone — fare per mile by hour and distance tier
- Night vs day revenue split (12% night / 88% day)
- Pickup/dropoff imbalance analysis for repositioning opportunities

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data loading, cleaning, aggregation |
| `pyarrow` | Parquet file reading |
| `matplotlib` | Visualisations |
| `geopandas` | Geospatial zone mapping |
| `numpy` | Numerical operations |
| Google Colab | Development environment |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/nyc-taxi-operations.git
cd nyc-taxi-operations
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the dataset
Download all 12 monthly Yellow Taxi `.parquet` files from the [NYC TLC website](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) and place them in `data/raw/`.

### 4. Run the notebook
Open `notebooks/nyc_taxi_analysis.ipynb` in Jupyter or Google Colab and run all cells top to bottom.

> **Note:** If running on Google Colab, mount your Drive and update the `DATA_PATH` variable at the top of the notebook to point to your parquet files.

---

## 📋 Results & Recommendations

### 🗺️ Routing & Dispatching
- Increase cab availability in high-demand zones during **6–9 PM** and **8–9 AM** weekdays
- Flag slow Manhattan crosstown routes (zones 100, 186) during **12–5 PM** in dispatch algorithms
- Align driver schedules to weekday commuter peaks vs weekend late-night patterns
- Implement repositioning incentives for high-dropoff / low-pickup zones (e.g. Newark Airport, Bushwick North)

### 📍 Zone Positioning
- Maintain minimum cab reserves at **Midtown Manhattan, JFK, LaGuardia, Penn Station** at all times
- Deploy extra cabs near **East Village, West Village, Hell's Kitchen** after 10 PM on weekends
- Scale up fleet coverage during **Q2 and Q4** (peak demand periods)
- Introduce in-app nudges or promotional pricing for low-pickup zones to reduce deadhead mileage

### 💲 Pricing Strategy
- Introduce a **minimum flat fare** for sub-2-mile trips (currently highest per-mile rate but low total revenue)
- Modest fare increase on **5–10 mile trips** — largely airport runs with inelastic demand
- Formalise a **night surcharge** for 11 PM – 5 AM to capture the premium demand segment
- Implement a **group surcharge** — larger groups currently get a significantly lower per-person per-mile rate
- Tip coaching for drivers on short group trips, which tend to attract below-average tips

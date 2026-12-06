# Hotel Booking Demand – Cancellations & Revenue Analysis (Microsoft Fabric)

**Course:** MADSC102 – Unlocking the Power of Big Data · Final Exam, Term 1
**Student:** Winnie Wambui Nduati
**Platform:** Microsoft Fabric (Lakehouse, PySpark notebooks, SQL analytics endpoint, Power BI)

## Project goal

Find out what drives hotel booking cancellations and how much revenue the hotels actually earn, using an end-to-end big data workflow in Microsoft Fabric: ingestion → cleaning → Delta tables → SQL analysis → dashboard.

## Dataset

- **Source:** [Hotel Booking Demand – Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) (Option B: Kaggle CSV)
- **Size:** 119,390 bookings × 32 columns, one file (`hotel_bookings.csv`, ~16 MB)
- **Scope:** a city hotel in Lisbon and a resort hotel in the Algarve, arrivals July 2015 – August 2017
- The CSV is not stored in this repo; download it from the Kaggle link above.

## Architecture

```
Kaggle CSV
   │  upload
   ▼
Lakehouse Files/Raw/hotel_bookings.csv
   │  01_ingestion (PySpark)
   ▼
hotel_bookings_raw        (bronze – untouched, all text)
   │  02_cleaning (PySpark)
   ▼
hotel_bookings_clean      (silver – typed, cleaned, 42 columns)
   │
   ├──► monthly_kpis      (gold – 52 rows: hotel × month)
   ├──► SQL analytics endpoint (5 T-SQL queries)
   ├──► Power BI dashboard
   └──► 04_ml_cancellation (MLlib random forest)
```

All tables are stored as **Delta tables** in the Fabric Lakehouse.

## Cleaning steps (02_cleaning)

1. Converted the text values `NULL` and `NA` into real nulls (children: 4, country: 488, agent: 16,340, company: 112,593).
2. Cast every column to its correct type (integers, `adr` as double, `reservation_status_date` as date).
3. Filled `children` with 0 and `country` with "Unknown"; merged meal "Undefined" into "SC" (both mean no meal).
4. Replaced `agent` and `company` with yes/no flags (`has_agent`, `has_company`); dropped `company` (94% empty).
5. Removed 180 bookings with zero guests and 2 impossible prices (one negative, one of 5,400 per night) → **119,208 rows**.
6. Built new columns: `arrival_date`, `arrival_month_start`, `total_nights`, `total_guests`, `booking_status`, `revenue` (earned only on non-canceled bookings), `lead_time_group`, `season`.
7. Checked duplicates: 31,984 identical rows were **kept**, because the dataset has no booking ID and identical rows can be real separate bookings (e.g. group bookings).

## Repository contents

| Folder / file | What it contains |
| --- | --- |
| `notebooks/01_ingestion.ipynb` | Reads the CSV from the Lakehouse and saves the raw Delta table |
| `notebooks/02_cleaning.ipynb` | Cleaning, feature engineering, clean + summary Delta tables |
| `notebooks/03_exploration.ipynb` | Profiling, cancellation analysis, correlations, key findings |
| `notebooks/04_ml_cancellation.ipynb` | Bonus: cancellation prediction model |
| `sql/` | 5 T-SQL analytical queries run in the SQL analytics endpoint |
| `Hotel Booking Dashboard.pbix` | Power BI dashboard |
| `screenshots/` | Proof of each step: upload, tables, SQL results, dashboard |

## SQL analysis

| Query | Business question |
| --- | --- |
| Q1 – Cancellation by hotel and deposit type | Which booking policies carry the most cancellation risk? |
| Q2 – Monthly revenue with month-over-month change | How seasonal is the business? (CTE + `LAG` window function) |
| Q3 – Top 10 source countries | Where do guests come from, and who cancels most? |
| Q4 – Lead time vs cancellation | Should far-ahead bookings require a deposit? |
| Q5 – Special requests vs cancellation | Do engaged guests cancel less? |

## Key insights

- **City Hotel cancels far more:** 41.8% of bookings vs 27.8% for the Resort Hotel.
- **Booking early means cancelling more:** 9.6% cancellation for bookings made 0–7 days ahead vs 57.0% for 180+ days ahead.
- **Committed guests ask for things:** more special requests → fewer cancellations (correlation ≈ −0.24).
- **Surprising result:** "Non Refund" bookings show a 99.4% cancellation rate, probably due to how group/agency blocks were recorded. This should be checked with the hotel before acting on it.

**Recommendation:** require a deposit on long-lead bookings, and send reminders to guests who made no special requests.

## Dashboard

Power BI report connected to the Lakehouse SQL analytics endpoint, with:

- 4 KPI cards: Total Bookings, Cancellation Rate, Earned Revenue, Avg Daily Rate
- 4 charts: monthly earned revenue by hotel, cancellation rate by lead time, bookings by market segment, top 10 countries
- 4 slicers: hotel, year, customer type, deposit type

![Dashboard](screenshots/04_dashboard.png)

**Note:** workspace creation is disabled for students on the school tenant, so a Direct Lake semantic model could not be saved in the Fabric service. Power BI Desktop was connected instead to the Lakehouse **SQL analytics endpoint** (Import mode, Microsoft account sign-in).

## Bonus: machine learning (04_ml_cancellation)

- **Model:** PySpark MLlib random forest classifier (50 trees, max depth 8) in a pipeline with StringIndexer, OneHotEncoder and VectorAssembler.
- **Data split:** 80% train / 20% test (seed 42).
- **Results on test data:** AUC ≈ 0.87, accuracy ≈ 81%, F1 ≈ 0.79.
- **Top drivers:** deposit type, lead time, previous cancellations, special requests, parking spaces requested.
- **Data leakage avoided:** `reservation_status` and `reservation_status_date` were excluded, because they already reveal whether the booking was canceled.
- Predictions were saved to the Delta table `cancellation_predictions`.

## How to reproduce

1. Download `hotel_bookings.csv` from Kaggle and upload it to a Fabric Lakehouse under `Files/Raw/`.
2. Run the notebooks in order: `01_ingestion` → `02_cleaning` → `03_exploration` → `04_ml_cancellation`.
3. Run the queries in `sql/` in the Lakehouse SQL analytics endpoint.
4. Open `Hotel Booking Dashboard.pbix` in Power BI Desktop and point the data source at your own SQL analytics endpoint.

# Visualizing Housing Market Trends: Sale Prices & Features (Tableau)

## What's in this package

| File | Purpose |
|---|---|
| `housing_sales_data.csv` | Main dataset — 4,500 residential sales. Load this as your primary Tableau data source. |
| `summary_price_by_age_renovation.csv` | Pre-aggregated: avg/median price by house-age bucket × renovation status. |
| `summary_price_by_bed_bath_floor.csv` | Pre-aggregated: avg price by bedrooms/bathrooms/floors combo. |
| `summary_price_by_zipcode.csv` | Pre-aggregated: price and volume by zip code / market tier. |
| `data_dictionary.md` | Field-by-field definitions. |
| `dashboard_preview.html` | Interactive preview of the dashboard layout (open in a browser) — a stand-in you can reference while building the real Tableau workbook. |

**Note on the data:** I don't have access to a real MLS/county sales export, so `housing_sales_data.csv` is a **synthetically generated dataset** (4,500 rows) built to mirror the structure and realistic relationships of a typical residential sales dataset — the same shape used in the classic King County House Sales dataset (price, bedrooms, bathrooms, sqft, floors, condition, grade, year built, year renovated, zip, lat/long). Price is modeled from the features with realistic noise, so correlations (bigger/newer/renovated/higher-grade homes → higher price) behave the way real data would, which makes it usable for practicing exactly the analysis described in the project brief. **Swap in your real sales extract when you have one** — same column names will drop straight in.

I can't generate an actual `.twbx` file directly (Tableau's packaged workbook format isn't something this environment can author), so this package gives you the ready-to-load data plus the exact build steps below.

---

## Data dictionary (key fields)

- **price** — sale price (USD)
- **date** — sale date
- **bedrooms / bathrooms / floors** — structural features
- **sqft_living / sqft_lot / sqft_above / sqft_basement** — square footage
- **condition** (1–5) / **grade** (3–13) — quality/build-quality ratings
- **waterfront / view** — 0/1 flag and 0–4 view score
- **yr_built / yr_renovated** — 0 in yr_renovated means never renovated
- **house_age** — sale_year − yr_built
- **years_since_renovation** — years since last renovation (or house_age if never renovated)
- **renovated_flag** — "Renovated" / "Not Renovated"
- **zipcode / market_tier** — location and tier (Entry / Mid / Premium)
- **lat / long** — for map visuals

---

## Build guide: recreate the dashboards in Tableau

1. **Connect** → Text File → `housing_sales_data.csv`.
2. Create calculated fields (or use `house_age` / `years_since_renovation`, already computed):
   - `Age Bucket`: e.g. IF `house_age` <= 10 THEN "0-10" ELSEIF ... END
3. **Sheet 1 — Price vs. House Age (renovated vs. not)**
   Scatter: `house_age` (x) vs `price` (y), color = `renovated_flag`, trend lines on.
4. **Sheet 2 — Renovation Impact**
   Bar chart from `summary_price_by_age_renovation.csv`: `age_bucket` (x) vs `avg_price` (y), split by `renovated_flag`.
5. **Sheet 3 — Bedrooms/Bathrooms/Floors Heatmap**
   Highlight table: rows = `bedrooms`, columns = `bathrooms`, color = `avg_price` (from `summary_price_by_bed_bath_floor.csv`).
6. **Sheet 4 — Geographic Price Map**
   Symbol map using `lat`/`long`, size = `price`, color = `market_tier`.
7. **Sheet 5 — Price Distribution**
   Box plot or histogram of `price`, filterable by `market_tier` / `condition` / `grade`.
8. **Dashboard**
   Combine sheets 1–5 on one dashboard canvas; add filters for `market_tier`, `renovated_flag`, `bedrooms`, and a date range filter on `date`. Add a summary KPI strip (avg price, median price, total sales, avg days-features) using the main data source.

This maps directly to the brief's requested variables: **years since renovation, house age, bathrooms, bedrooms, floors** → price/market behavior, plus the renovation-impact and age-distribution analysis.

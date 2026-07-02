# Data Dictionary — housing_sales_data.csv

| Column | Type | Description |
|---|---|---|
| id | integer | Unique property/sale ID |
| date | date | Sale date (YYYY-MM-DD) |
| price | integer | Sale price (USD) — **target/measure of interest** |
| bedrooms | integer | Number of bedrooms |
| bathrooms | float | Number of bathrooms (0.25 increments) |
| sqft_living | integer | Interior living space (sq ft) |
| sqft_lot | integer | Lot size (sq ft) |
| floors | float | Number of floors/levels |
| waterfront | 0/1 | Waterfront property flag |
| view | 0–4 | View quality score |
| condition | 1–5 | Overall condition rating |
| grade | 3–13 | Construction/design grade |
| sqft_above | integer | Square footage above ground |
| sqft_basement | integer | Square footage of basement |
| yr_built | integer | Year originally built |
| yr_renovated | integer | Year of last renovation (0 = never renovated) |
| house_age | integer | Sale year − yr_built |
| years_since_renovation | integer | Years since last renovation (= house_age if never renovated) |
| renovated_flag | text | "Renovated" / "Not Renovated" |
| zipcode | integer | Property zip code |
| market_tier | text | Entry / Mid / Premium, derived from zip code |
| lat / long | float | Coordinates for mapping |
| sqft_living15 | integer | Avg living space of 15 nearest neighbors |
| sqft_lot15 | integer | Avg lot size of 15 nearest neighbors |

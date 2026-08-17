### 1. Market Segmentation (K-Means Clustering)
To identify distinct profiles of EV adoption which correlate with logistics hubs:
- **Algorithm:** K-Means Clustering (`n_clusters=3`).
- **Input Features:** Scaled `Model Year` and `Electric Range`.
- **Outcome:** Segments vehicles into 3 distinct operational profiles, which helps visualize trends in fleet capabilities over time.

### 2. Multiple Linear Regression (OLS)
We use `statsmodels` to quantify the relationship between financial metrics and EV expansion:
- **Dependent Variable (y):** `EV_Adoption_Count` (Proxy for logistics expansion).
- **Independent Variables (X):** AMZN Stock `Close` price and trading `Volume`.
- **Outcome:** The Ordinary Least Squares (OLS) regression provides coefficients and p-values to determine if Amazon's market cap has a statistically significant predictive power over regional infrastructure expansion.

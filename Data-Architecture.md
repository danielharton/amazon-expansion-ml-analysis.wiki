### 1. Data Sources
- **Financial Data:** Retrieved dynamically via the `yfinance` API, extracting AMZN stock closing prices and volume metrics from 2015 to 2026.
- **Operational Data:** EV adoption records queried from the Washington State Open Data API.

### 2. Data Cleaning & Outlier Removal
Raw data inherently contains missing values and outliers. The pipeline performs:
- **Null Filtering:** Dropping records missing critical locational or model year data.
- **Percentile Filtering:** We utilize the 1st and 99th percentiles of `Electric Range` to remove unrealistic extreme values, ensuring a robust dataset for model training.

### 3. Feature Engineering
Before analysis, the data is preprocessed:
- **Encoding:** Categorical vehicle makes are encoded into numerical values using Scikit-Learn's `LabelEncoder`.
- **Scaling:** `Electric Range` and `Model Year` are standardized via `StandardScaler` to ensure our K-Means clustering algorithm is not biased by magnitude differences.

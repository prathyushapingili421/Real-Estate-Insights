# 🏘️ Real Estate Pricing Insights – Airbnb & Zillow Predictive Analytics  
**Machine Learning ▪ Market Trend Analysis ▪ Investment Decision Support**  
*Python • Pandas • XGBoost • Random Forest • LSTM • Power BI / Tableau*

---

## 📌 Project Overview

This project analyzes Airbnb rental listings and Zillow housing market values to understand real-estate pricing patterns and predict:

- **Airbnb nightly rental price**
- **Zillow home market value (Zestimate)**

The goal is to identify high-ROI investment properties by comparing **short-term rental profitability (Airbnb)** against **long-term value appreciation (Zillow)**.

---

## 🛠 Tech Stack

| Component | Technology Used |
|----------|-----------------|
| **Datasets** | Airbnb (InsideAirbnb), Zillow Research |
| **Languages** | Python (Pandas, NumPy, Seaborn, Matplotlib) |
| **Models** | XGBoost, Random Forest, LSTM, N-BEATS |
| **Visualization** | Power BI / Tableau |
| **Collaboration** | Jupyter Notebook, GitHub |

---

## 📂 Datasets

| Source | What it contains | Example Features |
|--------|------------------|------------------|
| **Inside Airbnb** | Listing-level rental data | beds, amenities, review score, availability, minimum nights |
| **Zillow Research** | Housing market & home value index (Zestimate) | city, sizeRank, home value, year/month trend |

---

## 🧠 Approach

### ✅ 1. Data Integration & Preprocessing
- Joined Airbnb listing data with Zillow home values based on **city + region**
- Feature engineering on amenities, review score, property type
- Outlier handling and normalization

### ✅ 2. Exploratory Data Analysis (EDA)
- Identified price drivers such as **number of beds, reviews, amenities**
- Examined Zillow appreciation trends across cities and counties
- Built **comparison dashboards** for Airbnb vs Zillow pricing

### ✅ 3. Machine Learning Modeling
Models used:

| Task | Model(s) | Outcome |
|------|----------|---------|
| Predict Airbnb rental price | Random Forest, XGBoost | Identified attributes influencing Airbnb price |
| Predict Zillow home value | LSTM, N-BEATS | Forecasted price trends |

Evaluation Metrics:
- **MAE (Mean Absolute Error)** → interpretability
- **R² (coefficient of determination)** → variation explained

---

## 📊 Dashboards & Insights

💡 *Power BI / Tableau dashboards created to visualize market opportunities.*

### Key insights:
- Listings with more **beds + higher review scores** yield higher rental prices.
- Zillow price index shows **steady appreciation** in certain metros (NYC, LA, Denver).
- Airbnb prices and Zillow home values tend to rise together in competitive cities.

---

## 🚀 Results

✅ Identified cities with strong **short-term cash flow (Airbnb)** and **long-term appreciation (Zillow)**  
✅ Models revealed features with highest impact on pricing (amenities, beds, location)  
✅ Dashboards enable investors to compare *ROI vs. property value*

## 📜 License
⚠️ For academic and learning use only.



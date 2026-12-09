# Lagos Residential Rent Estimator

An end-to-end machine learning web application that predicts fair annual residential rent (in Naira) across 18 Lagos neighbourhoods.

* **Live Prediction App:** https://lagos-rent-estimator-hgwlugahaetzyybwyudrri.streamlit.app/
* **Public Repository:** https://github.com/davidrollinspatience/lagos-rent-estimator
---

## 1. Project Question, User & Decision
* **Question:** What is a fair annual rent (in ₦) for a residential property in Lagos given its neighbourhood, property type, floor size, age, and servicing amenities?
* **Target User & Decision:** Designed for **Lagos letting agents and prospective tenants** to benchmark asking prices before signing a lease, helping tenants avoid overpaying and agents price listings realistically.
* **Data Source & Licence:** Course fallback dataset (`lagos-rent-listings.csv`, 2,436 synthetic Nigerian property listings provided under the Skillnaija course educational licence; repository code licensed under MIT).

---

## 2. Data Cleaning & Exploration Summary
* **Cleaning Steps (with row counts logged in `train_notebook.ipynb`):**
  1. Dropped exact duplicate listings (`2,436` raw rows).
  2. Parsed mixed currency formats (`₦2,400,000`, commas, and `2.4m` shorthand) into numeric `rent_clean` and removed rows with missing target values.
  3. Filtered extreme 10x entry-typo outliers below the 0.5th and above the 99th percentiles.
  4. Stripped unit text (`"sqm"`, `"km"`) from numeric columns, standardised inconsistent area spellings (`V.I`, `Lekki Ph 1`, `Ikeja G.R.A`) into 18 clean neighbourhoods, parsed mixed day-first dates, and set impossible build years (`<1950` or `>2026`) to missing for median imputation.
* **Exploratory Findings:** Five single-point charts in the notebook show that annual rents are strongly right-skewed, prime Island locations (Ikoyi, Victoria Island) rent at more than double the city-wide median, detached houses and serviced apartments carry steep premiums, and floor area (`size_sqm`) correlates positively with annual rent.

---

## 3. Model Evaluation & Leakage Check
All models were trained on `log1p(annual_rent_naira)` inside a `scikit-learn` `Pipeline` + `ColumnTransformer` fit strictly on the 80% training split (`random_state=42`) to prevent data leakage. Every feature used is known on the day a property is listed.

| Model | Test MAE (₦) | Test RMSE (₦) | Test R² |
| :--- | :---: | :---: | :---: |
| **Baseline (Median DummyRegressor)** | ₦1,042,324 | ₦1,703,885 | -0.079 |
| **Ridge Regression (Selected)** | **₦269,616** | **₦559,549** | **0.884** |
| **HistGradientBoostingRegressor** | ₦323,603 | ₦638,611 | 0.848 |

* **Model Choice:** **Ridge Regression** achieved the lowest test Mean Absolute Error (₦269,616—cutting baseline error by 74%) and highest $R^2$ (0.884) on log-transformed rent, while remaining fast, stable, and easy to explain.

---

## 4. Responsible Machine Learning & NDPA Note
* **Lawful Basis (NDPA):** This project uses synthetic course data containing no real individuals' personal records. If deployed on live property listings in Nigeria, processing would rely on **contractual necessity** (valuing a property at a landlord's or client's request) and data minimisation—collecting only physical property features and excluding landlord names, phone numbers, or tenant identities.
* **Profiling & Automated Decisions:** Because this model evaluates physical housing units rather than scoring individual people, it does not perform automated personal profiling under the Nigeria Data Protection Act (NDPA). Even so, predictions are presented strictly as an advisory benchmark alongside a human-review caveat, never as a binding pricing rule.
* **Proxy Features & Mitigation:** In Lagos, residential `area` correlates strongly with household income and regional/ethnic demographics. While neighbourhood location is essential to real estate valuation and must be retained for accuracy, all personal identifiers (landlord names, agent contacts, street-level house numbers) were excluded so the model prices physical property traits and local market rates rather than people.
* **Plain-Language Explanation:** Users receive clear, everyday feedback explaining why an estimate lands where it does—for example: *"Your estimated annual rent is higher than the Lagos median primarily because 3-bedroom serviced flats in Lekki Phase 1 command a strong neighbourhood and servicing premium."*

---

## 5. What I Would Do Next
1. **Collect Real Verified Transactions:** Partner with Lagos estate agencies (with NDPA data-processing agreements) to train on actual closed lease agreements rather than asking prices.
2. **Add Granular Utility Metrics:** Include estate power-band hours (Band A/B) and service-charge breakdowns, which heavily influence total housing cost in Lagos.
3. **Monitor Price Drift:** Schedule quarterly retraining to keep up with inflation and Naira exchange-rate shifts.

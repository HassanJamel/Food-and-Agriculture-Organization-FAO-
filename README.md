<p align="center">
  <a href="https://www.kaggle.com/writeups/hassanjameelahmed/food-and-agriculture-organization-fao" target="_blank">
    <img src="pakistan-healthy-diet-cost-fao.png" alt="pakistan" width="600">
  </a>
</p>

[dataset_description.md](https://github.com/user-attachments/files/24749560/dataset_description.md)
# Cost and Affordability of a Healthy Diet in Pakistan (2017–2026)

<div align="center">
  <img src="https://img.shields.io/badge/Data%20Source-FAO%20FAOSTAT-blue" alt="Data Source">
  <img src="https://img.shields.io/badge/Country-Pakistan-green" alt="Country">
  <img src="https://img.shields.io/badge/Period-2017--2026-orange" alt="Period">
  <img src="https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey" alt="License">
</div>

---

## Executive Summary

This dataset and analysis explore the **economic accessibility of nutritious food in Pakistan**. Between 2017 and 2024, the cost of a healthy diet in Pakistan increased by **163%**, from PKR 97 to PKR 256 per person per day. This crisis affects over **150 million people** – nearly 60% of the population – who cannot afford adequate nutrition.

---

## Table of Contents

1. [Dataset Description](#dataset-description)
2. [Key Findings](#key-findings)
3. [Data Dictionary](#data-dictionary)
4. [Economic Analysis](#economic-analysis)
5. [Forecasting Methodology](#forecasting-methodology)
6. [Future Projections](#future-projections)
7. [Policy Recommendations](#policy-recommendations)
8. [Arabic Summary](#arabic-summary)
9. [Kaggle Q&A](#kaggle-qa)
10. [Citation](#citation)

---

## Dataset Description

### Source

**Food and Agriculture Organization (FAO)** – [FAOSTAT Database](https://www.fao.org/faostat/en/#data/CAHD)  
**Domain:** Cost and Affordability of a Healthy Diet (CoAHD)

### Key Features

| Feature               | Description                                |
| --------------------- | ------------------------------------------ |
| **Temporal Coverage** | 8 years (2017–2024)                        |
| **Geographic Focus**  | Pakistan (UN M49 Code: 586)                |
| **Update Frequency**  | Annual (as released by FAO)                |
| **Last Release**      | July 2025 (SOFI Report)                    |
| **Data Quality**      | All values marked as "Estimated" (Flag: E) |

### Metrics Included

| Metric                              | Unit            | Description                                                                     |
| ----------------------------------- | --------------- | ------------------------------------------------------------------------------- |
| Cost of Healthy Diet (CoHD) – LCU   | PKR/person/day  | Daily cost in Pakistani Rupees                                                  |
| Cost of Healthy Diet (CoHD) – PPP   | Int$/person/day | International dollars (PPP adjusted)                                            |
| Prevalence of Unaffordability (PUA) | Percent (%)     | % of population unable to afford                                                |
| Number Unable to Afford (NUA)       | Millions        | Absolute number of people affected                                              |
| Component Costs (2021)              | LCU & PPP       | Breakdown by food category (Starchy, Animal, Legumes, Vegetables, Fruits, Oils) |

---

## Key Findings

### 1. Dramatic Cost Increase

| Year | Cost (PKR) | Change from 2017 |
| ---- | ---------- | ---------------- |
| 2017 | 97.34      | —                |
| 2020 | 126.96     | +30.4%           |
| 2023 | 241.77     | +148.4%          |
| 2024 | 256.13     | +163.2%          |

### 2. Massive Human Impact

- **2017**: 130.9 million people (58.6%) could not afford a healthy diet
- **2024**: 151.4 million people (60.3%) could not afford a healthy diet
- **Peak**: 2023 saw 157.9 million (63.8%) at the height of the crisis

### 3. Cost Composition (2021 Snapshot)

| Food Category        | Cost (PKR) | Share (%) |
| -------------------- | ---------- | --------- |
| Animal Source Foods  | 46.11      | 32.9%     |
| Fruits               | 32.77      | 23.4%     |
| Starchy Staples      | 19.15      | 13.7%     |
| Vegetables           | 16.58      | 11.8%     |
| Legumes, Nuts, Seeds | 14.04      | 10.0%     |
| Oils and Fats        | 11.68      | 8.3%      |

---

## Economic Analysis

### Why Are Costs Rising?

| Factor                   | Description                              | Impact                            |
| ------------------------ | ---------------------------------------- | --------------------------------- |
| **Inflation**            | Annual inflation exceeded 30% in 2023    | Direct price increases            |
| **Currency Devaluation** | PKR depreciated significantly vs USD     | Higher import costs               |
| **Climate Shocks**       | 2022 floods devastated 10+ million acres | Crop yield reduction              |
| **Energy Costs**         | Rising fuel/electricity prices           | Higher production/transport costs |
| **Global Supply Chains** | Post-pandemic disruptions                | Import delays and shortages       |

### PPP-Adjusted Perspective

When adjusted for Purchasing Power Parity:

- 2017: $2.97/person/day → 2024: $3.95/person/day (+33%)
- The PPP increase (33%) is much lower than LCU increase (163%), indicating that most of the local price increase is due to **currency devaluation** rather than real price changes.

---

## Forecasting Methodology

### Model Selection

**Polynomial Regression (Degree 2)** was chosen for its:

- Ability to capture the accelerating trend
- Simplicity and interpretability
- Strong fit to historical data

### Model Performance

| Metric   | Value  | Interpretation       |
| -------- | ------ | -------------------- |
| R² Score | 0.98+  | Excellent fit        |
| MAE      | ~5 PKR | Low average error    |
| RMSE     | ~7 PKR | Acceptable deviation |

### Limitations

- Based only on 8 data points (2017-2024)
- Does not account for policy interventions
- Climate shocks are unpredictable

---

## Future Projections

### Annual Forecast

| Year | Projected Cost (PKR) | Confidence |
| ---- | -------------------- | ---------- |
| 2025 | ~275–285             | Moderate   |
| 2026 | ~290–310             | Lower      |

### Daily Forecast (Q1 2026)

| Date         | Projected Cost (PKR) |
| ------------ | -------------------- |
| Jan 1, 2026  | ~280                 |
| Feb 1, 2026  | ~283                 |
| Mar 1, 2026  | ~286                 |
| Mar 31, 2026 | ~289                 |

_Note: Daily values are interpolated from annual projections for analytical purposes._

---

## Policy Recommendations

### Short-Term

- **Targeted Food Subsidies**: Focus on animal-source foods and fruits
- **Cash Transfer Programs**: Direct support to vulnerable households
- **Price Controls**: Temporary measures on essential commodities

### Medium-Term

- **Agricultural Investment**: Climate-resilient farming technologies
- **Import Diversification**: Reduce dependency on single-source imports
- **Storage Infrastructure**: Minimize post-harvest losses

### Long-Term

- **Nutritional Education**: Promote affordable, nutritious alternatives
- **Economic Stabilization**: Address macroeconomic factors (inflation, currency)
- **Social Safety Nets**: Sustainable food security programs

---

### Executive Summary

Pakistan has experienced a sharp increase in the cost of a healthy diet between 2017 and 2024.

**Key Findings:**

- The cost of a healthy diet increased from PKR 97 to PKR 256 per person per day (+163%)
- More than 150 million people (60% of the population) cannot afford a healthy diet
- Animal-source foods account for the largest share of the cost (33%)

**Causes:**

- The cost of a healthy diet increased from PKR 97 to PKR 256 per person per day (+163%)
- More than 150 million people (60% of the population) cannot afford a healthy diet
- Animal-source foods account for the largest share of the cost (33%)

**Future Projections:**

- From PKR 97 to PKR 256 per person per day (+163%)
- More than 150 million people (60% of the population) cannot afford a healthy diet
- Animal-source foods account for the largest share of the cost (33%)

**Recommendations:**

- Support basic food commodities
- Cash transfer programs for vulnerable households
- Investment in sustainable agriculture

---

## Kaggle Q&A

### What is the source of this data?

The data comes from the **Food and Agriculture Organization (FAO)** of the United Nations, specifically the FAOSTAT database under the Cost and Affordability of a Healthy Diet (CoAHD) domain.

### What does 'Flag: E' mean?

The 'Flag: E' indicates that values are **"Estimated"** based on FAO's standardized methodology using food price data and income distributions.

### How accurate are the 2025-2026 forecasts?

Forecasts are statistical projections based on historical trends. Actual values may differ due to:

- Policy interventions
- Unexpected economic shocks
- Climate events

### What is PPP (Purchasing Power Parity)?

PPP adjusts prices to a common currency (International Dollar) to allow comparisons between countries, accounting for differences in price levels.

### Can I use this data commercially?

Please refer to FAO's [Terms of Use](https://www.fao.org/contact-us/terms/en/). This analysis is provided under **CC BY-SA 4.0**.

### How was the daily forecast calculated?

Linear interpolation between annual projected values (mid-year to mid-year).

### Why focus on Pakistan?

Pakistan was selected as a case study due to its:

- Large population (230+ million)
- Significant food security challenges
- Recent economic and climate shocks

---

## Citation

### Dataset

```
FAO. 2025. FAOSTAT: Cost and Affordability of a Healthy Diet (CoAHD).
Food and Agriculture Organization of the United Nations.
https://www.fao.org/faostat/en/#data/CAHD
Accessed: January 2026
```

### This Analysis

```
Jameel, H. (2026). Cost and Affordability of a Healthy Diet in Pakistan (2017-2026):
A Data Story and Forecasting Analysis. Kaggle.
```

---

## Files in This Dataset

| File                                     | Description                |
| ---------------------------------------- | -------------------------- |
| `FAOSTAT_data_2017-2026.csv`             | Raw data from FAOSTAT      |
| `Cost of Healthy Diet in Pakistan.ipynb` | Complete analysis notebook |
| `dataset_description.md`                 | This documentation file    |

---

## Author

**Eng. Hassan Jameel**

---

<div align="center">
  <p><em>Thank you for exploring this data story!</em></p>
  <p>If you found this analysis useful, please upvote and share. 🙏</p>
</div>

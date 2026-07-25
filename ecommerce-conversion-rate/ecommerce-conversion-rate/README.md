# E-Commerce Conversion Rate Analysis

A data analysis project exploring the e-commerce purchase funnel — from product view to cart to purchase — and identifying which devices, traffic sources, and time periods convert best, using Python.

## 📌 Objective

To analyze website session data and understand:
- The conversion funnel: view → add to cart → purchase
- Conversion rate differences by device and traffic source
- Conversion trends over time and by day of week
- Revenue, average order value, and category performance

## 📂 Project Structure

```
ecommerce-conversion-rate/
├── data/
│   └── ecommerce_sessions.csv           # Session-level e-commerce dataset (2024)
├── notebooks/
│   └── ecommerce_conversion_rate.ipynb   # Main analysis notebook (with executed outputs)
├── requirements.txt                      # Python dependencies
├── .gitignore
├── LICENSE
└── README.md
```

## 📊 Dataset

`data/ecommerce_sessions.csv` contains **~58,000 website sessions for 2024** with the following columns:

| Column              | Description                                              |
|----------------------|------------------------------------------------------------|
| SessionID            | Unique session identifier                                    |
| Date                 | Date of the session                                          |
| Device               | Mobile / Desktop / Tablet                                      |
| TrafficSource        | Organic Search / Paid Search / Social Media / Email / Direct / Referral |
| CategoryViewed       | Product category viewed during the session                     |
| SessionDurationSec   | Session duration in seconds                                     |
| AddedToCart          | Whether the session resulted in an add-to-cart                  |
| Purchased            | Whether the session resulted in a completed purchase              |
| ItemsPurchased       | Number of items purchased (0 if not purchased)                    |
| Revenue              | Order revenue in $ (0 if not purchased)                            |

> Note: This dataset is synthetically generated for demonstration purposes, with cart and purchase probabilities modeled per device and traffic source, plus holiday-season and weekend effects. Replace it with a real analytics export (e.g. from Google Analytics, Shopify, or a data warehouse) to reproduce the analysis on actual site data.

## 🛠️ Setup & Usage

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd ecommerce-conversion-rate
   ```

2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook notebooks/ecommerce_conversion_rate.ipynb
   ```

## 📈 Analysis Overview

The notebook (`notebooks/ecommerce_conversion_rate.ipynb`) walks through:

1. **Data Loading & Cleaning** — loading the CSV, checking for missing values/duplicates, feature engineering (month, weekday, weekend flag).
2. **Funnel Overview** — session → cart → purchase counts and stage-to-stage conversion rates.
3. **Conversion Rate by Device & Traffic Source** — conversion and cart rates by device and channel, plus a device × traffic source heatmap.
4. **Conversion Trends Over Time** — monthly sessions and conversion rate, day-of-week conversion patterns.
5. **Revenue & Category Analysis** — revenue by category, average order value, order revenue distribution, and session duration vs. purchase outcome.
6. **Key Insights & Conclusion** — summarized findings and recommendations.

## 🔑 Key Findings

- The steepest funnel drop-off is between product view and add-to-cart.
- Desktop converts at a meaningfully higher rate than Mobile, despite Mobile driving more traffic.
- Email and Direct traffic convert best; Social Media traffic converts the least despite healthy volume.
- Conversion rate and session volume both rise notably in November-December (holiday season).
- Weekend sessions show a modest conversion lift over weekdays.
- Purchased sessions have longer session durations than non-purchased ones.

## 🧰 Tools Used

- Python 3
- pandas, numpy — data manipulation
- matplotlib, seaborn — visualization
- Jupyter Notebook — analysis environment

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

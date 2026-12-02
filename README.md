# Madinah Rental Market Analysis (Q1 2026): Best Options for Investors and Tenants

A data analysis of residential rents in Madinah city that answers two practical questions:

1. **Investor:** which neighborhoods and property types are the best options to buy and rent out?
2. **Tenant:** which neighborhoods give the best value for my property type, size and monthly budget?

The notebook is built around one principle: **only make a recommendation the data can actually support**, and show how much evidence stands behind every result.

---

## Data

- **Source:** [Saudi Open Data Portal: Rental indicators in Madinah region, Q1 2026](https://open.data.gov.sa/ar/datasets/view/2f6a8dc2-0f42-426f-892d-1f2b6d08693b/resources)
- **Raw size:** 1,158 rows, reduced to 538 rows for Madinah city and 319 residential rows
- **Fields:** neighborhood, property type, number of rental deals, average annual rent, average rent per m²
- **Property types:** Apartment, Studio, Floor, Villa, Duplex

| The data can answer | The data cannot answer |
|---|---|
| Rent per unit and per m² | Purchase prices, so no rental yield |
| Number of deals (a demand signal) | Vacancy, furnishing, building age |
| Implied unit size (rent ÷ rent per m²) | Distance to the Prophet's Mosque |

---

## Approach

**1. Cleaning and audit**
- Kept Madinah city only and translated the Arabic column names to English.
- Removed commercial rows: all 219 of them have rent = 0.
- Found that about 1 residential row in 5 rests on a single deal, so I added a minimum-evidence rule (`MIN_DEALS = 5`).

**2. Choosing the threshold, with evidence instead of guessing**
- Showed that rows with fewer deals sit further from the typical price (they are noisier).
- Showed that the rule keeps **99.1% of all deals**.
- Re-ran the rankings at thresholds from 3 to 30 to check that the conclusions do not depend on the chosen value.

**3. Market context**
- Demand concentration (Pareto-style chart): half of all apartment deals happen in **15 of 108 neighborhoods**.
- Spearman correlation between price and demand (**ρ = 0.42**).
- Four neighborhood segments from median splits: *Premium & busy*, *Value hotspot*, *Pricey smaller market*, *Cheap smaller market*.

**4. Investor score**
`investor_score = 100 × √(demand percentile × price percentile)`, computed within each property type. The geometric mean rewards neighborhoods that are strong on **both** demand and rent per m².

**5. Tenant value index**
`value_index = rent per m² ÷ median rent per m² of the same type` (below 1.0 means cheaper than typical), filtered to units at least as large as the typical unit.
A reusable `tenant_shortlist(type, max_monthly, min_area)` function builds a personal shortlist from a budget and a minimum size.

**6. Stress test**
The investor top 10 stays the same across thresholds from 3 to 20 deals, which shows the recommendation is robust.

---

## Key findings

- **30,062** residential deals across **108** neighborhoods; **apartments make up 94%** of them.
- The 10 busiest apartment neighborhoods hold **40%** of apartment deals.
- **18 "Value hotspot" neighborhoods** carry 26% of deals at a lower median rent per m² (118 SAR vs 138 SAR for *Premium & busy*). These are good entry candidates for investors with limited capital.
- **28 of 98** apartment neighborhoods are both cheaper per m² than typical **and** at least typical size: the best-value options for tenants.
- Studios show the highest rent per m², but that mostly reflects their small size, not stronger demand.

---

## Tools

`Python` · `pandas` · `matplotlib` · `seaborn` · `SciPy (Spearman correlation)` · `arabic-reshaper` + `python-bidi` (Arabic labels in charts) · `Google Colab`

---

## How to run

**Option 1: Google Colab (easiest)**
1. Open `Madinah_Rental_Analysis.ipynb` in Colab.
2. Run all cells: *Runtime → Run all*.
3. Upload the CSV file when the upload box appears.

**Option 2: Local Jupyter**
```bash
git clone https://github.com/<your-username>/madinah-rental-analysis.git
cd madinah-rental-analysis
pip install -r requirements.txt
jupyter notebook Madinah_Rental_Analysis.ipynb
```
The notebook reads the CSV from the `data/` folder automatically when it is not running in Colab.

---

## Repository structure

```
madinah-rental-analysis/
├── Madinah_Rental_Analysis.ipynb   # full analysis
├── data/
│   └── Rental indicators in Madinah region 1st Q 2026.csv
├── requirements.txt
└── README.md
```

---

## Limitations

- **No purchase prices:** investor results rank income and demand, not yield. Treat them as a shortlist to check against real prices.
- **One quarter only:** no trends or seasonality can be claimed.
- **Aggregated data:** each row is a neighborhood average, not an individual listing.
- **Implied size is approximate**, because it is calculated from two averages.
- **Thin markets:** floors, villas and duplexes have too few deals per neighborhood for reliable price rankings.

## Future work

- Add purchase prices to calculate real rental yield.
- Add more quarters to track trends.
- Add a location feature (distance to the Prophet's Mosque) to explain price differences.

---

## Author

**[Your Name]** · [LinkedIn](https://linkedin.com/in/your-profile) · [Email](mailto:you@example.com)

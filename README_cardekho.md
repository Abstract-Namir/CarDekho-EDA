# CarDekho Used Cars EDA

Exploratory data analysis of about 15,000 used cars listed on CarDekho (India), done in JupyterLab with pandas, NumPy, seaborn and matplotlib.

**Question:** what drives the selling price of a used car?

&nbsp;

---

## Dataset

**File:** `cardekho_EDA.csv` (15,411 rows, 13 columns after dropping the old index column)

| Column | Meaning |
|---|---|
| `car_name`, `brand`, `model` | Car identity |
| `vehicle_age` | Age in years |
| `km_driven` | Kilometres driven |
| `seller_type` | Dealer, Individual or Trustmark Dealer |
| `fuel_type` | Petrol, Diesel, CNG, LPG or Electric |
| `transmission_type` | Manual or Automatic |
| `mileage`, `engine`, `max_power`, `seats` | Engine and capacity details |
| `selling_price` | Price in rupees |

**Columns I created:** `price_lakh` (price in lakhs), `km_per_year` (km driven per year of age), `age_group` (new 0-2, mid 3-8, old 9+ years)

---

## What I did

1. **Inspected** the data: shape, types and summary statistics
2. **Cleaned** it: checked nulls, duplicates and impossible values
3. **Created features**: price in lakhs, km per year, age groups
4. **Explored single columns**: fuel, transmission, brands, price distribution
5. **Checked outliers** with boxplots and the IQR rule
6. **Compared groups** with `groupby` and `pivot_table`
7. **Explored relationships**: scatter plots, correlation heatmap, depreciation curve

---

## Key findings

| # | Finding |
|---|---|
| 1 | The data has no nulls or duplicates. Problems are outliers: a 5-year-old car with 3,800,000 km (likely a typo) and 2 cars with 0 seats. |
| 2 | Price is right-skewed: mean about **7.75 lakh** vs median about **5.56 lakh**. |
| 3 | **Engine power is the strongest numeric driver of price** (correlation 0.75), then engine size (0.59). `km_driven` alone has almost no relationship (-0.08). |
| 4 | Prices fall steadily with age: about **11.0 lakh** at age 1, **8.2 lakh** at age 5 and **5.0 lakh** at age 10. |
| 5 | Diesel cars average about **10.0 lakh** vs **5.7 lakh** for petrol. Automatics cost about 2.5-3 times more than manuals in every age group, partly because of brand and engine power. |
| 6 | Luxury brands with 50+ cars average 25-38 lakh: Land Rover (38.2), BMW (26.9), Jaguar (26.4), Mercedes-Benz (24.8). |
| 7 | Small groups (for example Electric, with only 4 cars) give unreliable averages. |

---

## Project files

```
cardekho-eda/
├── cardekho_eda_complete.ipynb   # the analysis
├── cardekho_EDA.csv              # the dataset
└── README.md
```

---

## How to run

```bash
pip install pandas numpy seaborn matplotlib jupyter
jupyter lab
```

1. Open `cardekho_eda_complete.ipynb`
2. Choose **Kernel → Restart Kernel and Run All Cells**

Keep the CSV in the same folder as the notebook.

---

## Limitations

- Outliers (such as the 3.8 million km car) were flagged but not removed.
- Averages for small groups are unreliable.
- Transmission, fuel and brand effects are mixed together, so the analysis shows association, not cause.

---

## Next step

Use age, engine, power, fuel and transmission to predict `selling_price` with scikit-learn regression.

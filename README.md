# International Sales — Exploratory Data Analysis (EDA)
**CodeAlpha Data Analytics Internship — Task 2**

Exploratory Data Analysis on an international sales export for an Indian ethnic-wear brand, with a focus on uncovering structural data-quality issues before drawing any business conclusions — not just running standard `.describe()` / `.info()` checks.

## 📌 Project Objective
1. Ask meaningful questions about the dataset before analysis
2. Explore data structure — variables and data types
3. Identify trends, patterns, and anomalies
4. Test hypotheses and validate assumptions using statistics and visualization
5. Detect potential data issues for further analysis

## 🔑 Key Finding (the part most analyses on this dataset miss)
The raw 37,432-row export is **not one consistent table** — it's three pieces stitched together:

| Segment | Rows | Description |
|---|---|---|
| Batch 1 | 0 – 18,634 | Correctly structured sales rows |
| Junk block | 18,635 – 19,675 | Leftover SKU list + Style/Stock summary table from another sheet, plus an embedded header row |
| Batch 2 | 19,676 – 37,431 | Real rows, but written under a **different column order** (no `Size`, plus a `Stock` field) |

Cross-checking on `(Date, Customer, SKU)` showed that **~97% of Batch 2 is an exact duplicate** of sales already present in Batch 1. Naively concatenating both halves and summing revenue would have overstated total sales by roughly 2x for ~17,000 rows. The notebook walks through detecting this, realigning Batch 2's columns to their true meaning, and producing a de-duplicated, analysis-ready dataset (`International_sale_Report_CLEAN.csv` — 19,156 rows: 18,635 product sales + 521 genuinely new shipping/label charge lines).

## 🛠 Tools Used
- Python (Pandas, NumPy)
- Matplotlib, Seaborn — visualization
- SciPy — hypothesis testing (ANOVA, t-tests)
- Google Colab

## 📂 Repository Structure
```
├── CodeAlpha_Task2_EDA_International_Sales.ipynb   # Full EDA notebook (run in Google Colab)
├── International_sale_Report.csv                   # Raw dataset, as provided
├── International_sale_Report_CLEAN.csv             # Cleaned, de-duplicated dataset (output of the notebook)
└── README.md
```

## ▶️ How to Run
1. Open `CodeAlpha_Task2_EDA_International_Sales.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload `International_sale_Report.csv` to the Colab session (or mount Google Drive).
3. Run all cells top to bottom — the notebook will reproduce `International_sale_Report_CLEAN.csv`.

## 📊 Summary of Findings
- **Data quality:** raw file contains a junk block and a duplicated, schema-shifted second batch (see above) — cleaned before any analysis.
- **Distribution:** order value is right-skewed; median is a more reliable "typical order" figure than the mean.
- **Concentration:** revenue is concentrated — a relatively small share of customers and styles account for a disproportionate share of total revenue (Pareto analysis).
- **Trend:** monthly revenue and order volume show clear seasonal movement across the ~1-year period covered.
- **Hypothesis testing:**
  - Order value differs significantly across size categories (one-way ANOVA).
  - Mean order value differs significantly between the first and second half of the period (t-test) — interpreted alongside the actual mean difference, not the p-value alone, given the large sample size.
  - Top-volume customers differ from the rest in average order value (t-test).
- **Other data-quality notes:** ~7.6% of product rows are missing a `SKU` despite having a `Style` (data-entry gap); `Size` values had inconsistent casing in the raw export and were standardized.

## 🔗 Related
This EDA feeds into **Task 3 (Data Visualization)** of the same internship, built on top of `International_sale_Report_CLEAN.csv`.

## 👤 Author
**Rohan Kumar**
Data Analytics Student, Vivekananda Global University (VGU CDOE)
[LinkedIn](https://linkedin.com/in/rohan-kumar-a01878371/)

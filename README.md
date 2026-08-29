# Online Retail — Customer Analytics & Segmentation

End-to-end analysis of one year of transactions (Dec 2010 – Dec 2011) from a UK-based
online gift retailer: data cleaning, exploratory data analysis, and **RFM-based customer
segmentation** with K-Means. Built as a data-analytics capstone.

**Dataset:** [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)
(`Online_Retail.xlsx`, ~541K transaction lines, 8 columns).

---

## Key results

| Metric | Value |
|---|---|
| Transactions (raw → clean) | 541,909 → 522,538 (96.4% retained) |
| Total revenue | £10,247,222 |
| Customers / products / countries | 4,334 / 3,908 / 38 |
| UK share of revenue | 85.1% |
| Peak month | 2011-11 (£1,452,116) |
| Top product by revenue | REGENCY CAKESTAND 3 TIER |
| Revenue from top 10% of customers | 61.4% |
| Repeat customers | 65.3% |
| Clustering | K-Means, k=4 (silhouette 0.338) |

### Customer segments (RFM + K-Means)

| Segment | Customers | Recency | Frequency | Avg spend | Revenue share |
|---|---|---|---|---|---|
| **Champions** | 686 (15.8%) | 12 days | 13.9 | £8,169 | 64.1% |
| **Loyal Customers** | 1,177 (27.2%) | 68 days | 4.2 | £1,798 | 24.2% |
| **New / Promising** | 835 (19.3%) | 18 days | 2.1 | £533 | 5.1% |
| **Hibernating** | 1,636 (37.7%) | 183 days | 1.3 | £350 | 6.6% |

- **Champions** — recent, frequent, high spend. *Protect:* perks, early access, named contact.
- **Loyal Customers** — solid regulars. *Grow:* volume incentives and cross-sell.
- **New / Promising** — recently acquired, low value so far. *Develop:* onboarding, 2nd-purchase nudge.
- **Hibernating** — long inactive, largest group. *Reactivate cheaply:* automated win-back.

---

## Repository structure

```
.
├── notebooks/
│   └── Online_Retail_Analysis.ipynb   # main analysis (cleaning → EDA → segmentation), executed
├── reports/
│   ├── Online_Retail_Report.pdf       # polished written report
│   └── Online_Retail_Presentation.pptx# discussion slide deck
├── figures/                           # 10 charts exported from the notebook
├── data/
│   ├── metrics.json                   # key metrics (generated)
│   └── rfm_segments.csv               # per-customer RFM values + segment labels
├── src/
│   ├── build_notebook.py              # regenerates the notebook
│   ├── build_report.py                # regenerates the PDF report
│   └── build_deck.js                  # regenerates the slide deck
├── requirements.txt
└── README.md
```

> The raw `Online_Retail.xlsx` is **not committed** (large public file). Download it from the
> UCI link above and place it at `data/Online_Retail.xlsx`, or update the path near the top of
> the notebook.

---

## How to run

```bash
# 1. Install Python dependencies
pip install -r requirements.txt

# 2. Run the analysis notebook (regenerates all figures + data/ outputs)
jupyter nbconvert --to notebook --execute --inplace notebooks/Online_Retail_Analysis.ipynb
#    ...or just open it in Jupyter and Run All.

# 3. (Optional) Regenerate the report and slide deck
python src/build_report.py            # -> reports/Online_Retail_Report.pdf
node   src/build_deck.js              # -> reports/Online_Retail_Presentation.pptx (needs pptxgenjs)
```

The notebook expects the dataset at `data/Online_Retail.xlsx` (or edit the load path in the
setup cell).

---

## Method summary

1. **Cleaning** — staged, logged removal of missing-description junk, exact duplicates,
   cancellations/adjustments, non-positive quantities and prices, and admin/service stock codes
   (96.4% of rows retained). Feature engineering adds revenue and time features.
2. **EDA** — products, revenue concentration, customers, time (month/season/weekday/hour),
   geography, and basket behaviour, with 12 documented business insights.
3. **Segmentation** — RFM features, log-transform + standardisation, K-Means with k chosen via
   elbow and silhouette, then business interpretation and naming of the four segments.

Analysis in Python (pandas, scikit-learn, matplotlib, seaborn).

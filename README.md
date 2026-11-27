# E-commerce Returns Analysis

Why do customers of a Tunisian online shop send their orders back, and what should the shop fix first?

Individual project, Python for Business course (Master's in Business Analytics, Mediterranean School of Business, Tunis, September 2026).

![Return rate by category](charts/return_rate_by_category.png)

## The data

`ecommerce_orders_2025.csv`: 4,260 orders from 2025, with order date, region (16 Tunisian regions), category, product, price in TND, delivery days and whether the order was returned.

## Data cleaning

| Problem found | Fix |
|---|---|
| 60 duplicate rows | Removed, so no order is counted twice |
| 417 prices stored as text (e.g. `"98.84 TND"`) | Converted to numbers |
| 192 missing delivery times | Filled in |
| Same region written in different ways (`TUNIS`, `Tunis`) | Standardised |

After cleaning: **4,200 orders**, no missing values.

## Findings

1. **Fashion is the problem.** Its return rate is **26.4%**, against **14.2%** for the whole shop. Hijab Sets are the worst product at **30.5%**.
2. **Slow delivery goes with more returns.** From **6 days** of delivery, the return rate goes above **20%**, against about 10–13% for 1–4 days.
3. **Expensive orders are returned less.** Orders over 200 TND have a 9.4% return rate, against about 15.8% for cheaper ones.

![Return rate by delivery time](charts/return_rate_by_delivery_days.png)

## Recommendation

Fix Fashion first, and make the **return reason mandatory** so the shop can see whether the cause is size, quality or late delivery. The full memo is in [`recommendation_memo.md`](recommendation_memo.md).

## Files

| File | Content |
|---|---|
| `returns_analysis.ipynb` | The full analysis: loading, cleaning, return rates, charts |
| `ecommerce_orders_2025.csv` | The dataset |
| `recommendation_memo.md` | One-page memo for management |
| `charts/` | The charts used in the analysis |

## How to run it

```bash
pip install pandas matplotlib seaborn
jupyter notebook returns_analysis.ipynb
```

## Tools

Python · pandas · Matplotlib · Seaborn

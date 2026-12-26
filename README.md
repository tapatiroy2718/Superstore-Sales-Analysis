# Superstore Sales Analysis: where the profit goes

A statistical look at 9,994 US order lines (2014 to 2017). Sales grew to $733k a year, but only 12.5% is kept as profit. This project finds out why.

**Tools:** Python (pandas, SciPy, statsmodels, Matplotlib)  **Data:** Tableau Sample Superstore, [Kaggle copy](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)  **Brief:** [12_Superstore_Sales](https://github.com/edusatyaki/DataAnalyticsProjrectIdeas/tree/main/12_Superstore_Sales)

## Main results

1. **Discounts above 20% lose money at every level.** They are 13.9% of order lines and lost $135,376 in total. 97% of those lines made a loss, against 6% of the rest.
2. **Three sub-categories lose money:** Tables (−$17.7k), Bookcases (−$3.5k) and Supplies (−$1.2k).
3. **Central is not a bad region, it just discounts more.** Its average line margin is 32 points below West. With discount and product mix held constant, the gap is gone (+0.8 points).
4. **81% of profit comes from the top 20% of customers.** 155 of 793 customers cost more than they earn.
5. **43% of annual sales come in September, November and December.**

![Discount and profit](charts/05_discount_vs_profit.png)

## What if discounts were capped at 20%?

| Share of the affected sales lost | 4-year profit | Change |
|---|---|---|
| Today (no cap) | $286k | |
| 0% | $506k | +$219k |
| 50% | $464k | +$177k |
| 100% | $422k | +$135k |

Even if every one of those customers walked away, profit would rise, because those sales lose money today. This is a scenario, not a forecast.

![Discount cap](charts/08_discount_cap.png)

## Statistical tests

| Question | Test | Result | Answer |
|---|---|---|---|
| Is discount related to margin? | Pearson | r = −0.86 | Yes, strongly |
| Is discount related to profit? | Spearman | ρ = −0.54 | Yes |
| Do discounted lines earn the same? | Welch t | −$6.66 vs $66.90 a line, p ≈ 4e-55 | No |
| Is margin equal across regions? | Kruskal-Wallis | p ≈ 4e-51, ε² = 0.02 | No, but the effect is small |
| Is ship mode independent of segment? | Chi-square | p ≈ 9e-5, V = 0.04 | No, but negligible |

Average order value is $458.60 (95% CI $432 to $485). The median is only $152, because a few orders are very large.

## Recommendations

1. **Cap discounts at 20%,** with manager approval above that. Start with Texas, Ohio, Pennsylvania and Illinois.
2. **Fix Tables and Bookcases:** renegotiate cost, raise prices or bundle them.
3. **Review Central's discounts, not its sales team.**
4. **Protect the top 20% of customers** and check pricing for the 155 loss-making ones.
5. **Plan stock and staff for September to December.**

The one-page version is in [EXECUTIVE_SUMMARY.md](EXECUTIVE_SUMMARY.md).

## Files

| File | What it holds |
|---|---|
| [`superstore_eda.ipynb`](superstore_eda.ipynb) | Full analysis: cleaning, 8 validation tests, charts, statistics, scenario |
| [`EXECUTIVE_SUMMARY.md`](EXECUTIVE_SUMMARY.md) | One page for managers |
| `data/` | Original data |
| `charts/` | 8 charts |
| `outputs/` | Cleaning log, test results, customer segments, scenario table |

## Run it

```bash
pip install -r requirements.txt
jupyter lab superstore_eda.ipynb
```

## Limitations

- This is a sample dataset made for teaching Tableau.
- The tests show links, not proof of cause. The regional check supports discounting as the cause but does not prove it.
- The discount scenario assumes list price = sales ÷ (1 − discount). Overheads are not in the data.

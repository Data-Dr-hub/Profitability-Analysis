<div align="center">

<img src="assets/urbancart-logo.png" alt="UrbanCart logo" width="640">

# UrbanCart Profitability Diagnostic

### Revenue was growing. Margin wasn't. Here's why - and what to do about it.

**Python · pandas · matplotlib · Business Analytics · Jupyter**

[![View Pitch Deck](https://img.shields.io/badge/View%20Pitch%20Deck-Live%20Presentation-5B9BFF?style=for-the-badge&logo=google-chrome&logoColor=white)](https://urbancartdiagnostic.netlify.app/)

</div>

---

## The Business Problem

UrbanCart is a growing online retailer with a problem hiding inside a success story.

Net revenue reached **$618k in 2025** and grew steadily across the year. December was the strongest month - $66k, 50% above January. But contribution profit barely moved. December's margin was **25.8%** - the weakest of any month in the year. A business that looked healthy on the top line was quietly losing its ability to convert sales into profit.

![Revenue vs Contribution Profit - 2025](reports/figures/04_problem_statement.png)

**This engagement was commissioned to answer four questions:**

1. Are the headline numbers reliable once data-quality issues are resolved?
2. Which products, channels, and regions genuinely generate contribution profit?
3. How much margin is lost to discounting, returns, and fulfilment cost?
4. Which interventions offer the greatest commercial benefit?

> *UrbanCart is a pseudonym. The original client's data has been replaced with a privacy-preserving representative dataset. The commercial problem, data-quality conditions, and analytical questions are preserved.*

---

## The Dataset

Five related tables, covering twelve months of trading at order-line grain:

| Table | Rows | What it contains |
|:--|:--|:--|
| `customers.csv` | 2,796 | Customer demographics and segment |
| `products.csv` | 7 | Base price, unit cost, shipping weight |
| `orders.csv` | 4,989 | Order date, channel, region, shipping cost |
| `order_items.csv` | 9,786 | Quantity, unit price, unit cost, discount rate |
| `returns.csv` | 1,044 | Returned quantity, processing cost, recovery rate |

The data contains realistic imperfections - duplicates, missing values, inconsistent labels, invalid quantities - consistent with a live transactional export before cleaning. Full field definitions are in [`data/DATA_DICTIONARY.md`](data/DATA_DICTIONARY.md).

---

## How the Analysis Was Structured

A four-stage pipeline, each stage a self-contained Jupyter notebook:

| Stage | Notebook | What it does |
|:--|:--|:--|
| 1 - Clean & Validate | [`01_cleaning.ipynb`](notebooks/01_cleaning.ipynb) | Profiles all five tables, fixes 13 data-quality issues, builds the master order-line file |
| 2 - Explore | [`02_exploratory_analysis.ipynb`](notebooks/02_exploratory_analysis.ipynb) | Understands revenue mix, discount and return behaviour, flags anomalies for Stage 3 |
| 3 - Diagnose | [`03_profitability_diagnostic.ipynb`](notebooks/03_profitability_diagnostic.ipynb) | Builds the full contribution P&L and diagnoses every margin leak |
| 4 - Recommend | [`04_findings_and_recommendations.ipynb`](notebooks/04_findings_and_recommendations.ipynb) | Executive report: four findings, four recommendations, priority matrix |

**Core design decision:** All five raw tables are joined at order-line grain into a single flat file (`data/processed/orderlines_clean.csv`) - 9,478 rows after removing 308 records (3.1%) for documented quality reasons. Every downstream stage reads from this single source of truth.

**Contribution P&L formula** - computed at order-line level and aggregated by summing. Margin percentages are always derived from summed totals, never averaged across rows (averaging row-level ratios produces distorted results when order sizes differ):

```
Gross Revenue  =  quantity × unit_price
- Discounts    =  gross_revenue × discount_rate
= Net Revenue
- COGS         =  quantity × unit_cost
= Gross Profit
- Shipping     =  weight-share of order_shipping_cost
- Return Costs =  processing_fee + (unit_cost × returned_qty × (1 - recovery_rate))
= Contribution Profit
```

---

## Stage 1 - What the Data Revealed

**13 data-quality issues were identified and fixed before any analysis began.**

Key issues resolved:

- **Duplicate order lines** - 42 exact duplicates removed after cross-table verification
- **Impossible quantities** - order lines with zero or negative quantities excluded (29 rows)
- **Invalid discount rates** - rates outside [0, 1] corrected or excluded
- **Missing region values** - 237 orders with no region flagged as "Unknown" and excluded from regional analysis only
- **Inconsistent product labels** - category name variants standardised to three canonical values

The cleaning audit trail is documented inline in [`01_cleaning.ipynb`](notebooks/01_cleaning.ipynb) with before/after row counts at every step. Nothing is silently dropped.

---

## Stage 2 - What the Business Looks Like

The exploratory analysis established the shape of the business before asking why margin was falling:

- **Revenue concentration:** Home Appliances accounts for 54.8% of net revenue - Air Fryer alone is 29% of total revenue
- **Discounting is widespread:** 63.4% of all order lines carry some discount; Marketplace channel discounts the most aggressively (8.1% average rate)
- **Returns are modest but product-specific:** Wireless Earbuds returns at 11.2%, versus 4.6% for Electric Kettle
- **Seasonal pattern:** Revenue grows steadily Jan-Oct then spikes sharply in Nov-Dec - flagging Q4 for deeper investigation

---

## Stage 3 - The Profitability Diagnostic

### The full P&L waterfall

Every dollar of gross revenue accounted for:

![Contribution P&L Waterfall](reports/figures/03_pnl_waterfall.png)

COGS ($363k) is 3.7 times larger than all other costs combined. The remaining margin leaks - discounts ($56k), shipping ($30k), return costs ($12k) - are significant but secondary to the cost base.

### Finding 1 - COGS sets the structural ceiling

At **53.8% of gross revenue**, product cost determines how much gross profit is available before any other deduction. Even eliminating all discounting would recover less than one-sixth of what a 10-point reduction in COGS as a share of revenue would achieve.

![Where every dollar goes](reports/figures/04_cost_breakdown.png)

### Finding 2 - Q4 promotions destroyed margin at peak volume

From January through October, the discount rate held flat at **5.4%**. In November and December, it tripled to **17-18%**.

![Q4 Discount Spike](reports/figures/04_q4_discount_spike.png)

**Holding Q4 to the Jan-Oct baseline would have saved approximately $18,966 in discounts - in just two months.** That is a 34% reduction in the full-year discount total, recovered without changing a single product, channel, or supplier relationship.

Whether the promotion drove incremental demand or simply discounted existing demand is the key open question - and the reason an A/B test or control-region experiment should precede any repeat.

### Finding 3 - The product mix works against the business

UrbanCart's revenue is concentrated in the category with the lowest margin:

![Category Mix Problem](reports/figures/04_mix_problem.png)

| Category | Revenue Share | Contribution Margin |
|:--|:--|:--|
| Home Appliances | 54.8% | 27.7% |
| Personal Care | 19.6% | 40.1% |
| Tech Accessories | 25.6% | **44.7%** |

The Air Fryer generates the most revenue ($180k) and the most absolute profit ($46k) - but at 25.3% margin, the lowest of any product. Wireless Earbuds generates nearly the same absolute profit ($48k) from $107k of revenue at 44.5% margin. The portfolio is working harder than it needs to.

### Finding 4 - Channel and region are not the problem

All three channels and all five regions earn contribution margins within a **0.4-percentage-point band** of each other. The Marketplace channel discounts more aggressively yet earns essentially the same margin - its product mix absorbs the difference. Neither channel restructuring nor geographic reallocation will move the margin needle.

---

## The Recommendations

Four recommendations, sequenced by expected impact relative to implementation effort:

![Priority Matrix](reports/figures/04_priority_matrix.png)

| Priority | Recommendation | Effort | Expected Impact |
|:--|:--|:--|:--|
| R1 | **Audit the Q4 promotional strategy** - set a discount ceiling (8-10%) and test incrementality before next season | Low | Recovers ~$19k annually if Q4 holds to 6% |
| R2 | **Rebalance product mix toward Tech Accessories** - prioritise Wireless Earbuds and Portable Charger in placement and marketing | Medium | +500 units each adds ~$23k contribution profit |
| R3 | **Address Home Appliances COGS** via supplier renegotiation or repricing, starting with Air Fryer and Blender | High | Largest long-term lever; a 5pp COGS reduction adds ~$17k |
| R4 | **Investigate Wireless Earbuds return rate** (11.2% vs 4.6% best-in-class) - quality or expectation-setting issue | Low | Protects the highest-margin product in the portfolio |

**Combined impact of R1-R4: estimated $40-60k improvement in annual contribution profit - a 20-30% uplift on the current $213k base.**

The full executive narrative is in [`04_findings_and_recommendations.ipynb`](notebooks/04_findings_and_recommendations.ipynb).

---

## Project Structure

```
urbancart-profitability/
|-- data/
|   |-- raw/                     # Five source CSVs (read-only)
|   |-- processed/               # orderlines_clean.csv (output of Stage 1)
|   `-- DATA_DICTIONARY.md       # Full field definitions and validation rules
|-- notebooks/
|   |-- 01_cleaning.ipynb
|   |-- 02_exploratory_analysis.ipynb
|   |-- 03_profitability_diagnostic.ipynb
|   `-- 04_findings_and_recommendations.ipynb
|-- reports/
|   `-- figures/                 # All chart exports
|-- assets/
|   `-- urbancart-logo.png
`-- README.md
```

## Running the Project

**Option A - Anaconda (recommended):** All dependencies are included in the Anaconda base environment. Open any `.ipynb` in VS Code or Jupyter Lab and select the Anaconda base kernel.

**Option B - pip:**

```bash
pip install -r requirements.txt
```

Then launch Jupyter and open the notebooks.

Either way, run cells top to bottom - each notebook is self-contained.

Notebooks must be run in order (01 → 02 → 03 → 04) as each stage reads the output of the previous one.

---

## Analytical Standards

- Raw data treated as read-only; all cleaning writes to `data/processed/`
- Every exclusion and imputation documented with row counts - nothing silently dropped
- Contribution profit computed at order-line level and aggregated by summing, never averaged
- Correlation is not presented as causation
- All recommendations are tied to a specific measured finding, not general best practice

---

<div align="center">

*Evidence-based decisions on pricing, promotion, product mix, and fulfilment.*

</div>

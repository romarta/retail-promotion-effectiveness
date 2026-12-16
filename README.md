# Retail Promotion Effectiveness & Incrementality

## Objective

Evaluate retail campaign and promotional coupon performance, product display and mailer exposure, and the feasibility of estimating incremental sales using dunnhumby's *The Complete Journey* dataset. Distinguish observed associations from causal effects.

## Data & Architecture

The dataset includes 2,500 households, 2.6 million transaction lines, and 36.8 million promotion exposure records.

- **`raw` (8 tables):** Original CSV data, retained without deduplication.
- **`analytics` (11 tables):** Sales, customer, product, campaign, and coupon model.
- **`analytics.v_promotion_exposure`:** Read-only view of `raw.causal_data` (`display` and `mailer`).
- **`analytics.mv_sales_product_store_week`:** Materialized weekly sales by product and store.

## Tools

**PostgreSQL / pgAdmin 4** — import, modeling, validation, and aggregation  
**Python** — exploratory and statistical analysis  
**Power BI** — business reporting (planned)

## Key Findings

- **Campaign performance:** Sales changes are sensitive to the reference period and comparison group.
- **Promotional coupons:** Among known TypeB/C offers with an eligible purchase, 87.8% and 92.8%, respectively, had no recorded redemption of that offer during the campaign.
- **Product adoption:** Strong coupon matches were associated with higher product trial rates than purchases without recorded redemption in TypeB/C campaigns, but not higher 90-day repeat purchase rates.
- **Purchase acceleration:** No consistent evidence of stockpiling or purchase acceleration; post-campaign sales changes depend on the baseline and follow-up window.
- **Combined promotions:** Display and mailer together were associated with higher mean weekly sales than either mechanism alone in the common product–store sample, but did not establish synergy.
- **Incrementality:** Difference-in-Differences, event study, placebo checks, overlap restrictions, and historical sales reweighting revealed unstable pre-campaign trends and sensitivity to comparison-group selection. All estimated approximate 95% confidence intervals for the full and reweighted samples included zero. Incremental sales could not be established reliably.

**Business recommendation:** Use randomized holdout groups and coordinate overlapping campaigns to measure incremental sales before scaling promotions.

## Reproducibility

1. Obtain the [dunnhumby dataset](https://www.dunnhumby.com/source-files/) and place the eight CSVs in `data/raw/` (excluded from Git).
2. Create the PostgreSQL database `retail_promotion_db`. Run SQL scripts `01`–`02`, import the CSVs following [`docs/data_import.md`](docs/data_import.md), then run scripts `03`–`10` in numeric order. The scripts are intended for an initial build.
3. Install Python dependencies: `pip install jupyter pandas sqlalchemy psycopg2-binary matplotlib seaborn`.
4. Run the notebooks in order from the `notebooks/` directory, adjusting the database connection settings if needed. The password is requested at runtime.
   - [`01_data_understanding.ipynb`](notebooks/01_data_understanding.ipynb)
   - [`02_campaign_effectiveness.ipynb`](notebooks/02_campaign_effectiveness.ipynb)

## Limitations

The data cover sampled household purchases, not total store sales. Campaign assignment, coupon redemption, and display/mailer exposure have different grains; missing promotion records do not establish non-exposure. TypeA household-level coupon allocation is unknown. Non-random assignment and overlapping campaigns limit causal identification; campaign costs and margins are unavailable for ROI estimation.

See [`docs/data_understanding.md`](docs/data_understanding.md) for data quality and coverage details.

## Status

**Completed:** Data understanding, PostgreSQL model, SQL validation, and Python analysis (including incrementality assessment).  
**Next:** Power BI dashboard and final business recommendations.

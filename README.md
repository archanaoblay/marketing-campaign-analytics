# Marketing Campaign Analytics

An exploratory analytics project using an included 1,000-record campaign dataset across Google Ads, Meta Ads, LinkedIn, Email and Organic. The aim is to compare spend, revenue, conversion efficiency and campaign performance through SQL, Python and a reporting dashboard.

[View the published Looker Studio report link](https://datastudio.google.com/s/lRWjAqSBVVY) · [Open the notebook in Colab](https://colab.research.google.com/github/archanaoblay/marketing-campaign-analytics/blob/main/notebooks/campaign_analysis.ipynb)

## Sample findings

The following ratios were recalculated from the repository CSV. They are illustrative results and should not be interpreted as industry benchmarks or actual client results. The dataset's attribution model and source are not independently documented.

| Channel | ROAS | CTR | CPA |
| --- | ---: | ---: | ---: |
| Email | 516.02× | 5.53% | 6.10 |
| Organic | 480.97× | 3.54% | 5.53 |
| Google Ads | 10.95× | 2.39% | 266.69 |
| Meta Ads | 7.99× | 2.00% | 320.16 |
| LinkedIn | 7.47× | 1.36% | 643.89 |

Email has the highest reported ROAS, while Organic has the lowest reported CPA. The exceptionally large ratios for Email and Organic reflect low recorded spend, not necessarily full acquisition cost. Before shifting budgets, validate cost coverage, attribution, conversion quality and incremental returns.

## Reproduce the analysis

1. Clone or download this repository.
2. For the Python notebook, install `pandas`, `matplotlib`, `seaborn>=0.13` and Jupyter, then open [`notebooks/campaign_analysis.ipynb`](notebooks/campaign_analysis.ipynb).
3. In Colab, upload the included `marketing_campaign_data.csv` into the session files before running the code. For a local run, use the repository root or copy the CSV alongside the notebook.
4. To reproduce the SQL aggregates, import the CSV into your own BigQuery dataset and replace the table placeholder in [`sql/marketing_metrics.sql`](sql/marketing_metrics.sql). A Google Cloud project is not required for the Python analysis; review BigQuery usage and quotas before querying.

## Metric definitions

- CTR = total clicks / total impressions × 100
- CPC = total recorded spend / total clicks
- CPA = total recorded spend / total conversions
- ROAS = total recorded revenue / total recorded spend

Ratios are computed from aggregated numerators and denominators, not averages of row-level ratios.

## Files

```text
marketing_campaign_data.csv        Included campaign sample
notebooks/campaign_analysis.ipynb  Pandas analysis and charts
sql/marketing_metrics.sql          BigQuery aggregation query
```

Tools: SQL (BigQuery dialect), Python, Pandas, Matplotlib, Seaborn and Looker Studio.

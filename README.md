# Olist E-Commerce Sales Dashboard

End-to-end analysis of 99,441 orders from Olist, a Brazilian e-commerce marketplace. SQL for the analysis, Power BI for the dashboard.

![Olist sales dashboard](Dashboard.png)

## Key Findings

- Revenue grew from roughly 120K/month in January 2017 to about 850K by mid-2018, peaking at 1.01M in November 2017 (Black Friday).
- The top 5 of 70+ product categories generate about 40% of revenue; the rest is a long tail.
- Deliveries take 12.6 days on average, and 8.1% of delivered orders arrive after the promised date.
- Reviewed late orders average 2.57 stars against 4.22 for on-time orders, a 1.7-star gap.
- Only 3.1% of customers ever place a second order (2,997 of 96,096).
- São Paulo accounts for 42% of all orders, and SP, RJ and MG together make up about two thirds.

## Recommendations

1. Make delivery estimates honest rather than optimistic. One order in twelve arrives late, and late orders carry a 1.7-star review penalty, so a realistic promised date protects the rating more cheaply than speeding up every route.
2. Give the 97% of one-time buyers a reason to return: a post-purchase email sequence or a simple second-order incentive, aimed at the southeast where the customer base already is.

## Method

- **Analysis:** SQLite (DB Browser for SQLite), eight queries, saved in `analysis_queries.sql`
- **Dashboard:** Power BI Desktop, measures written in DAX
- **Data:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/) on Kaggle
- **Date window:** the dashboard is filtered to 2017-01-01 through 2018-08-31. September to December 2016 and September to October 2018 are excluded because those months hold only a handful of orders and would show a false collapse in the trend.

### Definitions

Several numbers describe the same business from different angles, so each one is defined here.

| Metric | Definition |
| --- | --- |
| Revenue | `SUM(price)` from order items, freight excluded |
| Dashboard revenue card (13.54M) | Item sales inside the date window, across **all** order statuses |
| Total revenue in SQL (13.59M) | The same measure with no date filter |
| Average delivery time | Delivered orders only, delivered date minus purchase date, over the full dataset |
| Late rate | Delivered orders whose delivered date is later than the estimated date, over the full dataset |
| Review comparison | Delivered orders that also have a review, inside the dashboard window; orders with no delivery date are excluded |
| Repeat rate | Distinct `customer_unique_id` with more than one order, over all distinct customers |
| Payment mix | Credit cards are about 74% of payments by count and about 78% by value; payment value includes freight |

## Skills demonstrated

- SQL: aggregation, `CASE`, `HAVING`, `COUNT DISTINCT`, joins, subqueries, CTEs, window functions (`LAG`)
- Power BI: table relationships, DAX measures vs calculated columns, Top N filtering, slicers, visual design
- Analysis: defining KPIs consistently, checking edge months before reporting a trend, keeping association separate from causation

## Repository contents

- `Dashboard.png` - the dashboard
- `Dashboard.pdf` - printable export
- `analysis_queries.sql` - the eight analysis queries, commented

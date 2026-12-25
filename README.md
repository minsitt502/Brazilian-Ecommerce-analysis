# Brazilian E-Commerce Data Analysis: Late Deliveries and Reviews

![Dashboard](dashboard.png)

## Business question
How are late deliveries linked to customer reviews, and where should the company act first?

## Key findings
- **Reviews:** 62.4% of late orders got 1-2 stars, compared with 9.2% of on-time orders. The average score was 2.27 vs 4.29.
- **Impact:** late orders were 6.7% of reviewed orders but about a third of bad reviews.
- **Timing:** the late rate peaked at 19.0% for orders placed in March 2018.
- **Location:** Rio de Janeiro (RJ) had 1,495 late orders and a 12.1% late rate, compared with 4.5% in São Paulo (SP).
- **Shipping:** carrier-to-customer time averaged 12.0 days in RJ and 5.6 days in SP.

## Recommendation
Review carriers and routes to Rio de Janeiro first. Until delivery improves, test a longer delivery estimate there.

## Tools
SQL (SQLite), Python (pandas, Google Colab), Tableau

## Data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), from Kaggle.

## Method
Delivered orders placed from January 2017 to August 2018. An order is late if it arrived after the estimated delivery date. Orders with several reviews use their average score.

## Limitations
- Late delivery is strongly linked to bad reviews, but this analysis does not prove it causes them.
- The analysis does not show why shipping to RJ is slow.
- The data is historical and may not reflect current performance.

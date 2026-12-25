# Brazilian E-Commerce Data Analysis: Late Deliveries and Reviews

![Dashboard](dashboard.png)
## Why I chose this question
I wanted to go beyond a sales chart and look at what happens to customers when an order arrives late, and what a business could do about it.
## Overview
A late delivery can cost an online business more than time: it can affect how customers rate their purchase. This project uses Olist's public e-commerce data to examine how late deliveries relate to review scores, when delays were worst, and where the business should act first.

## Business questions
1. How do reviews differ between late and on-time orders?
2. When were late deliveries most common?
3. Which part of the delivery process slowed down?
4. Which location should be prioritized?

## Key findings

### 1. Late orders received far worse reviews

| Delivery | Reviewed orders | Average score | 1-2 star reviews |
|---|---|---|---|
| On time | 89,182 | 4.29 | 9.2% |
| Late | 6,378 | 2.27 | 62.4% |

Late orders were 6.7% of reviewed orders but about a third of all 1-2 star reviews.

### 2. Order volume alone did not explain delays

| Month of purchase | Orders | Late rate | Seller days | Shipping days |
|---|---|---|---|---|
| October 2017 | 4,478 | 4.2% | 3.4 | 8.4 |
| November 2017 | 7,288 | 12.4% | 4.1 | 11.1 |
| March 2018 | 7,003 | 19.0% | 3.3 | 13.0 |
| April 2018 | 6,798 | 4.5% | 2.8 | 8.7 |

November, which included Black Friday, saw a jump in late deliveries. However, March 2018 was worse with slightly fewer orders, and April had a similar volume with far fewer delays. Longer shipping time was the biggest change in the two high-delay months.

### 3. Rio de Janeiro stands out

| State | Delivered orders | Late orders | Late rate |
|---|---|---|---|
| São Paulo (SP) | 40,399 | 1,817 | 4.5% |
| Rio de Janeiro (RJ) | 12,310 | 1,495 | 12.1% |
| Maranhão (MA) | 713 | 125 | 17.5% |

MA had the highest late rate among states with at least 500 orders, but RJ combined a high rate with a large number of affected customers.

### 4. The gap between RJ and SP is mainly shipping

| State | Seller days | Shipping days | Promised days |
|---|---|---|---|
| São Paulo | 3.1 | 5.6 | 19.1 |
| Rio de Janeiro | 3.3 | 12.0 | 26.3 |

## Recommendations
1. **Review carriers and routes to Rio de Janeiro.** At São Paulo's late rate, RJ would have had about 940 fewer late orders. This is a benchmark, not a forecast.
2. **Test a longer delivery estimate for RJ** while delivery is being improved, and monitor whether it affects sales.
3. **Track the late rate and shipping time monthly** to catch spikes early.

## Approach
1. Loaded the CSV files into SQLite using Python in Google Colab.
2. Used SQL joins, aggregations and a CTE to analyze orders, deliveries, customers and reviews.
3. Exported an order-level dataset.
4. Built the dashboard in Tableau.

**Definitions**
- **Late:** delivered after the estimated delivery date.
- **Seller days:** purchase to carrier handover, including payment approval.
- **Shipping days:** carrier handover to customer.
- **Scope:** delivered orders placed from January 2017 to August 2018.
- **Multiple reviews:** averaged for each order.

## Limitations
- Late delivery is strongly linked to bad reviews, but this analysis does not prove it causes them.
- The data does not show why shipping to RJ is slow.
- State averages can hide differences between cities.
- The data is historical and may not reflect current performance.

## Next steps
- Compare delays by city, seller and product category.
- Examine how distance between seller and customer affects shipping time.

## Tools
SQL (SQLite), Python (pandas), Google Colab, Tableau

## Repository files
| File | Description |
|---|---|
| `Brazilian_E_Commerce_Data_Analysis.ipynb` | Python and SQL analysis |
| `Brazilian E-Commerce Data Analysis.twbx` | Tableau workbook with data |
| `dashboard.png` | Dashboard preview |

## Data source
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), available on Kaggle.

# Superstore Sales Dashboard (Excel)

An interactive Excel dashboard built with pivot tables, pivot charts and slicers on the public **Sample Superstore** retail dataset (9,994 order lines). Early practice project on public data, not client work.

![Superstore sales dashboard](dashboard.png)

*The view above is filtered by the slicers to Region = East and Year = 2017.*

## Business requirement

Give a sales manager one page that answers:

1. Total sales, average sale and number of transactions
2. Total quantity sold
3. Sales share by ship mode
4. Transactions by region
5. Quantity sold by month
6. Top 5 cities by sales
7. Transactions by product category
8. Quantity ordered by customer segment

## What the dashboard shows (East, 2017)

| KPI | Value |
|---|---|
| Total sales | 550,031 (currency not stated in the dataset) |
| Average sale per transaction | 597.21 |
| Transactions | 921 |
| Quantity sold | 2,338 |

- **Standard Class** carries 55% of sales. Same Day is only 5%.
- **September** is the busiest month (296 units), followed by November (275) and December (237).
- **New York City** alone is 222,549 in sales, more than the next four cities combined (176,416).
- **Office Supplies** has the most transactions (538), 2.7x Furniture (197) and 2.9x Technology (186).
- **Consumer** customers order 51% of all units (1,194 of 2,338).

## How it was built

- **Pivot tables** (sheet `Pivot Report`): one per question, all from the same data model.
- **Pivot charts:** pie (ship mode), donut (region), line (month), column (top 5 cities), bar (category, segment).
- **Slicers** for Region and Year are linked to every pivot, so the whole page filters together.
- **KPI cards** at the top with icons, and a consistent colour and layout across the page.

## Files

- `Dashboard.xlsx`: the dashboard and the pivot report (open in Excel and use the slicers)
- `dashboard.png`: a screenshot of the dashboard page

## Tools

Microsoft Excel: pivot tables, pivot charts, slicers and dashboard design.

More complete case studies (cleaning log, PDF report, verified numbers): [data-analyst-portfolio](https://github.com/nandanchaurashiya/data-analyst-portfolio).

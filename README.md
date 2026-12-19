# Marketing Data Analysis - Power BI

A multi-page Power BI report on three years of marketing and sales data (2011-2013): financial performance, sales channels, regional growth and marketing efficiency, built for someone who has two minutes and needs the numbers that matter.

![Report preview](preview.png)

## The numbers in the report

| Metric | Value |
| --- | --- |
| Total sales (2013) | $2.55B |
| Profit margin | 56.93% |
| Profit against target | 227.7% |
| Total global sales, 3 years | $8.34B |
| Units sold | 14M |
| Return rate | 1.13% |

## The pages

1. Cover: the strategic view, 2011-2013
2. Profitability overview: profit against target, and which channel leads
3. Sales by channel: store against online and reseller
4. Monthly sales trend: the peak month and the Q4 decline
5. Target achievement: profit, units and cost against their targets
6. Global sales map: which countries carry the revenue
7. Historical revenue: the three-year growth
8. Sub-category sales: which product lines drive the revenue
9. Promotion tracking: which promotions hit their target and which did not
10. Marketing clicks: click volume and the change between periods
11. Strategic recommendations: the action plan for the following year

## Files

- `Business_Performance_Analysis_Presentation.pdf`: a presentation of the report, the easiest way to read it without Power BI.
- `preview.png`: the report as it looks in Power BI.

## How it was built

1. The data was cleaned in SQL before it went near Power BI: duplicates removed, missing values handled, formats standardised, and the tables prepared for analysis.
2. The measures were written in DAX: the profit and margin figures, the target comparisons and the period-to-period changes.
3. The report layout was designed in Figma first, so the pages had a fixed structure instead of growing chart by chart.

## Tools

Power BI, DAX, SQL, Figma.

## What I did

The cleaning in SQL, the model and the measures, the Figma layout, and the eleven pages: the KPI cards, the trend lines, the channel and category breakdowns, the map, the target comparisons and the recommendations page.

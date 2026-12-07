---
title: "ABC Analysis in a Spreadsheet: Which Products Deserve Your Cash and Attention"
description: "Rank your products by revenue, sort them into A, B and C groups with simple formulas, and spot slow stock tying up cash. Worked example included."
template:
  name: Inventory & Reorder Tracker
  url: https://dpcompany.gumroad.com/l/jxshs
  note: a ready-made inventory sheet.
---
Many small shops sell a handful of products that carry the business and a long tail that barely moves. Treating all of them the same way means you count, reorder and worry about everything equally. **ABC analysis** is a common inventory technique that helps with this: rank products by how much revenue they bring in, then split them into three groups so you know where to look first.

This guide builds it in any spreadsheet (Google Sheets or Excel) with two formulas and a sorted list. It does not need special software.

## The idea in one paragraph

Sort products from highest to lowest annual revenue. Add up revenue from the top down. The products that make up the first ~80% of revenue are **A**, the next ~15% are **B**, and the remaining ~5% are **C**. The 80/95 cut-offs are a common rule of thumb, not a law. Adjust them to suit your catalogue.

## Step 1: List revenue per product

You need one number per product: revenue over the last 12 months (units sold x selling price). If you have under a year of data, use what you have and say so in the sheet title.

Here is a made-up shop with 10 products:

| SKU | Revenue (12 mo) |
|---|---|
| P1 | 18,000 |
| P2 | 12,000 |
| P3 | 9,000 |
| P4 | 6,000 |
| P5 | 4,000 |
| P6 | 2,500 |
| P7 | 1,500 |
| P8 | 1,000 |
| P9 | 600 |
| P10 | 400 |

Total revenue: 18,000 + 12,000 + 9,000 + 6,000 + 4,000 + 2,500 + 1,500 + 1,000 + 600 + 400 = **55,000**.

Sort the table from largest to smallest. (In Google Sheets: Data > Sort range. Sort before you add the formulas below, because the cumulative column depends on the order.)

## Step 2: Cumulative share of revenue

Put SKUs in column A, revenue in B (rows 2 to 11). In C2 enter:

```
=SUM($B$2:B2)/SUM($B$2:$B$11)
```

and fill down. The first part of the range is locked at the top, so each row adds one more product to the running total.

| SKU | Revenue | Cumulative share |
|---|---|---|
| P1 | 18,000 | 32.7% |
| P2 | 12,000 | 54.5% |
| P3 | 9,000 | 70.9% |
| P4 | 6,000 | 81.8% |
| P5 | 4,000 | 89.1% |
| P6 | 2,500 | 93.6% |
| P7 | 1,500 | 96.4% |
| P8 | 1,000 | 98.2% |
| P9 | 600 | 99.3% |
| P10 | 400 | 100.0% |

## Step 3: Assign the class

A product belongs to class A if the cumulative share **before** it was still under 80%. That way the product that crosses the line is included in A, rather than being left out. In D2:

```
=IF(C2-B2/SUM($B$2:$B$11)<0.8,"A",IF(C2-B2/SUM($B$2:$B$11)<0.95,"B","C"))
```

`C2-B2/SUM(...)` is the cumulative share minus this product's own share, i.e. the share before it. Result for the example:

| Class | Products | Revenue | Share of revenue | Share of products |
|---|---|---|---|---|
| A | P1-P4 | 45,000 | 81.8% | 40% |
| B | P5-P7 | 8,000 | 14.5% | 30% |
| C | P8-P10 | 2,000 | 3.6% | 30% |

Check: 45,000 + 8,000 + 2,000 = 55,000. With only 10 products the split is rough (4 products make up A, not a neat 20%). The pattern becomes clearer with 50 or more products, but even a small catalogue usually shows a few clear leaders.

## Step 4: Decide what each class means for you

- **A products:** never run out. Check stock weekly, keep a safety buffer, and make sure you have a backup supplier if possible. A stock-out here costs the most.
- **B products:** check monthly with a standard reorder rule.
- **C products:** keep stock low, reorder in small batches or only on demand, and review whether each one still earns its shelf space. Some C products are still worth keeping (a cheap add-on that helps sell an A item, for example), so treat the class as a prompt to look, not an order to delete.

If you want the reorder side of this, our earlier guide on [calculating a reorder point](/dpc-blog/reorder-point-inventory-sheet/) shows how to set the trigger level for A and B products.

## Step 5: Check slow stock and turnover

Revenue ranking does not show how much cash sits on the shelf. Add two columns per product:

- **Days of cover** = units in stock / (units sold in the period / days in the period)
- **Cash tied up** = units in stock x unit cost

Example: you hold 14 units of P9, which cost 8 each. You sold 2 units in the last 180 days.

- Daily sales: 2 / 180 = 0.0111 units per day
- Days of cover: 14 / 0.0111 = **1,260 days** (about 3.5 years)
- Cash tied up: 14 x 8 = **112**

That is a clear sign to stop reordering and consider a discount, bundle or clearance. Do the same check for a fast mover, say 120 units in stock, 300 sold in 180 days: daily sales 1.67, cover 72 days. That is a healthy number if your supplier lead time is a few weeks.

For the whole shop, **inventory turnover** = cost of goods sold / average inventory value. If annual COGS is 33,000 and average inventory at cost is 11,000, turnover is 33,000 / 11,000 = **3.0 times per year**, which equals 365 / 3.0 = about **122 days** of stock on average. There is no universal "good" figure. It depends heavily on the product type, so compare against your own past months rather than other businesses.

## Common mistakes

1. **Ranking by units instead of revenue.** A cheap item that sells many units can look important while earning little. If margins differ a lot between products, repeat the analysis using gross profit instead of revenue.
2. **Forgetting to re-sort.** The cumulative formula assumes a descending list. Re-sort whenever you update the revenue numbers.
3. **Using too short a window.** Seasonal products can look like C items in the off-season. Use 12 months where possible.
4. **Treating new products as C.** A product launched last month has little history. Mark it "new" and review it after a few months.

## A quick routine

Once a quarter: update the revenue column, re-sort, check the classes, and scan the days-of-cover column for anything over a limit you set yourself (for example 180 days). It takes a short session and gives you a plain list of what to protect and what to stop buying.

*The numbers in this guide are invented for illustration. Your own results will differ.*

---
title: "Average Cost vs FIFO: How to Value Stock When You Buy at Different Prices"
description: "When the same item costs more or less each time you restock, which cost do you use? Learn average cost and FIFO with one worked example you can copy."
template:
  name: Inventory & Reorder Tracker
  url: https://dpcompany.gumroad.com/l/jxshs
  note: a ready-made inventory sheet.
---
All amounts in this guide are in USD. Suppose you bought a product for 4.00 per unit in January and the same product for 5.00 in February. In March you sell some units. What did those units cost you? The answer changes your profit figure and the value of the stock still on your shelf. This guide explains two common ways to answer it, average cost and FIFO, with one example you can check by hand.

## Why it matters

Cost of goods sold (COGS) is the cost of the units you sold. Whatever you do not sell stays on the shelf as inventory value. The two always add up to the total you paid:

`Cost of goods available = Starting stock value + Purchases = COGS + Ending stock value`

The only question is how to split that total between "sold" and "still on hand". Different methods split it differently, which changes your profit for the period but not your total spending.

## Step 1: Start with the real unit cost

Before choosing a method, make sure each purchase has a complete unit cost, not just the supplier's price.

`Unit cost = (Purchase price + Shipping to you + Import or handling charges) / Units received`

For example, 100 units bought for 400, plus 50 shipping, gives (400 + 50) / 100 = 4.50 per unit. If you leave out shipping, you will think you earn more than you do. Costs you can get back, such as some sales taxes, may be treated differently depending on where you operate, so check your local rules.

## Step 2: The example

Use these purchases (shipping already included in the unit cost):

| Date | Purchase | Units | Cost per unit | Total |
|---|---|---|---|---|
| Jan | Batch 1 | 100 | 4.00 | 400 |
| Feb | Batch 2 | 50 | 5.00 | 250 |

You now have 150 units that cost 650 in total. In March you sell 90 units at a price of 8.00 each, so revenue is 90 x 8.00 = 720.

## Method A: Average cost

Average cost spreads the total cost evenly over all the units you have.

`Average cost per unit = Total cost of units on hand / Units on hand`

- Average cost = 650 / 150 = 4.3333 (keep the extra decimals in your sheet, round only for display)
- COGS = 90 x 4.3333 = **390**
- Ending stock = 60 x 4.3333 = **260**
- Gross profit = 720 - 390 = **330**

When you buy again, recalculate:

`New average cost = (Units on hand x Current average cost + New units x New unit cost) / (Units on hand + New units)`

It is simple to keep in a spreadsheet, and it smooths out price swings.

## Method B: FIFO (first in, first out)

FIFO assumes the oldest units are sold first, which matches the physical flow of goods when older units really do leave first.

- The 90 units sold all come from Batch 1: COGS = 90 x 4.00 = **360**
- Ending stock = 10 units of Batch 1 + 50 units of Batch 2 = (10 x 4.00) + (50 x 5.00) = 40 + 250 = **290**
- Gross profit = 720 - 360 = **360**

## Compare the results

| | Average cost | FIFO |
|---|---|---|
| COGS | 390 | 360 |
| Ending stock value | 260 | 290 |
| Gross profit | 330 | 360 |
| COGS + Ending stock | 650 | 650 |

Both methods account for the same 650. FIFO moves 30 of cost out of COGS and into stock, because the later purchase was more expensive and it is still on the shelf. When prices rise, FIFO shows a higher profit than average cost; when prices fall, the reverse is true.

## Which one should you use?

- **Rules first.** Accounting and tax rules on inventory methods differ by country, and we have not checked any of them for this guide. Check with a local accountant or your tax authority before you choose, and keep the same method from period to period.
- **Fewer batches, similar prices:** either method gives nearly the same answer. Average cost is easier.
- **Items with expiry dates or clear batches:** FIFO matches reality better and helps you spot old stock.
- **Whichever you choose, be consistent.** Switching methods in the middle of the year makes comparisons meaningless.

## Setting it up in a spreadsheet

For average cost, give each product one row with these columns:

- Units on hand
- Average cost per unit
- Stock value = Units on hand x Average cost per unit

Add a purchase log with date, product, units, and full unit cost. When a purchase is recorded, update the row with the new average cost formula above. When you sell, reduce units on hand and keep the average cost unchanged until the next purchase. COGS for a period is the units sold times the average cost at the time of each sale.

For FIFO, keep one row per batch with units remaining, and reduce the oldest batch first.

## Quick checklist

1. Calculate a full unit cost for every purchase, including shipping.
2. Choose average cost or FIFO (check local rules first).
3. Calculate COGS and ending stock value, and confirm they add up to the total paid.
4. Use the same method every period.

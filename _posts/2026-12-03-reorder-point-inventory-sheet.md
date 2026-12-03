---
title: "How to Calculate a Reorder Point and Build an Inventory Sheet"
description: "Learn the reorder point formula for small sellers, with safety stock, lead time and spreadsheet formulas you can paste into Google Sheets or Excel."
template:
  name: Inventory & Reorder Tracker
  url: https://dpcompany.gumroad.com/l/jxshs
  note: a ready-made inventory tracker that flags items at or below their safety stock.
---
If you sell physical products on your own, you probably know both of these feelings: the dread of an item selling out while your supplier is still weeks away, and the quiet annoyance of cash tied up in boxes that barely move. A reorder point is a simple number that helps you avoid both. It tells you, for each product, "when stock falls to this level, order more."

This guide explains the idea, shows the formulas, and lays out a spreadsheet you can build in Google Sheets or Excel.

## What a reorder point is

The reorder point (ROP) is the stock level that triggers a new order. The basic formula is:

```
Reorder point = (average daily sales × lead time in days) + safety stock
```

- **Average daily sales**: how many units you sell per day, on average.
- **Lead time**: days between placing an order and having the stock ready to sell. Include production, shipping and the time it takes you to receive and list the goods.
- **Safety stock**: a buffer for surprises, such as a sales spike or a late shipment.

The first part, daily sales × lead time, is the demand you expect to see while you wait for the new order. The safety stock covers the unexpected.

## A worked example

*All numbers in this example are made up for illustration.*

Say you sell a ceramic mug.

- You sold 120 mugs in the last 60 days, so average daily sales = 120 / 60 = 2 per day.
- Your supplier takes 14 days to deliver, and you need 2 more days to receive and list the goods. Lead time = 16 days.
- Demand during lead time = 2 × 16 = 32 units.
- You decide to hold a buffer of 10 units.

Reorder point = 32 + 10 = **42 units**. When stock of mugs reaches 42, you place an order.

## How to choose safety stock

Safety stock is a judgment call. Three simple approaches, from easiest to more careful:

1. **Days of cover.** Decide you want, say, 5 extra days of sales: safety stock = daily sales × 5. For the mugs, 2 × 5 = 10.
2. **Worst case minus average.** Look at your highest daily sales and longest past lead time:
   `(max daily sales × max lead time) − (average daily sales × average lead time)`.
   This is generous, so it suits products where a stockout is costly.
3. **Statistical.** If you have enough history, safety stock = z × standard deviation of daily sales × √lead time, where z is a service-level factor (for example, about 1.65 for a 95% target). This needs a few months of steady data; for new products, use method 1 and adjust.

Do not treat any of these as magic. They are starting points. Review them when you see a stockout or a surplus.

## How much to order

The reorder point says when. How many is a separate question. A simple rule: order enough to cover a target number of days of sales, plus what you need to refill up to that level.

```
Order quantity = (average daily sales × target days of cover) − (current stock + units on order)
```

Then round up to your supplier's minimum order or case size. If you want 45 days of cover and you sell 2 per day, the target is 90 units. With 42 on hand and nothing on order, you would order 48.

Cash matters here too. A larger order may lower the unit price but ties up money. Check the total cost before you commit.

## Spreadsheet layout

Create one sheet called `Products`, with one row per product (SKU).

| SKU | Product | Units sold (last 60 days) | Days in period | Lead time (days) | Safety days | Stock on hand | On order |
|---|---|---|---|---|---|---|---|
| MUG-01 | Ceramic mug | 120 | 60 | 16 | 5 | 55 | 0 |

Add calculated columns:

**Average daily sales** (column I):

```
=C2/D2
```

**Safety stock** (column J):

```
=ROUNDUP(I2*F2, 0)
```

**Reorder point** (column K):

```
=ROUNDUP(I2*E2, 0) + J2
```

**Available position** (column L), counting stock already ordered:

```
=G2+H2
```

**Status** (column M):

```
=IF(L2<=K2, "ORDER NOW", IF(G2<=K2*1.25, "Watch", "OK"))
```

The "Watch" state gives you a heads-up before an item hits its trigger. The 1.25 is a choice; change it to what suits you.

**Days of stock left** (column N):

```
=IF(I2=0, "n/a", G2/I2)
```

For the mug example: 55 / 2 = 27.5 days left. The reorder point is 42 and 42 × 1.25 = 52.5, so with 55 in stock the status shows "OK". It becomes "Watch" at 52 or below and "ORDER NOW" at 42 or below.

## Add conditional formatting

Select the Status column and add rules: red fill when the cell equals "ORDER NOW", yellow for "Watch". Now one glance shows what needs attention. In Google Sheets this is Format > Conditional formatting; in Excel, Home > Conditional Formatting.

## A Sales Log sheet keeps the numbers honest

Typing "units sold" by hand each time is error-prone. Instead, make a `Sales` sheet with columns Date, SKU, Quantity. Then pull the last 60 days into the Products sheet:

```
=SUMIFS(Sales!C:C, Sales!B:B, A2, Sales!A:A, ">="&TODAY()-60)
```

Use this formula in the "Units sold" column, and set Days in period to 60. If you copy sales from a marketplace export, paste them into the Sales sheet and everything else updates.

Similarly, a `Purchases` sheet (Date ordered, SKU, Quantity, Expected arrival, Received date) lets you compute "On order":

```
=SUMIFS(Purchases!C:C, Purchases!B:B, A2, Purchases!E:E, "")
```

(here column E is the Received date, left empty until the goods arrive). Stock on hand is then total received minus total sold, which you can calculate the same way.

## Things that distort the numbers

- **Seasonality.** If you sell more in November than in March, a 60-day average from a quiet period will understate need. Use the same period from last year, or a shorter window during busy seasons.
- **Stockouts.** Days when you had zero stock lower your sales average artificially. Exclude those days if you can.
- **One-time spikes.** A single bulk order from one customer can inflate the average. Treat it as an exception.
- **Changing lead times.** Update lead time each time you receive an order and see how long it really took.
- **New products.** With no history, use a rough estimate and review weekly.

## A routine to keep it working

1. Update the Sales and Purchases sheets once a week.
2. Filter the Status column for "ORDER NOW" and "Watch".
3. Place orders, and record them in Purchases so they count as "On order".
4. Once a month, compare actual lead times with your assumptions and adjust.
5. Once a quarter, look for items with more than, say, 90 days of stock left. Consider pausing reorders or running a sale so the cash comes back.

The more consistent the data entry, the more useful the sheet becomes. Even approximate sales numbers beat guessing.

## Skip the setup if you like

If you would rather start from a finished file, we made a simple inventory tracker that flags any item whose stock is at or below its safety stock. It does not include the full reorder-point formula above, so treat it as a starting point. It is a spreadsheet, not inventory software, so it works best for small catalogs. It is listed at [the Inventory & Reorder Tracker page](https://dpcompany.gumroad.com/l/jxshs). If you prefer to build your own, the formulas above are all you need.

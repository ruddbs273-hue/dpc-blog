---
title: "How to Do a Stock Count and Find Out Why Your Inventory Doesn't Match"
description: "A simple stock count routine for small sellers: count, compare to your sheet, calculate the variance, and trace common causes. Worked example included."
template:
  name: Inventory & Reorder Tracker
  url: https://dpcompany.gumroad.com/l/jxshs
  note: a ready-made inventory sheet.
---
Sooner or later, the number in your spreadsheet says you have 40 units and the shelf says 37. Small differences like this are normal. What matters is that you notice them, measure them, and find the cause before they grow. A **stock count** (also called a physical inventory count) is how you do that.

This guide shows a simple routine you can run in Google Sheets or Excel. It needs no special software.

## Why the sheet and the shelf drift apart

Your sheet only knows what you typed into it. The shelf shows what is really there. Typical reasons for a gap:

- A sale or order was never entered, or was entered twice.
- A delivery arrived but was not added (or was added with the wrong quantity).
- Items were damaged, lost, given away as samples, or used for personal needs.
- A return came back but was not put back in stock.
- Two similar products were mixed up (different sizes, colors, or versions).
- Someone miscounted, including you.

Many of these are process gaps, not mysteries. A count helps you see which one is hitting you.

## Step 1: Prepare a count sheet

Add a new tab named `Count` with these columns:

| Column | What it holds |
|---|---|
| A: SKU or product name | One row per product |
| B: System qty | What your inventory sheet says |
| C: Counted qty | What you physically counted |
| D: Variance | `=C2-B2` |
| E: Variance % | `=IF(B2=0,"",D2/B2)` |
| F: Notes | Your explanation once you find it |
| G: Unit cost | What you paid (or spent to make) per unit |
| H: Variance value | `=D2*G2` |

Pull System qty from your main sheet with a lookup, for example `=XLOOKUP(A2,Inventory!A:A,Inventory!D:D)` in Excel or Google Sheets, or `=VLOOKUP(A2,Inventory!A:D,4,FALSE)` in any version. Adjust the columns to match your own layout.

**Tip:** Freeze the system quantity before you count, or hide column B while counting (formulas in the other columns still work when a column is hidden), so you are not tempted to "make it match" as you go.

## Step 2: Stop movement, then count

For an accurate count, nothing should move while you count. Pause packing and receiving for the duration, or note every movement during the count on a scrap of paper and enter it afterward.

- Count one location at a time (a shelf, a box, a room) and finish it before moving on.
- Count sealed boxes by their labeled quantity only if you have opened one recently and trust the label. Otherwise open and count.
- If you can, have a second person recount any item with a variance. If you work alone, recount the item yourself on a different day or at a different time.

## Step 3: Calculate the variance

A worked example with made-up numbers:

| Product | System qty | Counted qty | Variance | Variance % |
|---|---|---|---|---|
| Canvas tote, black | 40 | 37 | -3 | -7.5% |
| Canvas tote, natural | 25 | 25 | 0 | 0% |
| Enamel mug | 60 | 63 | +3 | +5.0% |
| Sticker pack | 120 | 118 | -2 | -1.7% |

A negative variance means the shelf has less than the sheet says. A positive one means more. Both matter: a surplus usually means a sale or return was entered wrongly, or a shipment was recorded short.

To see the money impact, fill in column G (Unit cost) with what you paid per unit, not your selling price, and column H calculates the money impact: `=D2*G2`. In the example, if the black tote costs 6.00 to buy or make, G2 is 6.00 and H2 is -18.00: the 3 missing units represent 18.00 of stock you can no longer sell.

## Step 4: Investigate before you adjust

Do not just overwrite the system number. First look for the cause, starting with the largest variances in units or in money:

1. Check the last few days of sales and shipments for that product. Is any order missing or duplicated?
2. Check recent deliveries against the supplier's packing slip.
3. Check returns, damaged goods, and samples.
4. Look for mix-ups with similar products. A +3 on one variant and a -3 on another can be just mislabeled stock.
5. Recount the item.

Write what you found in the Notes column. Over a few counts, patterns appear: perhaps the same product always runs short after a certain sales channel, or deliveries are never fully entered.

## Step 5: Adjust and record

Once you have investigated, correct the system quantity. Keep the adjustment visible rather than silently editing the old number. Add a row to an `Adjustments` log with the date, product, old quantity, new quantity, and reason. This keeps a trail you can look back on and keeps the correction from being confused with a real sale.

## How often should you count?

There is no single right answer; it depends on your volume and how costly mistakes are. Two common approaches:

- **Full count:** count everything at once, for example once or twice a year or at month end for a small stock room. Simple, but it interrupts work.
- **Cycle counting:** count a small part of your stock each week so that everything is covered over a period. Many sellers count their best-selling or highest-value items more often. If you have ranked products with an ABC analysis, count the A items most frequently and the C items least.

For a small shop, a monthly count of the top products plus a full count once or twice a year is a reasonable starting point. Adjust once you see how large your variances actually are.

## What counts as an acceptable variance?

That depends on the product. Counting 3 units off a 40-unit item of low value is very different from 3 units off a high-value item. Rather than copying a number from somewhere, set your own thresholds from your first few counts, for example: investigate any variance above a certain percentage or above a certain money value. Tighten the threshold as your process improves.

## A short checklist

- Freeze or hide the system quantity before counting.
- Pause stock movement while counting.
- Count location by location, and recount any variance.
- Calculate the variance in units, percent, and money.
- Investigate the biggest ones before adjusting.
- Log every adjustment with a reason.
- Review your notes after a few counts for repeating causes.

Stock counts feel like a chore, but each one shows you where your process leaks. Even a short count of your top products each month is enough to catch problems while they are still small.

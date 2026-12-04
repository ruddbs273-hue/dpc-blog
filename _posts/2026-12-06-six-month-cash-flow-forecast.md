---
title: "How to Build a 6-Month Cash Flow Forecast for a Small Business"
description: "Build a month-by-month cash forecast with opening cash, receipts and payments, then test a cautious scenario. Fictional numbers."
---
Profit and cash are not the same thing. A freelancer can finish a month "in profit" and still be unable to pay rent because clients have not paid yet. A cash flow forecast answers a different question from a profit report: **will I have enough money in the bank at the end of each month?**

This guide builds a six-month forecast with a handful of rows. All numbers are fictional examples.

## The structure

A forecast has one column per month and these rows:

| Row | Label | Type |
|---|---|---|
| 2 | Opening cash | Month 1: you type. After that: formula |
| 3 | Cash in (receipts) | You estimate |
| 4 | Cash out (payments) | You estimate |
| 5 | Net cash flow | Formula |
| 6 | Closing cash | Formula |

Put months across the top, for example Jan 2027 in column B through Jun 2027 in column G.

The formulas are short:

```
B5: =B3-B4
B6: =B2+B5
C2: =B6
```

Copy `B5:B6` across to column G, and copy `C2` across to `G2`. Each month opens with the previous month's closing cash.

## Step 1: Start with real opening cash

Use the actual balance of your business account (or the cash you set aside for the business), not what you hope you have. In our example, opening cash on 1 January is **3,000**.

## Step 2: Estimate cash in by when money arrives

Forecast receipts in the month the money will arrive, not the month you invoice. If a client usually pays 30 days after the invoice date, a December invoice is a January receipt. If you track invoices, your average days-to-pay is the best guide.

Our fictional monthly receipts:

| | Jan | Feb | Mar | Apr | May | Jun |
|---|---|---|---|---|---|---|
| Cash in | 2,400 | 2,000 | 2,600 | 1,800 | 2,200 | 2,400 |

## Step 3: List cash out, including the irregular items

Start with fixed costs (rent, subscriptions, insurance) and add variable ones (materials, ads, software). Then add the items people forget: annual renewals, equipment, and any tax payments that apply to you. Tax rules depend on your country, so check an official source or an accountant for your situation, and enter the amounts as normal payments.

Fictional monthly payments:

| | Jan | Feb | Mar | Apr | May | Jun |
|---|---|---|---|---|---|---|
| Cash out | 1,900 | 2,100 | 1,900 | 2,000 | 1,900 | 2,100 |

## Step 4: Read the result

Applying the formulas:

| | Jan | Feb | Mar | Apr | May | Jun |
|---|---|---|---|---|---|---|
| Opening | 3,000 | 3,500 | 3,400 | 4,100 | 3,900 | 4,200 |
| Net | +500 | -100 | +700 | -200 | +300 | +300 |
| Closing | 3,500 | 3,400 | 4,100 | 3,900 | 4,200 | 4,500 |

Check the arithmetic: 3,000 + 500 = 3,500, minus 100 = 3,400, plus 700 = 4,100, minus 200 = 3,900, plus 300 = 4,200, plus 300 = 4,500. A useful cross-check is that closing cash in June equals opening cash plus the sum of all six net values: 3,000 + (500 - 100 + 700 - 200 + 300 + 300) = 3,000 + 1,500 = **4,500**.

In this base case the lowest closing balance is 3,400 in February. That looks comfortable, but a forecast made only of hopes is not very useful. Test it.

## Step 5: Add a cautious scenario

Add a cell, say `J1`, called "Receipts factor", and change row 3 for the cautious copy of the sheet to `=B3*$J$1`. Set `J1` to 0.8, meaning only 80% of expected receipts arrive on time. Payments stay the same.

| | Jan | Feb | Mar | Apr | May | Jun |
|---|---|---|---|---|---|---|
| Cash in (80%) | 1,920 | 1,600 | 2,080 | 1,440 | 1,760 | 1,920 |
| Net | +20 | -500 | +180 | -560 | -140 | -180 |
| Closing | 3,020 | 2,520 | 2,700 | 2,140 | 2,000 | 1,820 |

The same business that ends June at 4,500 in the base case ends at 1,820 when receipts run 20% light. It never goes negative, but cash falls in most months after January (February, April, May and June) and ends at its lowest point in June. That is the kind of signal you want months in advance, while you can still act.

## Step 6: Add a warning line

Add a row "Minimum cash I want to keep" (for example, one month of payments, about 2,000 here) and a check:

```
B7: =IF(B6<$J$2,"Below minimum","OK")
```

where `J2` holds your minimum. In the cautious scenario, May (2,000) is exactly at the line and June (1,820) falls below it, so June would show "Below minimum". Your own minimum is a personal choice, not a rule.

## What to do when the forecast looks tight

- Chase overdue invoices first. It is the fastest way to bring cash forward.
- Shorten payment terms or ask for deposits on new work.
- Move optional spending by a month.
- Build a buffer in good months.

## Keep it honest

Update the sheet on the same day each month: replace the forecast for the month that just ended with actual figures, then extend the forecast by one month. Over time you will see which of your guesses are usually too optimistic, and your estimates will improve. A forecast is a planning tool, not a promise, and these example figures say nothing about what your own business will do.

---
title: "How to Price a Product: Profit per Unit, Margin and Break-Even"
description: "A step-by-step way to find your real profit per sale, set a price from a target margin, and work out break-even units, with formulas for Google Sheets or Excel."
template:
  name: Inventory & Reorder Tracker
  url: https://dpcompany.gumroad.com/l/jxshs
  note: a ready-made inventory and purchase-order spreadsheet to pair with your pricing sheet.
---
Many small sellers set a price by looking at what similar items cost and picking something close. That can work, but it hides a question that matters more: after fees, packaging, shipping and ads, how much of each sale do you actually keep?

All example amounts below are in one currency of your choice (dollars, euros, won) and are made up for illustration. This guide shows how to answer that with one small sheet. You will calculate profit per unit, turn a target margin into a price, and find how many sales you need each month to cover your regular costs. It works in Google Sheets or Excel.

## Start by listing every cost of one sale

The most common pricing mistake is counting only the cost of the item itself. A single sale usually carries several costs:

- **Product cost**: what you pay for the item, or the materials and your own supplies if you make it.
- **Packaging**: box, mailer, tape, labels, inserts.
- **Shipping you pay**: only the part you cover. If the customer pays shipping in full, leave it out.
- **Platform and payment fees**: often a percentage of the sale, sometimes plus a small fixed amount per order. Check your own platform's current fee page, because rates differ and change.
- **Advertising per order**: total ad spend divided by the orders it brought in. Use 0 if you do not advertise.

Costs that do not change with each sale, such as software subscriptions, a workspace or a monthly accounting fee, are overhead. We handle those separately in the break-even step.

## A worked example

*All numbers here are made up for illustration. Use your own.*

You sell a ceramic mug for 24.00.

| Item | Amount |
|---|---|
| Selling price | 24.00 |
| Fees: 10% of price plus 0.30 per order | 2.70 |
| Product cost | 8.00 |
| Packaging | 1.20 |
| Shipping you pay | 4.50 |
| Ad cost per order | 0.00 |
| **Total cost of one sale** | **16.40** |

Profit per unit = 24.00 − 16.40 = **7.60**.

Margin is profit as a share of the selling price: 7.60 / 24.00 = about 31.7%.

Markup is profit as a share of cost: 7.60 / 16.40 = about 46.3%. These two numbers describe the same sale, so be careful which one you are talking about. A "50% markup" and a "50% margin" are very different prices. This guide uses margin, because it tells you how much of each sale's income you keep.

## Build the sheet

Put labels in column A and numbers in column B. Rows 2 to 8 are inputs you type in.

| Row | Column A | Column B |
|---|---|---|
| 2 | Selling price | 24 |
| 3 | Fee percentage | 10% |
| 4 | Fixed fee per order | 0.30 |
| 5 | Product cost | 8 |
| 6 | Packaging | 1.20 |
| 7 | Shipping you pay | 4.50 |
| 8 | Ad cost per order | 0 |

Enter the fee percentage as a percent (10%), not as 10, or the formulas will give nonsense results.

Now add the calculated rows.

**Fees in money (B9):**

```
=B2*B3+B4
```

**Total cost of one sale (B10):**

```
=B9+B5+B6+B7+B8
```

**Profit per unit (B11):**

```
=B2-B10
```

**Margin (B12):**

```
=IF(B2=0, 0, B11/B2)
```

Format B12 as a percentage. With the example numbers you should see 7.60 profit and about 31.7% margin. If your sheet shows something different, check that the fee percentage is entered as a percent.

## Set a price from a target margin

Often the better question is the reverse: "I want to keep 35% of each sale. What should I charge?"

The fee is a percentage of the price, so it has to be handled together with your margin. Let P be the price, f the fee percentage, m the target margin, and C the costs that do not depend on price (fixed fee, product, packaging, shipping, ads). Then:

```
P = f×P + C + m×P
P × (1 − f − m) = C
P = C / (1 − f − m)
```

In the sheet, add the target margin in B13 (for example 35%), then the minimum price in B14:

```
=(B4+B5+B6+B7+B8)/(1-B3-B13)
```

For the mug: C = 0.30 + 8.00 + 1.20 + 4.50 + 0 = 14.00, so P = 14.00 / (1 − 0.10 − 0.35) = 14.00 / 0.55 = about **25.45**, and rounding up to 25.46 keeps you at or above target.

Check it at a price of 25.46: fees are 10% of 25.46 plus 0.30, which is 2.846. Add the other costs (8.00 + 1.20 + 4.50 = 13.70) and the total cost is 16.546. Profit is 25.46 − 16.546 = 8.914, and 8.914 / 25.46 = 35.0%. The target is met.

Also check that 1 − f − m stays above zero. If your fees and target margin add up to 100% or more, no price can reach the target, and the formula will return an error or a negative number.

## Find your break-even point

Overhead is what you pay each month no matter how many units you sell. Suppose it is 120 per month (again, made up). Each sale contributes 7.60 toward that.

Add monthly overhead in B15, then break-even units in B16:

```
=IF(B11<=0, "n/a", ROUNDUP(B15/B11, 0))
```

For the mug: 120 / 7.60 = 15.79, rounded up to **16 units a month** before you start earning a profit. The IF protects you from dividing by a zero or negative profit, where break-even is impossible at that price.

Seeing "16 mugs a month" is more useful than a vague feeling of being busy. If you only sell 10, you know whether to raise the price, cut a cost or reduce the overhead.

## Test what happens when things change

Because everything flows from the input cells, you can ask "what if" questions in seconds:

- **A supplier raises the product cost by 1.00.** Change B5 and watch profit and margin fall.
- **You start running ads costing 3.00 per order.** Set B8 to 3. Profit drops from 7.60 to 4.60, and break-even rises from 16 to 27 units (120 / 4.60 = 26.1, rounded up).
- **You offer free shipping.** Raise B7 to cover the full postage, and see the price you would need to keep your margin.

Try the same for a discount: lower B2 by 10% and look at the profit. Small sellers are often surprised by how fast a small discount eats into the profit that is left, because the costs do not shrink with the price.

## A short checklist

- [ ] List all per-sale costs, including packaging and the shipping you pay
- [ ] Look up your platform's current fees and enter them as a percentage plus any fixed amount
- [ ] Calculate profit per unit and margin for each product
- [ ] Choose a target margin and compute the minimum price
- [ ] Enter monthly overhead and calculate break-even units
- [ ] Recheck the sheet whenever a supplier, fee or shipping rate changes

## Common mistakes

- **Ignoring fixed fees.** A small per-order fee matters a lot on low-priced items.
- **Mixing up margin and markup.** Decide which one you use and label it in the sheet.
- **Pricing once and never again.** Costs change. Look at the sheet every few months.
- **Forgetting returns and damaged goods.** If you expect some, add a small allowance to the costs rather than hoping it will not happen.

Your price also has to fit what customers will pay, so this sheet gives you a floor, not the final answer. Use it to know the lowest price that still works, then decide where to go above it. Once you know your prices, a stock sheet helps you keep track of what you have to sell.

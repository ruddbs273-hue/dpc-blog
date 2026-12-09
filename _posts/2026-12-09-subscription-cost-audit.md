---
title: "Subscription Audit: Find, Price and Review Every Recurring Charge"
description: "A simple spreadsheet method for listing every recurring charge, converting it to a yearly cost, and deciding what to keep, cancel or review."
---
Small recurring charges are easy to forget. A software plan here, a storage upgrade there, a domain renewal once a year. Each one looks minor, but together they are a fixed cost that leaves your account whether or not you had a good month. This guide shows how to list them all in one sheet, put them on a common basis, and make a keep-or-cancel decision for each.

You need a spreadsheet and about an hour with your bank and card statements. No special formulas are required.

## Step 1: Collect every recurring charge

Open your last three months of bank and card statements (use twelve months if you can, because annual charges will not show up in a short window). Scan for charges that repeat at a regular interval. Also check:

- App store and marketplace subscriptions, which are billed by the store and often hidden in a separate settings page.
- Payment-platform and invoicing tools that charge a monthly fee.
- Annual renewals such as domains, hosting, licences and professional memberships.
- Trials that converted to paid plans.

Write each one down, even if you are sure you will keep it. The goal of this step is completeness, not judgement.

## Step 2: Set up the columns

Create a sheet with one row per charge and these columns:

| Column | What goes in it |
|---|---|
| A: Service | Name of the tool or service |
| B: Purpose | What you use it for, in a few words |
| C: Price | The amount charged each time |
| D: Billing period | Monthly, Quarterly or Yearly |
| E: Monthly cost | Formula (below) |
| F: Yearly cost | Formula (below) |
| G: Next renewal date | The date it will charge again |
| H: Last used | Roughly when you last opened it for real work |
| I: Decision | Keep, Review or Cancel |

## Step 3: Put everything on the same basis

Prices quoted monthly and yearly are hard to compare. Convert each one to a monthly and a yearly figure. If billing period is in column D and price is in column C, the monthly cost in E2 is:

```
=IF(D2="Monthly", C2, IF(D2="Quarterly", C2/3, IF(D2="Yearly", C2/12, "")))
```

and the yearly cost in F2 is simply:

```
=E2*12
```

Add a total at the bottom with `=SUM(F2:F40)`. Seeing a single yearly total is often the most useful part of the exercise, because it turns many small numbers into one figure you can compare with your income and other costs.

If you pay in more than one currency, add a column for the currency and convert using a rate you note in a cell. Update that cell when you review the sheet, because exchange rates change.

## Step 4: Decide with three questions

Go through each row and answer three questions honestly.

1. **Did I use it in the last 60 days for real work?** If not, mark it Review.
2. **Does it directly help me earn money, serve customers or meet a legal requirement?** If yes, it is likely a Keep. If you are unsure, mark it Review.
3. **Is there a cheaper plan, a free option, or another tool I already pay for that does the same job?** If yes, note it in the Purpose column and mark Review.

Cancel only what you are sure about. For Review items, write a specific action and a date, such as "check usage on the 15th" or "downgrade before the renewal date."

You can add conditional formatting to make the sheet easier to read. For example, highlight the renewal date when it is within 30 days:

```
=AND(G2<>"", G2-TODAY()<=30, G2>=TODAY())
```

Use this as a custom formula rule on column G.

## Step 5: Watch the renewal dates

One common way a forgotten subscription costs money is an annual renewal that arrives without warning. Sort the sheet by next renewal date and put the dates into a calendar reminder two weeks ahead. Two weeks gives you a reasonable buffer to decide and to read the cancellation terms if you want to cancel.

Before cancelling, check three things: whether you will lose data you need (export it first), whether the plan runs until the end of the paid period, and whether cancelling requires a step beyond clicking a button, such as confirming by email. Terms differ by provider, so read the provider's own page rather than assuming.

## Step 6: Review on a schedule

Set a repeating reminder to open the sheet once a quarter. Each review takes a few minutes if the sheet is current:

- Add new charges you started since the last review.
- Update the "Last used" column.
- Re-check anything marked Review.
- Compare the yearly total with last quarter's total.

If your sheet and your statements disagree, trust the statements and fix the sheet.

## Where audits go wrong

- **Counting only monthly plans.** Annual charges are the ones most likely to be missed, so include them.
- **Ignoring tax treatment.** Whether a software cost can be deducted depends on your country and your situation. This guide does not cover that, so ask a qualified local tax adviser or check your tax authority's published guidance.
- **Cancelling by feel.** A tool that feels unused may be quietly part of a weekly routine. Check the last-used date or your account's activity page before cancelling.
- **Treating the total as a target.** The aim is not the smallest possible number. The aim is that every recurring charge has a reason you can state in one sentence.

## Keep the list alive

Once the sheet is current, it is worth keeping. It shows your fixed costs, the yearly total, and the next renewal date for each item. It also feeds later work: it feeds directly into a break-even calculation or a cash flow forecast, because recurring costs are the part of your outgoing money you can predict most reliably.

Savings will vary. Some people find very little to cut and others find several tools they no longer need, so treat the audit as a way to see your costs clearly, not as a promise of a particular saving.

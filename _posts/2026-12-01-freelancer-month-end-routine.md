---
title: "A Month-End Money Routine for Freelancers (In Under an Hour)"
description: "A simple month-end routine for freelancers: sort income and expenses, check invoices, set aside money, and see your real profit with a few spreadsheet formulas."
template:
  name: Freelancer Finance Workbook
  url: https://dpcompany.gumroad.com/l/nvxeoh
  note: an Excel workbook with income, expenses, invoices and a profit dashboard. Price $12.
---
In our experience, a lot of money stress comes from not being able to see the numbers. Invoices go out, payments arrive at odd times, and a few subscriptions quietly renew. Without a regular look at the numbers, it is hard to answer simple questions: Did I actually make money this month? Who still owes me? Can I afford a slow month?

A short, repeatable routine at the end of each month answers those questions. This guide walks through one that fits in about an hour once it is set up. You can do it in any spreadsheet tool.

## Step 1: Keep one place for every transaction

Create one sheet called `Transactions` with these columns:

| Date | Type | Category | Client or vendor | Amount | Notes |
|---|---|---|---|---|---|
| 2026-11-03 | Income | Design work | Client A | 800 | Invoice 014 |
| 2026-11-05 | Expense | Software | Design tool | 25 | Monthly plan |

Rules that keep this sheet usable:

- **One row per payment received or paid.** Do not combine several into a single line.
- **Type is only "Income" or "Expense".** Use a dropdown (Data validation in Google Sheets or Excel) so you cannot mistype it.
- **Categories come from a short list.** Six to ten is plenty: for example Software, Equipment, Marketing, Travel, Fees, Learning, Other. Too many categories make the monthly review slow and the totals noisy.
- **Amounts are positive numbers.** The Type column decides the direction.

## Step 2: Enter the month's data in one sitting

At month end, open your bank or payment-processor export and your invoice list. Add any rows missing from `Transactions`. Do it in one session rather than a little each day; for many people a single batch is easier to keep up with.

Two habits help:

1. **Record income on the date the money arrives**, not the invoice date. This is a "cash view" and it shows what you could actually spend. (Which view is correct for tax purposes depends on your country, so check your local tax authority's guidance for that.)
2. **Note the gross amount.** If a platform keeps a fee before paying you, record the full amount as income and the fee as an expense in a "Fees" category. Otherwise you will not see how much the platforms cost you.

## Step 3: Add a Monthly Summary sheet

Make a sheet called `Summary`. In cell A2 put a month start date, such as 2026-11-01. Then use SUMIFS to total by type for that month.

Income for the month:

```
=SUMIFS(Transactions!E:E, Transactions!B:B, "Income",
        Transactions!A:A, ">="&A2,
        Transactions!A:A, "<"&EDATE(A2,1))
```

Expenses for the month, same formula with "Expense". Put income in B2 and expenses in C2. Then put the profit formula in D2:

```
=B2-C2
```

Profit margin (in E2, using the profit in D2):

```
=IF(B2=0, 0, D2/B2)
```

Spend a moment on the margin. A month with high income and a thin margin tells a different story than one with modest income and a healthy margin.

Expenses by category, to see where the money goes:

```
=SUMIFS(Transactions!E:E, Transactions!B:B, "Expense",
        Transactions!C:C, F2,
        Transactions!A:A, ">="&$A$2,
        Transactions!A:A, "<"&EDATE($A$2,1))
```

Put category names down column F and copy the formula down. Sort or chart the results. A simple bar chart is enough.

## Step 4: Check who still owes you

Add an `Invoices` sheet:

| Invoice # | Client | Issued | Due | Amount | Paid date |
|---|---|---|---|---|---|
| 014 | Client A | 2026-11-01 | 2026-11-15 | 800 | 2026-11-03 |
| 015 | Client B | 2026-11-20 | 2026-12-04 | 450 | |

Add a Status column:

```
=IF(F2<>"", "Paid", IF(D2<TODAY(), "Overdue", "Open"))
```

At month end, filter for "Overdue" and "Open". For each overdue invoice, decide on one action: send a polite reminder, or call. Write the action in a Notes column. Total money still owed:

```
=SUMIFS(E:E, F:F, "")
```

Seeing this number every month matters. Late payments can leave you short on cash even when work is plentiful.

## Step 5: Set money aside before you spend it

Freelance income usually arrives without anything withheld. A common practice is to move a fixed percentage of each month's income into a separate savings account for taxes and slow periods. The right percentage depends on your country, your income level and your situation, so it is worth asking a local accountant or reading your tax authority's website rather than copying a figure from the internet.

In the spreadsheet, make the percentage a single input cell so you can change it:

```
Set-aside % (B10): 25%     <- example only, replace with your own
Set-aside amount:  =B2*B10
Spendable profit:  =D2-(B2*B10)
```

Then actually move the money. A number in a sheet is not savings.

## Step 6: Track a rolling average

One month is noisy. Freelance income can swing a lot. Add a row that averages the last three months of income:

```
=AVERAGE(B2:B4)
```

(with months listed in rows 2 to 4). Use the average, not your best month, when you decide on regular spending such as rent for a workspace or a new subscription. It also gives you a sense of your "runway": how many months of expenses your savings would cover.

```
Runway (months) = Savings balance / Average monthly expenses
```

## Step 7: Ask three questions and write the answers down

Finish with a few notes. They take five minutes and turn numbers into decisions:

1. **Which client or type of work gave the best return for my time?** (Compare income per client against the hours you spent, if you track hours.)
2. **Which expense can I cancel or reduce?** Look at the top two categories first, and any subscription you have not used.
3. **What is one thing to do next month?** For example: raise a rate for new clients, follow up on two overdue invoices, or pause a tool.

Keep these notes in a Notes cell on the Summary sheet, one line per month. After a few months the log shows patterns that a single month cannot.

## A checklist you can copy

- [ ] Export bank and payment data for the month
- [ ] Add missing rows to Transactions
- [ ] Check categories look sensible
- [ ] Update Summary: income, expenses, profit, margin
- [ ] Review overdue and open invoices; pick one action each
- [ ] Move the set-aside amount to savings
- [ ] Update the three-month average and runway
- [ ] Write three notes

## Common mistakes

- **Mixing personal and business spending.** If you can, use a separate account or card for the business. It makes Step 2 much faster.
- **Skipping months.** A missed month becomes two months of catch-up, then three. Even a rough 20-minute pass is better than none.
- **Over-engineering.** Start with the sheets above. Add charts or extra columns only when a question demands them.
- **Treating revenue as profit.** The Summary sheet exists to show the difference.

If you would rather not build the sheets yourself, [the Freelancer Finance Workbook](https://dpcompany.gumroad.com/l/nvxeoh) follows this routine. Either way, the routine matters more than the tool: a calm hour at the end of each month tends to beat a stressful scramble later.

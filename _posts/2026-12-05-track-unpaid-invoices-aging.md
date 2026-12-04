---
title: "How to Track Unpaid Invoices and Overdue Payments in a Spreadsheet"
description: "Build a simple invoice tracker with status, days overdue and aging buckets, using fictional numbers and formulas you can paste into Excel or Google Sheets."
template:
  name: Freelancer Finance Workbook
  url: https://dpcompany.gumroad.com/l/nvxeoh
  note: an Excel workbook with an Invoices sheet that sets Paid, Open or Overdue, counts days overdue and labels each unpaid invoice with an aging bucket, plus income, expenses and a dashboard.
---
Sending an invoice feels like finishing a job, but the money is not yours until it arrives. For freelancers and small sellers who invoice, late payments are easy to lose track of. A simple tracker tells you three things at a glance: who owes you, how much, and for how long.

All numbers below are made up for illustration.

## Step 1: One row per invoice

Create a sheet called `Invoices` with these columns:

| Col | Header | You type or formula |
|---|---|---|
| A | Invoice # | You type |
| B | Client | You type |
| C | Issue date | You type |
| D | Due date | You type |
| E | Amount | You type |
| F | Paid date | You type when money arrives |
| G | Status | Formula |
| H | Days overdue | Formula |

Put a single "as-of" date in cell `K1`. Type `=TODAY()` for live use, or a fixed date when you want to reproduce a report. Using one cell means every row is measured against the same day.

## Step 2: Status and days overdue

In `G2`:

```
=IF(A2="","",IF(F2<>"","Paid",IF($K$1>D2,"Overdue","Open")))
```

In `H2`:

```
=IF(G2="Overdue",$K$1-D2,0)
```

Fill both down. A paid invoice is never overdue, and an invoice is only overdue after its due date has passed. An invoice due today is still "Open".

## Step 3: Try it with sample data

Here are five fictional invoices, measured as of 2026-12-04.

| Invoice | Client | Issued | Due | Amount | Paid | Status | Days overdue |
|---|---|---|---|---|---|---|---|
| 101 | Client A | 2026-11-03 | 2026-11-17 | 800 | 2026-11-20 | Paid | 0 |
| 102 | Client B | 2026-11-10 | 2026-11-24 | 450 | | Overdue | 10 |
| 103 | Client C | 2026-10-15 | 2026-10-30 | 1,200 | | Overdue | 35 |
| 104 | Client D | 2026-12-01 | 2026-12-31 | 600 | | Open | 0 |
| 105 | Client A | 2026-11-13 | 2026-11-27 | 300 | | Overdue | 7 |

Check one by hand: invoice 103 was due on 30 October. From 30 October to 4 December is 1 day left in October + 30 days in November + 4 days in December = 35 days. Invoice 102 is due 24 November, so 6 days left in November + 4 = 10 days.

## Step 4: Total what is outstanding

Unpaid money is Open plus Overdue:

```
=SUMIFS(E:E,G:G,"Open")+SUMIFS(E:E,G:G,"Overdue")
```

For the sample: 450 + 1,200 + 300 (overdue) + 600 (open) = **2,550 unpaid**. Of that, 1,950 is overdue (450 + 1,200 + 300), which is about 76% of what is outstanding. That share is a useful warning light: if most of your unpaid money is already late, follow-ups matter more than new sales.

## Step 5: Aging buckets

"Aging" groups unpaid invoices by how late they are. Add column I, `Bucket`:

```
=IF(G2="Open","Not yet due",IF(G2<>"Overdue","",IF(H2<=30,"1-30 days",IF(H2<=60,"31-60 days","61+ days"))))
```

Paid invoices get a blank bucket. Then total each bucket with `SUMIFS(E:E,I:I,"1-30 days")` and so on (use `"Not yet due"` for the first row). The sample gives:

| Bucket | Invoices | Amount |
|---|---|---|
| Not yet due | 104 | 600 |
| 1-30 days late | 102, 105 | 750 |
| 31-60 days late | 103 | 1,200 |
| 61+ days late | none | 0 |
| **Total unpaid** | | **2,550** |

The buckets add up to the same 2,550 you got in Step 4. That is your built-in check: if the two totals differ, a row has a wrong status or an empty amount. The cut-offs (30 and 60 days) are a common convention, not a rule. Pick ones that fit your clients' normal payment habits.

## Step 6: Measure how long clients take to pay

Add column J, `Days to pay`:

```
=IF(F2="","",F2-C2)
```

Invoice 101 was issued 3 November and paid 20 November: 17 days. With real data, average this column per client using `AVERAGEIFS`. If one client always pays about two weeks after the due date, you can plan around it, or shorten their terms or ask for a deposit next time.

## A weekly habit that makes it work

1. Set `K1` to today.
2. Enter any payments that arrived and fill in their Paid date.
3. Sort by Days overdue, largest first.
4. Send a polite reminder for anything in the 1-30 bucket, and a firmer, personal message for older ones.
5. Record the follow-up in a Notes column so you do not repeat yourself.

Keep reminders to people you have actually invoiced. Collecting payment is a normal business conversation, but rules about late fees and interest differ by country and contract, so check the rules where you work before charging them.

## Limits of this approach

- It assumes one payment per invoice. Partial payments need an extra column for "amount received".
- It does not handle currencies. Keep one sheet per currency.
- It tracks cash that is owed, not whether the work was profitable. For that, see a monthly profit summary.

A tracker like this is not a substitute for accounting software or advice from an accountant, but it is enough for most solo businesses to stop being surprised by late payments.

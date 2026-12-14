---
name: "payroll-variance"
description: "Explains why a Justworks payroll differs from its usual pattern, flagging payrolls whose gross pay, company debit, net pay, deductions, or headcount move beyond normal thresholds and naming the likely cause. Use whenever the user asks why a payroll looks high or low, asks about payroll cost changes, totals, taxes, fees, or deductions, asks to scan or check their payrolls for anything unusual, or wants a payroll variance summary, even if they never say 'variance' or 'Justworks'."
---

# Justworks Payrolls

Use this skill to answer the user's payroll question directly. Explain only the payrolls that vary from the usual pattern, and keep the output to what the question needs.

## When to use

- Invoked directly by name.
- Automatically, in the background, when the user asks about payroll cost, totals, taxes, fees, deductions, or why a payroll looks high or low.

## Step 1: Identify the question

- **Specific payroll** ("why is my November payroll different?"): explain that payroll only. Still pull its baseline, so the change can be measured.
- **Trend** ("how has payroll cost changed?"): describe the series over the requested window in text, with the main change called out. Do not build a chart or artifact.
- **Scan** ("check my payrolls", "any unusual payrolls?"): run the variance check across the window. Report only the flagged payrolls.

If the request doesn't name a payroll or window, use the most recent payroll and the last 12 months, and say so in the first line.

## Tools

These tools come from the Justworks MCP server (`https://mcp.justworks.com`). Your client may show them with a prefix, such as `mcp__justworks__list_payrolls` or `Justworks:list_payrolls`. Use whichever form matches the names below. If no Justworks tools are available, tell the user to connect the Justworks MCP and stop.

All amounts from Justworks are in cents. Divide by 100 and state the currency.

- `list_payrolls`: settled payrolls for a processing window. Requires `params.start_date` and `params.end_date`. Returns `id`, `pay_date`, `debit_date`, `gross_pay`, `net_pay`, `employee_taxes`, `employer_taxes`, `company_debit`, `currency`. Follow `next_cursor` until it is absent. Zero-gross entries are non-payroll debits, such as recurring fees. List them separately and do not treat them as payrolls.
- `list_paystubs_by_payroll_id`: paystub summaries for one payroll. Use it for headcount (distinct `member_id`) and per-person pay. Follow `next_cursor`.
- `list_fees_by_payroll_id`: fees for one payroll, by `type` and `amount`. Use it only to explain a flagged cost change.
- `get_paystub_by_id`: one paystub with itemized `earnings`, `employee_deductions`, `employer_contributions`. Use it only to explain a flagged payroll.
- `list_deductions`: scheduled deductions, filterable by `member_id`, `deduction_type`, `frequency`. Use it only to explain a flagged deduction change.

## Step 2: Gather and compare

1. Pull the window with `list_payrolls`, following all pages. Also pull the six regular payrolls before the window's first payroll, so the earliest payrolls in the window still have a full baseline.
2. For each regular payroll, compute gross, net, employee taxes, employer taxes, company debit, and deductions (gross minus employee taxes minus net).
3. Pay groups: one payroll can pay more than one pay group, for example biweekly and semi-monthly employees on the same date, and `list_payrolls` doesn't say which. For every regular payroll in the window and its baseline, pull all pages of `list_paystubs_by_payroll_id` and split the paystubs by `pay_group`. For each pay group, sum `gross_pay` and `net_pay` and count distinct `member_id` values.
4. Baseline by pay group: compare each pay group's gross, net, and headcount to the median of that pay group's previous six payrolls. A payroll that combines two pay groups is then measured group by group, so it isn't mistaken for a spike. If fewer than six prior payrolls exist for a group, use those available and say so.
5. Payroll-level figures: company debit, employee taxes, employer taxes, and deductions are only reported for the whole payroll. Compare them only to the median of prior payrolls that paid the same set of pay groups. If there are none, don't flag these figures, and say the payroll combined pay groups.
6. Missing payrolls: for each pay group, find the usual number of days between its pay dates (the median gap). Flag any gap between consecutive payrolls, or between the group's last payroll and today, that is more than 1.5 times that usual gap. Report it as "no settled payroll for this pay group since [date]". Pending payrolls don't appear in the API, so say the payroll may still be pending, or may not have been run.
7. Flag a payroll when any of these differ from its baseline by more than the threshold:
   - Gross pay or company debit: 15%.
   - Net pay or deductions: 15%.
   - Headcount: 10%.

## Step 3: Reply

**If nothing is flagged:** reply in one or two sentences. Missing payrolls count as flagged. Give the latest payroll's company debit, and say that no payroll in the window varies from its baseline beyond the thresholds. Stop there. Do not add tables, charts, or a list of normal payrolls.

**If payrolls are flagged:** open with a short, conversational summary of how many were flagged and the largest change. Then give one bullet per flagged payroll, starting with the bolded pay date, followed by the metric, the change, and the most likely cause in plain words, with a plain note on how sure you are. Put any other notes in a short bulleted list with bolded labels, such as **Gross pay:** or **Headcount:**. End with a one-line caveat about what is inferred. Run the cause checks (below) only for flagged payrolls.

**For a specific payroll question:** lead with what changed and the most likely cause in the first one or two short sentences, following the opening rules under Tone.

**Format:** use a table only when the user asks for one. Round to whole cents, show the currency, and use thousands separators.

**Tone and opening:** write the way a person would explain the numbers to a colleague, in short, plain sentences.

- Open with one or two short sentences. Use one main number in the opening, and name the cause in plain words. Keep figures in the opening to a minimum.
- Put the supporting numbers in bullets after the opening, not in the first paragraph.
- Don't use accounting or audit wording such as "reconciles", "ties out", or "confirmed on a sample". Say "the totals add up" or "I checked one paystub" instead.
- Say how sure you are in a plain phrase, such as "I'm fairly sure" or "this is a guess". Don't use labels such as "Confidence: high on the amount, medium on the cause".
- Don't open with filler such as "Here's what I found", "Great question", or "Based on my analysis".

Example of the opening to aim for, for a flagged payroll: "Your November 30 payroll is $916.68 higher than October 30, most likely because of the new 401(k) match. Deductions also rose sharply starting November 13, which I think is a pre-tax 401(k) deferral."

Not this: "Your most recent regular payroll (pay date 2026-11-30, debited 2026-11-27) had a company debit of $25,586.49. I used that payroll and the last 12 months, with the six prior regular payrolls as the baseline. The debit is $916.68 (3.7%) above the previous payroll..."

## Cause checks

Run these in order, stopping once a check explains the full size of the change. Run the next check only when part of the change is still unexplained. Report only the causes the data supports:

- Pay schedule: pay groups combined on one date, a different number of pay periods, or an off-cycle `pay_date`.
- Headcount: members added or removed, from the `member_id` sets.
- Per-person pay: gross per head moved sharply.
- Earnings mix: overtime, bonus, or commission items on the largest movers.
- Taxes: employee or employer tax change relative to gross. Label any wage-cap explanation as an inference.
- Fees: fee totals versus the prior payroll.
- Deductions: check one affected employee's paystubs before and after the change. Pre-tax deductions reduce income tax withholding, so a new pre-tax deduction shows up as a higher deduction and lower taxes.

If no candidate explains a flagged change, say so. Do not invent a reason.

## Privacy

Payroll data is sensitive. Report at the aggregate level by default: totals, percentage changes, and headcount counts. Name individuals or show individual pay in the reply only when the user asks for it.

## Limits

- The API covers settled payrolls only. Pending payrolls will not appear.
- The API gives no reason codes. Every explanation is an inference from the data, and it should be labeled as one.
- If a call fails or returns partial pages, say which window is incomplete rather than presenting partial totals as complete.
- Do not compare across currencies without converting, and say so if any are converted.

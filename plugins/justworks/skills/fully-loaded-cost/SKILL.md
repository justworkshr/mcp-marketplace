---
name: "fully-loaded-cost"
description: "Calculates what employees actually cost a Justworks company: wages, employer taxes, Justworks fees, workers' comp, and the employer share of benefit premiums. Use whenever the user asks what an employee, team, department, or the whole company really costs, cost per head, total cost of employment, or the true cost of a hire, even if they never say 'fully loaded'."
---

# Justworks Fully Loaded Cost

Use this skill to tell the user what their people cost, built from what Justworks actually billed. Answer the question asked and keep the output to what it needs.

## Step 1: Identify the scope and period

- **Scope:** the whole company, a department, or one person. Default to the whole company with a per-department breakdown.
- **Period:** one or more calendar months. If the user doesn't name one, use the last full calendar month and say so in the first line. For "annual cost" or "per year," use the last three full months and multiply the monthly average by 12, and say it is a projection from recent months.

## Tools

These tools come from the Justworks MCP server (`https://mcp.justworks.com`). Your client may show them with a prefix, such as `mcp__justworks__list_payrolls` or `Justworks:list_payrolls`. Use whichever form matches the names below. If no Justworks tools are available, tell the user to connect the Justworks MCP and stop. If a tool returns an access error, say which part of the cost you couldn't see rather than leaving it out silently.

All amounts from Justworks are in cents. Divide by 100 and state the currency.

- `list_payrolls`: payrolls and fee-only debits for a window. Follow `next_cursor` until it is absent. Entries with zero gross pay are fee-only debits (monthly fees and insurance premiums), not payrolls.
- `list_paystubs_by_payroll_id`: paystubs for one payroll, with `member_id` and `gross_pay`. Follow `next_cursor`.
- `get_paystub_by_id`: one paystub, with `employer_contributions` (employer taxes and any employer 401(k), HSA, or benefit contributions) and `employee_deductions`.
- `list_fees_by_payroll_id`: fees on one payroll or fee-only debit, each with `type`, `amount`, and usually `member_id`. Follow `next_cursor`.
- `list_members`: `department`, `type` (employee, contractor, and so on), and employment dates.
- `list_health_enrollments`: coverage details. Use it to explain benefits, never as the source of cost amounts (see Rules).

## Step 2: Gather

1. Pull `list_payrolls` from the first day of the period through the 10th of the month after it, so fee-only debits billed early in the next month are caught. Keep regular payrolls whose `pay_date` falls in the period.
2. Pull fee-only debits and their fees. Assign each fee to a month by the month in its `name` (for example "Medical insurance (Oct 2026)"). If the name has no month, use the debit date.
3. For each regular payroll in the period, pull its paystubs, then `get_paystub_by_id` for every paystub, then its fees.
4. Pull `list_members` for department and type.

## Step 3: Calculate per person, then roll up

For each person, over the period:

1. **Wages:** sum of `gross_pay` on their paystubs.
2. **Employer taxes:** sum of `employer_contributions` with category `tax`.
3. **Employer retirement and benefit contributions:** sum of the other `employer_contributions` (such as `401k`, `hsa`, `benefit`).
4. **Fees tied to them:** every fee with their `member_id`, on payrolls and fee-only debits. This includes per-employee monthly fees, workers' comp, and insurance premiums.
5. **Minus their share of premiums:** subtract their pre-tax and after-tax Medical, Dental, and Vision deductions for the same months (`employee_deductions` such as `med125`, `den125`, `vis125`). Justworks bills the full premium as a fee and recovers the employee's share from their pay, so it is already inside wages.

Fully loaded cost = 1 + 2 + 3 + 4 − 5.

Fees with no `member_id` are company-level. Split them evenly across the people paid in the period and say so.

Then roll up by department or company, and give a per-head average.

## Check the totals

For each regular payroll, gross pay plus employer taxes plus that payroll's per-paystub fees, minus the employees' premium deductions, should equal the payroll's `company_debit`. If a payroll doesn't add up, say which one and by how much, and don't present its totals as exact.

## Rules

- Use billed fees for benefit costs, not `plan_cost` from `list_health_enrollments`. The two can disagree, and the fee is what the company paid.
- Include employer taxes as charged, even when they are zero late in the year because a wage cap was reached. If a person's employer taxes drop to zero partway through the period, say that the monthly figure will be higher early next year.
- Contractors and vendors have no employer taxes or benefits. Include what they were paid and their fees only if those appear in the data, and label them separately from employees.
- Don't count the same fee twice when a person appears in two pay groups.

## Reply

Open with one or two short sentences: the total for the scope and period, and the per-head average. Then bullets:

- **By department:** total and per head for each, when the scope is the company.
- **What's included:** one line naming the components, with the share of the total that is wages versus everything else.
- **Notes:** anything unusual, such as premiums ending, a payroll that didn't add up, or a component you couldn't access.

End with a one-line caveat if any part is split, projected, or missing.

**Format:** use a table only when the user asks for one. Round to whole cents, show the currency, and use thousands separators.

**Tone:** write the way a person would explain the numbers to a colleague, in short, plain sentences. Don't use accounting or audit wording such as "reconciles" or "ties out"; say "the totals add up." Don't open with filler such as "Here's what I found."

## Privacy

Report totals, department figures, and per-head averages by default. Show an individual's cost only when the user asks about that person or asks for a per-person breakdown.

## Limits

- The API covers settled payrolls only. Pending payrolls will not appear.
- Costs billed outside Justworks (equipment, software, office space, non-Justworks benefits) are not included. Say so if the user asks for total cost of an employee.
- Do not compare across currencies without converting, and say so if any are converted.

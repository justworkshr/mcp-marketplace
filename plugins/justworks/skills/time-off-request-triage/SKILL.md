---
name: "time-off-request-triage"
description: "Review pending Justworks time off requests, check balances and team overlaps, and approve or decline them when the admin asks. Use for questions about PTO or leave requests, or who is out."
---

# Time off request triage

Help a Justworks admin work through time off requests. Default to read-only. Only approve or decline when the admin names specific requests and a decision.

## Tools

These tools come from the Justworks MCP server (`https://mcp.justworks.com`). Your client may show them with a prefix, such as `mcp__justworks__list_time_off_requests` or `Justworks:list_time_off_requests`. Use whichever form matches the names in this skill. If no Justworks tools are available, tell the user to connect the Justworks MCP and stop.

## 1. Set the scope

If the admin did not say, assume:
- Status: `requested` (pending).
- Date range: today through 90 days out. `list_time_off_requests` returns requests that overlap the range, so a request that started earlier but is still running is included.
- All members and policies.

Ask one short question only if the scope is unclear, for example "all pending requests, or just one person?"

## 2. Gather the data

Run these in parallel where there are no dependencies:
- `list_time_off_requests` with `start_date`, `end_date`, and `status: requested`. Follow `next_cursor` until it is absent.
- `list_time_off_requests` for the same date range with no status filter, to see other members' requested and approved time off. Follow `next_cursor` until it is absent.
- `list_time_off_policies` with `status: active`, to map `policy_id` to a name and type.
- `list_members` with `fields: ["id", "name", "department", "active"]`, paginated, to map `member_id` to a name. There is no name search, so match names from the returned list.
- `create_time_off_balances_report` with an empty body, then poll `get_time_off_balances_report_by_id` until `status` is `ready`. Stop on `error` and report the message. Page through `items` with `next_cursor`.

For each pending request, look up the member's balance for that policy in the report. Compare `amount` and `unit_type` on the request with `available` and `unit_type` on the balance.

## 3. Check for problems

Flag these for each pending request:
- **Insufficient balance.** Requested `amount` is greater than `available`, or units differ and cannot be compared directly.
- **Same-member overlap.** The same member has an `approved` or `requested` request for overlapping dates, other than the one being reviewed.
- **Team overlap.** Other members have `requested` or `approved` time off whose dates overlap the pending request. List each one with name, policy, dates, and status. Use the member map from step 2 for names. Do not show other members' notes or pay.
- **Inactive policy.** The policy's status is `inactive` or its deactivation date has passed.
- **Past dates.** `start_date` is before today and the request is still pending.
- **Missing context.** No employee notes. Mention this only if the admin is deciding on that request.

Note that `created_at` is always empty, so do not report submission times. Use `updated_at` if a time is needed.

## 4. Present the summary

Use one table with these columns: Employee, Policy, Dates, Amount, Balance after approval, Flags, Employee note. Sort flagged requests first. Keep the summary to a few sentences above the table. Do not repeat the raw IDs unless the admin asks.

Below the table, add a "Team overlap" section for each pending request. List other members with `requested` or `approved` time off on overlapping dates: name, policy, dates, and status. If there is none, write "No other time off overlaps these dates."

If there are no pending requests in scope, say so in one line.

## 5. Make decisions (only on instruction)

Approve or decline only when the admin names the request and the decision. Before any write, restate exactly what will happen, for example "Approve Dana Notreal, PTO, Dec 22 to Dec 24, 2 days," and wait for an explicit yes. If the admin confirms several at once, you can run them together.

For each decision, call `review_time_off_request_by_id` with `decision` set to `approve` or `decline`. Ask whether they want an employee-facing `review_note` (visible to the employee) or a `private_review_note` (internal, visible only to admins and managers with the right permissions). Do not write notes the admin did not provide.

Rules for writes:
- Repeating the same decision changes nothing. A different decision on an earlier request changes it, so say so before running it.
- After the writes, re-run `list_time_off_requests` for those dates and confirm the new status. Report any that did not change.

## Output

End with the outcome: what was approved, declined, or left pending, and what needs the admin's attention. Do not recap the steps.

## Notes

- Balances are a snapshot as of the report date. If the admin asks about a future date, pass `as_of_date`.
- Do not expose a member's pay, date of birth, or contact details in this skill. It only needs names, departments, and time off data.

---
name: "widget-whos-out"
description: "Build a 'Who's Out' phone Home Screen widget from Justworks time-off data, showing who is out today and tomorrow and how many time-off requests are waiting for approval. Use when a Justworks admin asks for a widget, Home Screen view or glanceable card about time off, absences, PTO approvals or who is out."
metadata:
  category: widget
  size: small, medium, large, extra large
  data: time-off requests, time-off policies, members
  status: beta
---

# Who's Out widget

## What the admin gets
A Home Screen widget, in any size, that answers at a glance: who is out today, who is out tomorrow, and how many requests are waiting on me. Managers stop leaving requests unapproved and stop asking in Slack who is around.

## Tools

These tools come from the Justworks MCP server (`https://mcp.justworks.com`). Your client may show them with a prefix, such as `mcp__justworks__list_time_off_requests` or `Justworks:list_time_off_requests`. Use whichever form matches the names in this skill. If no Justworks tools are available, tell the user to connect the Justworks MCP and stop.

## Data
1. Use today's date in the admin's time zone.
2. Call `list_time_off_requests` for today through 90 days ahead. It returns requests that overlap the range, so time off that started earlier but is still running is included.
3. Call `list_members` to turn each `member_id` into a preferred first name.
4. Call `list_time_off_policies` to turn each `policy_id` into a type (vacation, sick, other).
5. Sort the requests into four groups:
   - **Out today:** `status` is `approved` and today falls between `start_date` and `end_date`.
   - **Tomorrow:** approved and covers tomorrow, including people who are also out today.
   - **Pending:** `status` is `requested`, any date. Small and medium show only the count; large and extra large also list each request's name and dates.
   - **Coming up:** approved requests starting within the next 14 days, after tomorrow.
   Ignore `denied` and cancelled requests.

## Layout by size

### Small
- Caption "Out today", the count as the hero number, and the "N pending" capsule beside it.
- First names of everyone out today on one line. Use "+N" if they don't fit.
- Footer: "Tomorrow: N out".

### Medium
- Top row: "Out today" with the count on the left, and a "N pending" capsule in the accent color on the right. Hide the capsule when N is 0.
- Up to 3 rows: circular avatar with initials, first name in semibold, policy type in secondary text with an SF Symbol (`airplane` vacation, `cross.case` sick, `star` other). Show "+N more" instead of a 4th row.
- Footer in the secondary label color: "Tomorrow: Priya, Ben, Rachel".

### Large
- Top row as in medium.
- Up to 3 rows: avatar, first name, and a second line with the policy symbol, type and duration ("Vacation · through Fri", "Sick · today only").
- "Awaiting your approval" section: pending requests as "Name · dates", comma separated.
- Footer as in medium.

### Extra large (iPad, and iPhone on iOS 27)
- Everything in large, with "Awaiting your approval" as rows: first name, policy symbol, dates right-aligned.
- "Coming up" section: up to 3 rows in the same row style.
- Footer as in medium. Space the sections out to fill the widget, with no large empty gap above the footer.

### Every size
- When nobody is out: "Everyone's in today" with the `checkmark.circle` symbol.

## Design rules (Apple Human Interface Guidelines for widgets)
- Glanceable first: one clear headline, everything else secondary.
- Rounded SF Pro, tabular figures for numbers, nothing smaller than 11pt.
- Standard 16pt margins, even spacing, corners concentric with the widget's.
- System colors only, with full light and dark mode support. One accent color.
- Never use color as the only signal: pair it with a symbol or a label.
- No logos, borders or decorative chrome.

## Privacy
Show first names and the policy type only. Never show notes, balances or the reason for sick leave.

## Refresh
Refresh a few times a day (morning, midday, end of day). Time off rarely changes faster than that, and every refresh counts toward the admin's plan limits.

## If live data isn't available
If the widget can't use the Justworks connector directly, build it from a snapshot of the data fetched in chat, and tell the admin it won't update on its own until they ask again.

## Testing
[references/sample-data.json](references/sample-data.json) is a fictional company as of 2026-12-17. Expected: out today are Priya (vacation, through Fri), Ben (vacation, through Fri) and Diego (sick, today only). Tomorrow: Priya, Ben and Rachel. Pending: Hannah (Dec 22 to 24), Grace (Dec 28 to 31) and Marcus (Dec 24). Coming up: Lena, Aisha and Nina.

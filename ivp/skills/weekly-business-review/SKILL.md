---
name: weekly-business-review
description: "Write a weekly or monthly business review from the user's IVP ai data rooms: headline numbers against the previous period, what Signals flagged, what drove the changes and what needs attention. Use when the user asks for a weekly review, a business update, a team summary or 'how are we doing'."
---

Use when the user wants a review of how a team or the business is doing ("give me the weekly review for Sales", "how did we do this month?").

1. **Pick the area.** `list_data_rooms`, then choose the room the user named (or ask if there are several and nothing points to one). Call `get_data_room_brief` for its datasets, dashboards, Signals, tasks and data freshness.
2. **Headline numbers.** Prefer the room's agreed metrics: `get_semantic_layer`, then `query_metrics` for this period and the last. Otherwise read the room's main dashboard with `get_dashboard`, and use `compare_periods` on the 3 to 5 numbers that matter most (week for weekly reviews, month for monthly).
3. **What moved and why.** Take the largest movements, and the room's recent Signals from `list_signals`, and use `explain_change` to find the segments behind them.
4. **What needs attention.** Failed tasks from the brief, data that's out of date (from the brief or `check_data_freshness`), and Signals nobody has decided on yet.
5. **Write it.** A one-paragraph summary, then: headline numbers (current, previous, change), what drove the changes, what needs attention, and suggested next steps. Name the period and the sources. Only report numbers the tools returned, and say when data is stale.

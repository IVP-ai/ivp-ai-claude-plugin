---
name: dashboard-briefing
description: "Brief the user on an IVP.ai dashboard: what it tracks and what its numbers currently say. Use when the user asks to summarise, explain or review a dashboard or KPI board in IVP.ai."
---

Use when the user asks about a dashboard ("summarise the Sales dashboard", "what's on our KPI board?").

1. Call `list_dashboards` (with `search`) to find the dashboard, then `get_dashboard`. It returns each tile's current values, calculated the same way the dashboard calculates them.
2. Pick the 3 to 6 most important tiles (headline KPIs first, then trends) unless the user wants everything. For trend tiles, compare the latest point with the one before.
3. Write a short briefing: one line on what the dashboard is for, then the key numbers and notable movements. Quote figures exactly as returned.
4. Tiles marked `unsupported` or with a note (for example maps and pivots) are only shown in IVP.ai: mention them and give the dashboard's link. If the user asks why a number moved, use `explain_change` on the tile's `dataset_id`.

If the dashboard tools are missing, the user's IVP.ai plan doesn't include dashboards: say so rather than rebuilding the numbers another way.

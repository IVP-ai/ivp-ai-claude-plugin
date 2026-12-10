---
name: data-health-check
description: "Check whether the user's IVP.ai data can be trusted right now: which datasets are out of date, where data comes from, and which Deskless tasks failed. Use when the user asks if data is up to date, why a number looks wrong, or for a data health check."
---

Use when the user asks "is my data up to date?", "why does this dashboard look wrong?", "do a data health check".

1. **Freshness.** `check_data_freshness` for the workspace or data room in question (or everything the user can see). List what's stale first, with when it last refreshed and how it normally refreshes.
2. **Where a dataset comes from.** For a dataset that looks wrong, `get_dataset_lineage` shows the pipelines that build it, the datasets they read and the dashboards and tasks that use it, so you can say what else is affected. If that tool is missing, the user's IVP.ai plan doesn't include data lineage.
3. **Tasks.** When Deskless is on, `list_recent_runs` and `get_agent_status` show failed runs; report the error in plain words.
4. **Report.** A short list: what's fine, what's out of date (and what depends on it), what failed, and what the user can do in IVP.ai to fix it (for example reconnect a source or re-run a pipeline). This check only reads: it doesn't refresh or fix anything.

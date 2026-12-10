---
name: explore-data
description: "Answer a business question from the user's IVP.ai datasets by finding the right dataset, checking its columns, analysing and explaining the result. Use for questions about totals, trends, forecasts, rankings, comparisons, outliers, customer segments, retention or rows in the user's IVP.ai data."
---

Use the IVP.ai tools to answer questions about the user's data ("what were sales by region last quarter?", "who are our top customers?", "how did revenue compare with last month?").

0. **Use agreed metrics when they exist.** If the question is about a data room, or `describe_dataset` shows the dataset is in one, call `get_semantic_layer` for that data room. When the metric the user asks about is defined there, answer with `query_metrics` (metrics, dimensions with a time `grain`, filters, `order_by`) instead of `aggregate_dataset`, and say the figure uses the data room's agreed definition. Otherwise continue below.
1. **Find the dataset.** Call `list_datasets` with `search` set to a key noun from the question (it also matches column names). If several look plausible, pick the best match by name and mention which one you used; ask the user only if it is genuinely ambiguous.
2. **Check the columns.** Call `describe_dataset` before querying. Map the user's words to real columns (match on display names). Note which columns are `number` (needed for sums, averages and percentiles) and `timestamp` (needed for date bucketing and period comparisons).
3. **Compute, don't page.**
   - Totals, trends and rankings: `aggregate_dataset`. Trends group by the timestamp column with a `granularity` (month by default). Rankings group by the entity, sort by the metric descending and limit to the top N. Use `median` or `p90` when averages would be skewed by outliers.
   - "How did this period compare": `compare_periods` (latest complete period against the one before, or the same period last year), with `breakdown` when the user wants it by segment.
   - "Why did it change": `explain_change`, which ranks the segments that drove the change.
   - Named analyses, when the question matches one:
     - "What's in this data?": `profile_dataset`.
     - "Is it growing?": `analyse_trend` (growth per period, rolling average, direction).
     - "What will it be next quarter?": `forecast_metric`. Say it is a simple projection from past data, and give the likely range, not just the central figure.
     - "Anything unusual?": `find_outliers`.
     - "Which customers grew or shrank most?": `find_top_movers`.
     - "How dependent are we on our biggest customers?" or "what's our 80/20?": `analyse_concentration`.
     - "Who are our best customers, and who's at risk?": `segment_customers`.
     - "Do customers keep coming back?": `analyse_cohorts`.
     Pass on any notes a result returns (partial periods, too little history).
   - Use `preview_dataset` only when the user wants to see example rows.
4. **Answer.** Lead with the direct answer, then a compact table of the key rows. State the dataset, period, filters and any assumptions ("month = calendar month of Created"). If `truncated` is true, say the result was capped. If the numbers look old, check `check_data_freshness` and say when the data last updated.

Never invent numbers: only report values returned by the tools. If a column the question needs doesn't exist, say so and suggest the closest available one.

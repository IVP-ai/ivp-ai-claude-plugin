# IVP.ai for Claude

IVP.ai is a business data and analytics platform. This plugin connects Claude (claude.ai, Claude Desktop, Cowork and Claude Code) to your IVP.ai account, so you can ask questions about your company's data and get answers calculated on that data. It reads your data and, if you allow it on the consent page, can also make changes for you (listed under Access and data). It never deletes anything.

## What you can do

- Get an overview of a data room: its numbers, dashboards, Signals, documents and tasks
- Ask for totals, trends and rankings ("revenue by month", "top 10 customers by orders") and see them as charts
- Compare periods ("this month against last month") and find out what drove a change
- Use the agreed metric definitions in your data rooms, so numbers match what your team already reports
- See a dashboard's current values, calculated the same way IVP.ai calculates them
- See what Signals has flagged, and confirm, dismiss or mute what it watches
- Check whether your data is up to date and where it comes from
- Search data room documents, agent outputs and past missions, with citations back to the source
- Run named analyses on a dataset: profile it, trends, forecasts with a likely range, outliers, biggest movers, 80/20 concentration, customer segments and retention by cohort
- See what your Deskless tasks have produced since you last looked, and mark them as read
- Review Deskless AI agents, run a task again, start a mission or change when a task runs
- Add and update entries in your IVP.ai forms from a conversation, meeting notes or a list
- In Claude Code, download a dataset as a CSV file to analyse in code

## What it includes

- **MCP connector** to `https://api.ivp.ai/mcp`, IVP.ai's own server. You sign in with your IVP.ai account and approve access on IVP.ai's consent page. Results such as charts, dashboards and run status are shown in an interactive view where Claude supports it.
- **Skills:** `explore-data`, `dashboard-briefing`, `deskless-run-review`, `weekly-business-review`, `what-changed`, `data-health-check` and `log-to-form`, which guide Claude through answering data questions, briefing on dashboards, reviewing and running agents, writing business reviews, explaining changes, checking data health and logging entries.

## MCP server

IVP.ai's own MCP server (https://api.ivp.ai/mcp) connects Claude to the user's IVP.ai account, a business data and analytics platform. Users sign in with their IVP.ai account and approve access on IVP.ai's consent page. The server only reaches the workspaces, data rooms, datasets, dashboards and agents that user can already reach in IVP.ai, and only does what their role and plan allow.

Reading: find and describe datasets, data rooms and dashboards; total, rank and compare periods and explain what drove a change; query a room's agreed metrics; run named analyses (profile, trend, forecast with a likely range, outliers, top movers, 80/20 concentration, customer segments, retention by cohort); read Signals; check data freshness and where data comes from; search room documents, Deskless outputs and past missions with citations; review Deskless agents, runs and new outputs. Results can be shown as interactive charts, tables and dashboards.

Downloads: when the organisation allows exports, it creates a short-lived CSV download link for a dataset, which expires after 15 minutes.

Changes, only if the user ticks "Let it make changes for me" on the consent page: run a Deskless task, start a mission, create or change a task schedule, add and update form entries, confirm or dismiss what Signals watches, mute or unmute a watch, rescan a room's Signals, and mark Deskless outputs as read. Runs and missions use the organisation's AI credits. View-only users can only add form entries, mute signals for themselves and mark outputs as read.

The server never deletes anything. Data is sent to Claude only in answer to the user's requests: up to 500 aggregated or 50 raw rows per request. Users can disconnect at any time.

## Access and data

- On the consent page you choose whether Claude may make changes for you. Without that, it can only read, plus create short-lived dataset download links in Claude Code.
- Claude only reaches the workspaces, data rooms, datasets, dashboards and agents your IVP.ai account can already reach, and can only do what your role and plan allow in IVP.ai. View-only users can add form entries, mute signals for themselves and mark outputs as read, as in IVP.ai, but can't run tasks or change anything else.
- Changes it can make: run Deskless tasks, start missions, change task schedules, add and update form entries, confirm, dismiss, mute or rescan Signals, and mark Deskless outputs as read. It never deletes anything. Runs and missions use your organisation's AI credits.
- Data is sent from IVP.ai to Claude only in answer to your requests: query results (up to 500 aggregated rows or 50 raw rows per request), dashboard values, Signals, agent run summaries and document passages. Dataset downloads are short-lived links that expire after 15 minutes.
- Your IVP.ai plan must include the ChatGPT and Claude connection.
- You can disconnect at any time from Claude's connector settings.

## Install

In Claude Code:

```
/plugin marketplace add IVP-ai/ivp-ai-claude-plugin
/plugin install ivp-ai-data-explorer@ivp-ai-data-explorer
```

Then run `/mcp`, choose `ivp` and sign in.

## Links

- Documentation: https://ivp.ai/claude
- Privacy policy: https://ivp.ai/privacy
- Terms: https://ivp.ai/terms
- Support: https://ivp.ai/contact

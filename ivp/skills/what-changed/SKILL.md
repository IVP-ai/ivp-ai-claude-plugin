---
name: what-changed
description: "Find out what changed in the user's IVP.ai numbers and why: unusual movements flagged by Signals, period-on-period changes and the segments behind them. With the user's permission it can also confirm, dismiss or mute what Signals watches and start a mission to look into a change. Use when the user asks what changed, why a number moved, whether anything unusual happened or what to look at."
---

Use when the user asks "what changed?", "why did revenue drop?", "anything unusual this week?".

1. **If the user named a number:** find its dataset (`list_datasets`, `describe_dataset`), then run `explain_change` for the period they mean (default: latest complete period against the one before). Lead with the size of the change, then the two or three segments that explain most of it, with their share of the change.
2. **If they didn't:** start from Signals. `list_data_rooms`, then `list_signals` for the relevant room. Summarise the recent signals in plain words (what moved, by how much, against what's usual) and, for the biggest ones, use `explain_change` or the drivers already listed with the signal.
3. **Check the data before blaming the business.** If a change is sudden, check `check_data_freshness`: a late or partial refresh often looks like a drop.
4. **Offer next steps,** don't take them: the user can confirm or dismiss a watch (`update_signal_watch`), mute one for themselves (`mute_signal_watch`), or start a mission to dig deeper (`start_mission`, when Deskless is on). Ask before any of these.

Only report numbers the tools returned. Say what period and comparison each figure uses.

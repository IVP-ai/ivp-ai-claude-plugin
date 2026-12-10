---
name: log-to-form
description: "Add or update entries in the user's IVP ai forms (datasets people fill in) from the conversation: meeting notes, emails, call summaries or lists. Use when the user asks to log, record, add or update something in an IVP ai form, tracker or dataset."
---

Use when the user asks to record something in IVP ai ("log this call in the CRM tracker", "add these five leads", "mark the Acme deal as won").

1. **Find the form.** `list_forms` (with `search`) and pick the one the user means. Read its fields: names, types, which are required, allowed options and which field is "No duplicates".
2. **Map the information to the fields.** Use the exact option values for select fields and ISO dates (YYYY-MM-DD). Don't invent values for required fields: ask the user for anything missing.
3. **Confirm before writing.** Show the user the entries as a short table and ask them to confirm.
4. **Write.** New rows: `add_form_entries` (up to 100 at a time). Changes: `update_form_entries`, by entry `id` or with `match_on` set to the form's "No duplicates" field. Both are all or none: if some entries fail, nothing is saved and the failures are listed by position, so fix those and try again.
5. **Report** what was added or changed. Entries show in IVP ai as added from ChatGPT or Claude, and any pipelines that use the form refresh automatically.

These tools never delete entries. If they're missing, the connection was made read-only: the user can reconnect and allow changes.

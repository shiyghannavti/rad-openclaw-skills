---
name: rad-schedule
description: Get the exec's upcoming calendar for the next N days (read-only). Use when the exec asks what's on their schedule, to prep for the day/week, or before proposing a new meeting time (to avoid conflicts).
---

# Read the upcoming calendar

Read-only view of the exec's upcoming events (via n8n → Google Calendar). Use it to brief
the exec or to check for conflicts **before** proposing a `calendar_create` with `rad-propose`.

```bash
curl -sS --retry 2 --retry-connrefused --connect-timeout 20 -X POST "$RAD_N8N_WEBHOOK_BASE/calendar-brief" \
  -H "X-Webhook-Token: $WEBHOOK_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "days": 7 }'
```

- `days` is how far ahead to look (default to 1 for "today", 7 for "this week").
- Returns the upcoming events. Summarize them clearly (time, title, attendees).
- To actually book or change a meeting, you must **propose** it with `rad-propose`
  (`calendar_create` / `calendar_update`) — you cannot write to the calendar directly.

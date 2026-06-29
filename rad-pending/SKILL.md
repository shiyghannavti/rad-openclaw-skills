---
name: rad-pending
description: List the actions awaiting the exec's approval (or recently executed). Read-only — no side effects. Use when the exec asks "what's pending?", "what am I approving?", "what did you do?", or before proposing to avoid duplicates.
---

# Read the action queue

This is a **read-only** view of the approval queue. Use it to tell the exec what is
waiting on them, or to review recent activity. It never changes anything.

```bash
curl -sS --retry 2 --retry-connrefused --connect-timeout 20 -X POST "$RAD_N8N_WEBHOOK_BASE/agent-context" \
  -H "X-Webhook-Token: $WEBHOOK_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "status": "Pending Approval" }'
```

Returns `{ "count": N, "actions": [ { "action_id", "type", "summary", "status", "channel", "proposed_at" }, ... ] }`.

- Default `status` is `Pending Approval` (what the exec needs to act on).
- Other valid `status` values to review activity: `Approved`, `Executing`, `Executed`,
  `Rejected`, `Failed`.
- Read back the `summary` and `action_id` for each item. When the exec says "approve the
  first one" / "approve the email to Jane", map their words to the right `action_id` and
  relay it with the **`rad-decide`** skill.

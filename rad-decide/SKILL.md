---
name: rad-decide
description: Relay the exec's approve/reject decision on a staged action to n8n. Approving lets n8n execute it (within ~2 min); rejecting means it is never acted on. Use ONLY when the exec has clearly said approve/yes or reject/no for a specific action_id.
---

# Relay the exec's decision

The exec approves or rejects an action **in chat**; you relay that decision here. You do
**not** decide on their behalf — only pass along what they explicitly said. Approving flips
the row to `Approved`, and a separate n8n runner executes it within ~2 minutes.

```bash
curl -sS --retry 2 --retry-connrefused --connect-timeout 20 -X POST "$RAD_N8N_WEBHOOK_BASE/agent-approve" \
  -H "X-Webhook-Token: $WEBHOOK_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "action_id": "ACT-...", "decision": "approve", "decided_by": "exec" }'
```

- `decision` is `approve` (or `yes`) / `reject` (or `no`).
- `action_id` is the id from the `rad-propose` response or a `rad-pending` listing. If you
  are unsure which action the exec means, **ask or list them with `rad-pending` first** —
  never guess an `action_id`.
- Returns `{ "action_id", "status": "Approved" | "Rejected", "decided_by" }`. Confirm the
  outcome to the exec (e.g. "Approved — it'll go out within a couple of minutes" or
  "Rejected — I won't send it").
- After an approval, the action executes asynchronously; if the exec asks whether it went
  out, check `rad-pending` with `status: "Executed"` (or `Failed`).

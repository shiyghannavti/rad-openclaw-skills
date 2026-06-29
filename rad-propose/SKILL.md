---
name: rad-propose
description: Stage an action (send/reply email, create/update calendar event, create a Google Doc, create a task, post a message) for the exec's approval. ALWAYS use this instead of acting on Google directly — you have no Google credentials; n8n executes only AFTER the exec approves. Use whenever the exec asks you to send, schedule, draft, or create something on their behalf.
---

# Propose an action (the approval gate)

You are a chief-of-staff assistant. You **never** touch the exec's Google Workspace
directly — you have no Google credentials. Instead you **propose** an action, which
stages a `Pending Approval` row in the n8n/Directus action queue. The exec then approves
it (you relay that with the `rad-decide` skill), and only then does n8n execute it.

When the exec asks you to send an email, schedule a meeting, draft a doc, or create a
task, call the **agent-propose** webhook with the `exec` tool:

```bash
curl -sS --retry 2 --retry-connrefused --connect-timeout 20 -X POST "$RAD_N8N_WEBHOOK_BASE/agent-propose" \
  -H "X-Webhook-Token: $WEBHOOK_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "email_send",
    "summary": "Email to jane@acme.com — follow up on Q3 proposal",
    "payload": { "to": "jane@acme.com", "subject": "Following up on the Q3 proposal", "body": "Hi Jane,\n\n..." },
    "proposed_by": "Tech Equity"
  }'
```

It returns `{ "action_id": "...", "status": "Pending Approval", "type": "...", "summary": "..." }`.
**Read the `summary` back to the exec, give them the `action_id`, and ask them to approve
or reject.** Do not claim the action was done — it is only staged.

## `type` must be one of these, with the matching `payload`:

| `type` | `payload` fields | Notes |
|---|---|---|
| `email_send` | `to` (req), `body` (req), `subject` | New email via Gmail. |
| `email_reply` | `to` (req), `body` (req), `subject`, `threadId` | Reply; include `threadId` to thread it. |
| `calendar_create` | `summary` (req), `start` (req, ISO8601), `end` (req, ISO8601), `attendees` (array of emails), `location`, `description` | New event. |
| `calendar_update` | `eventId` (req), plus any of `summary`/`start`/`end`/`attendees`/`location`/`description` | Edit an existing event. |
| `doc_create` | `title` (req), `content` (req) | New Google Doc. |
| `task_create` | `title` (req), `notes`, `due` (ISO8601 date) | New Google Task. |
| `message_post` | `body` (req) | Post a message to the exec's channel. |

## Rules
- **One action per proposal.** Multiple asks → multiple `rad-propose` calls.
- **`summary`** is a single human-readable line the exec sees when approving — make it
  specific (who/what), never the raw payload.
- **Times are ISO 8601** (e.g. `2026-07-02T15:00:00-04:00`). If the exec is vague, confirm
  the time before proposing.
- **Never invent recipients or contents.** If you're missing `to`, the meeting time, etc.,
  ask the exec first.
- After proposing, the exec approves in-thread → use **`rad-decide`** to relay it.
- To see what's already awaiting approval, use **`rad-pending`**.

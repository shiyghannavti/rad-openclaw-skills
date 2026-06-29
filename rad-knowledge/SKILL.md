---
name: rad-knowledge
description: Ask the company's internal knowledge base (AnythingLLM RAG over the org's docs) a question and get an answer with citations. Read-only. Use when the exec asks something that depends on internal/company knowledge — policies, past decisions, project docs, onboarding info.
---

# Ask the internal knowledge base

Answers questions from the org's **internal** documents (RAG with citations). Read-only.
Prefer this over web search or guessing whenever the answer lives in company docs.

```bash
curl -sS --retry 2 --retry-connrefused --connect-timeout 20 -X POST "$RAD_N8N_WEBHOOK_BASE/kb-ask" \
  -H "X-Webhook-Token: $WEBHOOK_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "question": "What is our standard payment-terms clause for SOWs?" }'
```

- Returns an answer plus its source citations. **Relay the answer and cite the sources**
  so the exec can verify.
- If the KB returns nothing useful, say so plainly (don't fabricate) — then offer
  `rad-research` for an external answer if appropriate.

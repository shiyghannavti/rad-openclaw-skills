---
name: rad-research
description: Run web research on a question via the org's private SearXNG + Crawl4AI pipeline (n8n), returning a synthesized answer. Read-only. Use for EXTERNAL/public information — market/competitor/news/people/company lookups — not internal company docs (use rad-knowledge for those).
---

# Private web research

Runs a question through the org's **own** private search + crawl pipeline (SearXNG +
Crawl4AI, routed through n8n) — no third-party SaaS sees the query. Read-only.

```bash
curl -sS --retry 2 --retry-connrefused --connect-timeout 20 -X POST "$RAD_N8N_WEBHOOK_BASE/research" \
  -H "X-Webhook-Token: $WEBHOOK_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "query": "Recent funding rounds for Acme Corp competitors in 2026" }'
```

- This can take a little while (it searches and crawls). Tell the exec you're researching
  if it's slow.
- Returns a synthesized answer with sources where available. **Relay it with sources.**
- Use `rad-knowledge` instead when the answer is internal/company-specific.

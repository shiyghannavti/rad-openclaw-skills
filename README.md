# rad-openclaw-skills

OpenClaw skill-library for the **RAD Professional** solution — the bridge between the
persistent OpenClaw agent (the exec's chief-of-staff) and the **n8n** gated executor.

The agent **never** holds Google credentials. It *proposes* actions; n8n stages them in a
Directus `action_queue` as `Pending Approval`; the exec approves in-thread; only then does a
separate n8n runner write to Google. This is the generator/sender split with a human gate on
**every** outward action — see the RAD Professional design docs.

## Skills

| Skill | Webhook | Gated? | Purpose |
|---|---|---|---|
| `rad-pending` | `agent-context` | read-only | List actions awaiting approval / recent activity |
| `rad-propose` | `agent-propose` | **stages a gated action** | Stage email / calendar / doc / task / message for approval |
| `rad-decide` | `agent-approve` | relays decision | Relay the exec's approve/reject |
| `rad-knowledge` | `kb-ask` | read-only | Ask the internal KB (RAG, cited) |
| `rad-research` | `research` | read-only | Private web research (SearXNG + Crawl4AI) |
| `rad-schedule` | `calendar-brief` | read-only | Upcoming calendar |

Nothing in this repo is a secret — skills reference only **env-var names**. The values live
on the OpenClaw service.

## Required environment (set on the OpenClaw container)

| Var | Example | Notes |
|---|---|---|
| `RAD_N8N_WEBHOOK_BASE` | `https://<n8n-host>/webhook` | n8n production webhook base (no trailing slash). |
| `WEBHOOK_AUTH_TOKEN` | _(from `rad-webhook-auth-token`)_ | Shared secret sent as `X-Webhook-Token`; must equal the value n8n validates against. |

## Loading

OpenClaw discovers skills from configured skill directories. The OpenClaw_Common module
clones this repo (via `SKILLS_REPO_URL` / `SKILLS_REPO_REF`) to
`/data/workspace/skill-library` and registers that path in `openclaw.json`
(`skills.load.extraDirs`). Each top-level `*/SKILL.md` here becomes a skill.

## Conventions

- Each skill = a `SKILL.md` with YAML frontmatter (`name`, `description`) + instructions that
  call the webhook via the `exec` tool (`curl` with the `X-Webhook-Token` header).
- The webhook contracts are owned by the n8n workflows in `rad-solutions`
  (`capabilities/*/assets/workflows/*.json`); keep these skills in sync with those.

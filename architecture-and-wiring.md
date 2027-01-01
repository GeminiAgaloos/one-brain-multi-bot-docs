# Architecture, Wiring & Spend Controls

**Breadcrumb:** [Home (Index)](./index.md) > **Architecture & Wiring**  
**Navigation:** [Home (Index)](./index.md) | **Architecture & Wiring** | [Martin Ebongue Forensics](./martin-ebongue-forensics.md) | [5-Bot Starter Blueprint](./starter-cashflow-blueprint.md) | [2027 Expansion Playbooks](./2027-expansion-playbooks.md) | [Sources](./sources.md)

*Version: `v1.1.0` | Updated: `2026-12-31 23:31:00 EST (America/Detroit)`*

A production **One Brain + Multi-Bot** system does not run 100+ autonomous reasoning loops simultaneously. Instead, **80–90% of bots are deterministic Level-2 pipelines** (cron jobs, webhooks, API glue, and single-shot LLM calls) and only **10–20% are Level-3/4 agentic specialists**, all coordinated by one shared state database and guarded by fail-closed spend ceilings.

## 1. Four-Layer "One Brain" Topology

```mermaid
flowchart TB
    subgraph L1["Layer 1: Shared Brain (Single Source of Truth)"]
        DB["Supabase / Postgres (Runs, Leads, Dedup Keys, Spend)"]
        GS["Google Sheets (Config, FAQs, Brand Rules)"]
        MD["AGENTS.md / SOUL.md (Policies & Prompts)"]
    end

    subgraph L2["Layer 2: Deterministic Backbone (80-90% of Bots)"]
        N8N["Self-Hosted n8n / n8n Cloud (Cron, Webhooks, API Glue)"]
        ERR["Global Error Trigger + Redis Circuit Breaker -> DLQ"]
    end

    subgraph L3["Layer 3: Agentic Execution & Spend Gateway (10-20% of Bots)"]
        GW["LiteLLM Proxy (Postgres) / OpenRouter (Virtual Keys + Hard Caps)"]
        AG["Claude Code / Nous Hermes / Antigravity Auto Mode / DeepSeek DSH"]
    end

    subgraph L4["Layer 4: Distribution, Payments & Telemetry"]
        DIST["Blotato / Resend / Twilio / Stripe"]
        DASH["Fortress-Style Cockpit (Next.js: Made, Posted, Stuck, ROI)"]
    end

    L1 <--> N8N
    N8N --> ERR
    N8N --> GW
    AG --> GW
    GW --> DIST
    N8N --> DIST
    DB --> DASH
```

*Optional Stack Upgrade:* Attach a lightweight **Trace-Logger Bot** ("Ross Cloud" pattern) that archives daily agent conversations and coding traces to local Postgres or NAS and scrubs them with a local LLM to compound proprietary eval and fine-tuning datasets. See [2027 Expansion Playbooks](./2027-expansion-playbooks.md).

## 2. Harness Selection Matrix

| Harness | Best Role in Multi-Bot Stack | Memory / Config | Triggering | Caveats |
| :--- | :--- | :--- | :--- | :--- |
| **n8n (Self-Hosted)** | Core deterministic backbone (80–90% of workflows) | System prompt, `Max Iterations`, `Error Trigger` | Cron, Webhooks, Redis queue | Fair-code Sustainable Use License; weak for open-ended reasoning |
| **Claude Code** | Repo/dashboard engineering & headless CI scripts | `CLAUDE.md`, `.claude/skills`, `settings.json` | `claude -p`, Routines, Slack/TG | Tied to Claude models & per-user cloud routines |
| **Nous Hermes** | Always-on operations orchestrator & multi-workstream | `SOUL.md`, `AGENTS.md`, `config.yaml`, SQLite | Built-in gateway cron & hooks | Profiles != OS sandbox; steeper setup than n8n |
| **Antigravity Auto Mode** | Supervised agent execution with DeepMind oversight watcher | Project rules + command/link security policy | CLI (`agy`) & mobile companion | Early rollout (99% pass-through claimed); no standalone watcher |
| **DeepSeek Harness (`dsh`)** | Composable open-source plugin runtime | Cordis plugin tree + YAML profiles | Built-in scheduled automation | Developer preview; rapid breaking changes |
| **OpenClaw** | Chat-driven personal daemon | `AGENTS.md`, `SOUL.md`, `MEMORY.md` | Gateway heartbeat + cron | **Sandboxing OFF by default** (high blast radius if unhardened) |

## 3. Mandatory 5-Layer Spend Controls & Kill Switches

1. **Per-Department Virtual Keys:** Route 100% of LLM calls through [LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/budgets) (**MUST attach Postgres** so budgets fail closed, returning `503` if the database is unreachable) or [OpenRouter](https://openrouter.ai/docs/guides/best-practices/capping-shared-agent-keys) with `include_byok_in_budgets: true` so BYOK keys cannot bypass workspace caps.
2. **Provider Hard Ceilings:** Set hard monthly spend caps directly in OpenAI, Anthropic, GCP/Vertex, DeepSeek, fal, and Railway billing dashboards.
3. **Token-Cliff Protection:** Cap `Claude Haiku 5.5` prompts strictly at `<=100,000` tokens (crossing 100K jumps pricing `5x` from `$0.10/$0.50` to `$0.50/$2.50` per 1M tokens). Pin dated model IDs via LiteLLM aliases.
4. **Loop & Retry Guards:** Leave n8n's Global Error Handler's own `Error Workflow` blank (prevents infinite OOM self-triggering). Trip a Redis circuit breaker at `>50` errors per 5 minutes to a Dead-Letter Queue (DLQ) and send 5-minute digest alerts instead of alert storms.
5. **Idempotency & Anti-Echo:** Insert `UNIQUE(source_id, workflow_id, platform)` into Postgres before paid API calls; stamp outbound messages with `X-Bot-Origin` and drop self-originated webhooks.

## 4. 146-Bot Scale Monthly Opex Scenarios (Dec 2026 USD)

| Scenario | Hosting/DB/Edge | Routed LLM/Search | Media/Avatar/Scrape | Email/Warmup | Total Fixed Opex |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Low (Lean/Cached)** | `$23` (Hetzner 16GB + Supabase Free) | `$35` (Luna / DS V4.1-Flash off-peak) | `$80` (Blotato Solo + ElevenLabs + fal + Apify) | `$23` (Resend + domains) | **`$161/mo`** |
| **Mid (Fortress-Scale)** | `$78` (DO 4vCPU + Supabase Pro + CF) | `$180` (Luna/Flash + Sonnet/Helium + Sonar) | `$345` (Blotato Team + ElevenLabs Pro + HeyGen Pro) | `$144` (ESP + Smartlead Pro) | **`$747/mo`** |
| **High (Heavy Video)** | `$324` (DO 8vCPU + Managed PG/Redis) | `$650` (High vol + Opus/Neon + Sonar Pro) | `$1,694` (Blotato Agency + Scale TTS + HeyGen API) | `$334` (Instantly + Ded IP) | **`$3,002/mo`** |

*Variable payment fees:* [Stripe](https://stripe.com/pricing) `2.9% + $0.30` domestic (`+0.7%` for Stripe Billing; `$15` dispute fee; original processing fees are non-refundable on refunds).

---

**Navigation:** [<- Home (Index)](./index.md) | **Architecture & Wiring** | [Martin Ebongue Forensics ->](./martin-ebongue-forensics.md) | [5-Bot Starter Blueprint](./starter-cashflow-blueprint.md) | [2027 Expansion Playbooks](./2027-expansion-playbooks.md) | [404 Page](./404.md)

# Martin Ebongue & Skills Black Magic Forensics

**Breadcrumb:** [Home (Index)](./index.md) > **Martin Ebongue Forensics**  
**Navigation:** [Home (Index)](./index.md) | [Architecture & Wiring](./architecture-and-wiring.md) | **Martin Ebongue Forensics** | [5-Bot Starter Blueprint](./starter-cashflow-blueprint.md) | [2027 Expansion Playbooks](./2027-expansion-playbooks.md) | [Sources](./sources.md)

*Version: `v1.1.0` | Updated: `2026-12-31 23:31:00 EST (America/Detroit)`*

Forensic teardown of Martin Ebongue's *"One brain. 146 bots."* / *Fortress Network* system, [martinebongue.com](https://martinebongue.com), and [skillsblackmagic.com](https://skillsblackmagic.com/), anchored on the Dec 29, 2026 video [NEW Google DeepMind Agent Security (Do This Instead) — The AI Detective](https://www.youtube.com/watch?v=vlr_Y661GSE) (explicitly labeled *"presented by an AI clone of Martin Ebongue"*).

## 1. Exact Bot Count & Telemetry Audit

The dashboard header claims **"One brain. 146 bots. 12 departments."** Direct tally from the dashboard views:

| # | Department | Displayed Count | Category / Notes |
| :--- | :--- | :--- | :--- |
| 1 | Sales | 20 bots | Qualification, follow-up, proposals |
| 2 | Deals | 23 bots | Affiliate, brand deals, launch offers |
| 3 | Marketing | 24 bots | Insights (4), Creation (10), Repurposing (3), Distribution (4), Sponsor/Approval/Booker (3) |
| 4 | Media studio | 6 channels | Multi-channel content lines (not labeled "bots") |
| 5 | Intelligence | 18 bots | Scrapers, outlier finders, comment/review miners |
| 6 | Growth funnel | 1 bot | Core funnel routing |
| 7 | Self-repair | 4 bots | Health checks, error alerts |
| 8 | Operations | 17 bots | Onboarding, backups, unsubscribes, internal pings |
| 9 | Customer | 14 bots | Welcomes, rewards, renewal/churn win-backs |
| 10 | Back office | 18 bots | Payment logging, receipts, accounting prep |
| 11 | Ads | 2 bots | Ad-account audit & competitor CPC tracking |
| 12 | SEO | 4 bots | Silent SEO layer, metadata, WordPress tagging |
| **Total** | **12 Departments** | **145 labeled bots + 6 channels (151 nodes)** | Bottom-left widget: `18/21 ROUTINES ON · 5 RUNS LAST 7 DAYS` |

### Is the Dashboard Real?

**Verdict: Real custom operational telemetry overlaid with stylized marketing graphics.**

- **Evidence it is real:** `All About Space` shows an active production outage (`0 made · 0 posted · NO SERVICE · LAST POST 23 DAYS AGO`); `AI News` shows realistic API failures (`11 stuck`: 1 YouTube, 4 Instagram, 6 TikTok; `0` stuck on Telegram/X); `Traffic in` reveals a realistic cold-traffic conversion rate (`36,000` visitors -> `33,400` landing pages -> `670` clickers [2%] -> `415` checkout [62%] -> `158` members [38%], or **0.44% overall**), including `8%` from MLGS (My Lead Gen Secret) cold email traffic.
- **Evidence it is NOT 146 autonomous LLM agents:** The `18/21 routines on` and `5 runs last 7 days` counter plus the featured 6-step workflow (`Email arrives -> OpenAI relevance -> Google Sheets lookup -> Perplexity research -> OpenAI writer -> Blotato`) prove that the vast majority of "bots" are **deterministic n8n/webhook automations calling single-shot LLM/API nodes**, now being tested with Google Antigravity Auto Mode + DeepMind Agent Security oversight to collapse 6 steps into 3 with HITL approval.

## 2. Corporate Entity & Claims Audit

- **Disclosed Entity:** `Martin Ebongue Consulting`; no LLC, Ltd, or OÜ registration number or physical mailing address is published on indexed legal pages.
- **Boilerplate Legal Red Flag:** [Terms and Conditions](https://martinebongue.com/terms-conditions/) (Oct 2023) and [Privacy and Cookie Policy](https://martinebongue.com/privacy-cookie-policy/) (May 2018) contain unedited 2018 **Cyprus** legal boilerplate (*"services featured on this website are only available within Cyprus"* and raw template bracket `[If you do not use cookies, delete this clause]`).
- **Registry Search:** Zero indexed matches for `Martin Ebongue Consulting` in Estonia, France, Cyprus, UK Companies House, Dubai, or OpenCorporates.
- **Background:** Independently corroborated France-to-Bali lifestyle move (2021 interview) and [Feedspace Case Study](https://www.feedspace.io/case-studies/martinebongue/) (`CEO at BuyerReveal`). Claims "zero employees" while marketing *"My team sets up and runs..."* and referencing a VA (reconcilable only as contractors).

## 3. Complete Product & Pricing Ladder

| Tier | Offer | Price | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 0** | Free Book / `30dayprofits` | Free | `[CONFIRMED - Official]` | Email autoresponder lead magnet |
| **Tier 0/1** | Group Coaching Switch Calculator | `$1` one-time | `[CONFIRMED - Official]` | Low-friction tripwire |
| **Tier 1** | [Skills Black Magic](https://skillsblackmagic.com/) | **`$9/mo`** | `[CONFIRMED - Official]` | 512 curated Claude/AI "business-in-a-box" skills + monthly masterclass; Stripe billing, 30-second self-serve cancel; explicit "no income promise" FAQ |
| **Tier 1** | [Get Featured by AI](https://getfeaturedbyai.com/) | `$29` one-time | `[CONFIRMED - Official]` | Automated AI-visibility audit |
| **Tier 2** | Traffic Automation Avalanche | `$297` one-time | `[CONFIRMED - Official]` | Organic traffic course/system |
| **Tier 2** | [Automations Made Easy (AME)](https://martinebongue.com/automations-made-easy/) | `€497` one-time | `[CONFIRMED - Official]` | Lifetime access + templates; software costs extra |
| **Tier 3/4** | Done For You Traffic | Unlisted | `[ESTIMATED: >€497]` | 48-hour team-built traffic engine |
| **Tier 4** | Inner Circle Mastermind | Unlisted | `[ESTIMATED: High-ticket]` | Recurring mastermind in site nav |

## 4. Estimated Spend vs. Returns & 30-Day Community Signals

- **Estimated Monthly Stack Cost:** Self-disclosed `$180/mo` for core top-10 tools (self-hosted n8n `$12`, Blotato Starter `$29`, Tally free, basic APIs). Realistic full 146-bot fleet with daily AI video/voice clones, Perplexity, and cold email warmup sits between **$161/mo (Lean)** and **$747/mo (Fortress-Scale Mid)**.
- **Funnel Proof vs. Claimed Scale:** `158` new members/30 days at `$9/mo` = **`$1,422/mo` new gross MRR** (~`2x` to `8x` monthly opex from front-end SBM alone, before churn and higher-ticket upsells). Claimed `2,000+` daily readers and `1,000+` AME students remain unaudited.

### 30-Day Community Coverage Matrix (Run 1 Baseline: `2026-12-01` to `2026-12-31`)

| Platform | Collection Tier | Status | Key Signal |
| :--- | :--- | :--- | :--- |
| **YouTube** | T1 Native + T4 Web | `ok` | Active Dec 2026 AI-clone videos; no independent review videos |
| **Reddit** | T4 Web Search | `no-results` | Zero buyer reviews or threads for Martin Ebongue / SBM / AME |
| **Trustpilot** | T4 Web Search | `no-results` | No brand profile; only Martin's own 5-star review of Feedspace (Jun 2026) |
| **Hacker News** | T4 Web Search | `no-results` | Zero mentions |
| **X / LinkedIn** | T4 Web Search | `no-results` | No indexed discussions or reviews |
| **Web / Substack** | T4 Web Search | `ok` | 4.4K+ Substack subs; active RoboNuggets mention (Dec 29, 2026); Feedspace case study |

---

**Navigation:** [<- Architecture & Wiring](./architecture-and-wiring.md) | [Home (Index)](./index.md) | **Martin Ebongue Forensics** | [5-Bot Starter Blueprint ->](./starter-cashflow-blueprint.md) | [2027 Expansion Playbooks](./2027-expansion-playbooks.md) | [404 Page](./404.md)

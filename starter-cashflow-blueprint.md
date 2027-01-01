# Lean 5-Bot Starter Cashflow Blueprint (US / Michigan)

**Breadcrumb:** [Home (Index)](./index.md) > **5-Bot Starter Blueprint**  
**Navigation:** [Home (Index)](./index.md) | [Architecture & Wiring](./architecture-and-wiring.md) | [Martin Ebongue Forensics](./martin-ebongue-forensics.md) | **5-Bot Starter Blueprint** | [2027 Expansion Playbooks](./2027-expansion-playbooks.md) | [Sources](./sources.md)

*Version: `v1.1.0` | Updated: `2026-12-31 23:31:00 EST (America/Detroit)`*

For solo operators starting without a pre-existing audience, launching a 146-bot faceless media network is the slowest path to cashflow (`0.44%` cold funnel conversion). Start with **5 revenue-critical bots** solving urgent local SMB pain points, then expand once cashflow covers infrastructure and runway.

## 1. Ranked Comparison of 5 Starter Cashflow Paths

| Rank | Path | Typical Pricing | Monthly Opex | Time to Cash | Risk Profile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **#1 (Winner)** | **Path C: Productized Micro-Automation Setup for SMBs** | `$750` setup + `$125/mo` care | `$20–$35/mo` Bootstrap | `7–21` days | Low–Med (missed-call triage, review routing, invoice recovery, AI-Agent Readiness audits) |
| **#2** | **Path A: Local SMB Ad/SEO/GBP Audit + Care Retainer** | `$300–$500/mo` | `$20–$45/mo` | `14–30` days | Med (Month 2–3 churn risk if perceived as "AI PDFs") |
| **#3** | **Path B: B2B Trigger-Based Micro-Lead-Gen** | `$500–$1,250/mo` | `$65–$120+/mo` | `21–45` days | High (domain warmup gate + spam/deliverability ban risk) |
| **#4** | **Path E: Digital Skill / Template Micro-Subscription** | `$9–$29/mo` | `$0–$30/mo` | `30–90` days | Med (needs 110–250 subs; Lemon Squeezy sunset Mar 31, 2027) |
| **#5** | **Path D: Niche Automated Newsletter + Media Network** | Sponsors / low-ticket | `$0–$88/mo` | `60–180+` days | High (slowest cashflow; platform/algorithm risk; `0.44%` cold conversion) |

## 2. #1 Path C — The 5 Revenue-Critical Starter Bots

1. **Bot #1 — Intake & Missed-Call Triage:** Deterministic Twilio/webhook workflow that texts back missed calls within 60 seconds, qualifies job urgency, and logs leads to Supabase/Sheets.
2. **Bot #2 — Review Collection & Reputation Router:** Triggers post-service review requests; routes `4–5` star feedback to Google Reviews and `1–3` star feedback privately to the business owner for recovery.
3. **Bot #3 — Failed-Payment / Invoice Recovery:** Watches Stripe/QuickBooks for failed charges or overdue invoices and sends polite, staged reminders with one-click payment links.
4. **Bot #4 — Prospect Audit & Proposal Prep (Enhanced with AI-Agent Readiness):** Runs Perplexity research plus an automated **AI-Agent Readiness Audit** (testing whether AI shopping/booking agents can read offers, FAQs, and live booking flows on the prospect's site) and drafts a tailored proposal for human review.
5. **Bot #5 — Self-Repair & Weekly ROI Digest:** Monitors workflow heartbeats, catches errors via Redis circuit breaker, and emails each client a weekly summary of leads captured, reviews won, and invoices recovered.

### Mandatory 4 Human-in-the-Loop (HITL) Gates

- **Outbound Proposals:** Human reviews and approves every cold/warm proposal drafted by Bot #4.
- **Negative Review Replies (`<=3` stars):** Never auto-reply to angry customers; route to the owner.
- **Day-7 Overdue Escalations:** Human approves any collections-tone escalation after polite reminders.
- **Circuit-Breaker Pauses (`3` consecutive failures):** Pause the failing workflow and alert the operator.

## 3. Starter Monthly Budgets (Bootstrap vs. Growth)

| Cost Bucket | Bootstrap (`$20.02/mo`) | Growth (`$102.86/mo`) |
| :--- | :--- | :--- |
| **Domains** | `$0.93` (1 Cloudflare `.com`) | `$1.86` (2 domains) |
| **Workflow Runtime** | `$7.09` ([Hetzner](https://www.hetzner.com/cloud/cost-optimized/) `CX23` + self-hosted n8n) | `$24.00` (n8n Cloud Starter) |
| **Shared Brain DB** | `$0.00` ([Supabase](https://supabase.com/pricing) Free) | `$25.00` (Supabase Pro) |
| **Email & Workspace** | `$7.00` (Google Workspace Starter) | `$14.00` (2 Workspace seats) |
| **LLM & Search APIs** | `$5.00` (GPT-6 Luna / Flash-Lite hard cap) | `$15.00` (LLM + [Perplexity](https://docs.perplexity.ai/docs/getting-started/pricing) Search API) |
| **Transactional Email** | `$0.00` (Resend Free) | `$20.00` (Resend Pro) |
| **SMS / Voice** | `$0.00` (Client-paid [Twilio A2P 10DLC](https://help.twilio.com/articles/1260803965530-What-pricing-and-fees-are-associated-with-the-A2P-10DLC-service-)) | `$3.00` (Test Twilio / 10DLC) |
| **Total Fixed Opex** | **`$20.02/mo`** | **`$102.86/mo`** |

## 4. Break-Even & US / Michigan Tax Math

- **Net Payouts After [Stripe](https://stripe.com/pricing) (`2.9% + $0.30`):** `$727.95` per `$750` setup; `$121.08` per `$125/mo` care retainer.
- **Payback Speed:** **1 setup covers 36 months of Bootstrap opex** (or **7 months of Growth opex**).
- **Effective Self-Employment + Michigan Flat Tax:** [IRS Self-Employment Tax](https://www.irs.gov/businesses/small-businesses-self-employed/self-employment-tax-social-security-and-medicare-taxes) (`15.3%` on `92.35%` of net profit = **`14.13%` effective**) + Michigan flat income tax (`4.25%` after 50% SE deduction = **`3.95%` effective**) = **`18.08%` combined** before federal income tax (`81.92%` keep before federal income tax; reserve **`25–30%`** of net payouts for quarterly estimates).
- **Sample Milestone (`$3,000/mo` gross = `2` setups + `12` care clients):** Yields **`$2,358/mo` (Bootstrap)** or **`$2,298/mo` (Growth)** after Stripe, opex, SE tax, and Michigan flat tax.

---

**Navigation:** [<- Martin Ebongue Forensics](./martin-ebongue-forensics.md) | [Home (Index)](./index.md) | **5-Bot Starter Blueprint** | [2027 Expansion Playbooks ->](./2027-expansion-playbooks.md) | [Sources](./sources.md) | [404 Page](./404.md)

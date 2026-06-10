---
marp: true
theme: default
paginate: true
size: 16:9
header: "Enterprise Infrastructure in the AI Era"
footer: "Tech Corner · 2026"
style: |
  section {
    background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
    color: #f1f5f9;
    font-family: "Inter", "Segoe UI", sans-serif;
  }
  h1, h2, h3 { color: #38bdf8; }
  strong { color: #facc15; }
  blockquote {
    border-left: 4px solid #38bdf8;
    color: #e2e8f0;
    background: rgba(56,189,248,0.08);
    padding: 0.6em 1em;
  }
  table {
    color: #f1f5f9;
    background: #0b1220;
    border-collapse: collapse;
    width: 100%;
  }
  th {
    background: #1e3a5f;
    color: #f8fafc;
    border: 1px solid #334155;
    padding: 0.55em 0.9em;
    text-align: left;
  }
  td {
    background: #111c30;
    color: #e2e8f0;
    border: 1px solid #334155;
    padding: 0.5em 0.9em;
  }
  tr:nth-child(even) td { background: #0b1424; }
  a { color: #7dd3fc; text-decoration: underline; }
  a:hover { color: #facc15; }
  code { color: #fbbf24; }
  .nest { text-align: center; }
  .layer {
    border-radius: 14px;
    padding: 0.55em 0.9em 0.7em;
    margin: 0.45em auto 0;
    border: 1px solid rgba(255,255,255,0.18);
    font-weight: 700;
    line-height: 1.25;
  }
  .layer small {
    display: block;
    font-weight: 400;
    font-size: 0.6em;
    opacity: 0.9;
    margin-top: 0.15em;
  }
  .ai    { background: #0b2545; color: #cfe8ff; }
  .ml    { background: #13315c; color: #d7ecff; }
  .dl    { background: #1d5e7a; color: #e3f4ff; }
  .llm   { background: #2a8fae; color: #f8fdff; }
  .agent { background: #facc15; color: #0b1220; border-color: rgba(0,0,0,0.25); }
  .note {
    background: rgba(56,189,248,0.10);
    border: 1px solid #38bdf8;
    border-radius: 10px;
    padding: 0.5em 0.9em;
    font-size: 0.85em;
  }
---

<!-- _class: lead -->

# Enterprise Infrastructure in the AI Era
## From Innovation Experiment to Business Backbone

*Setia Budi · June 2026 · Tech Corner*

---

## What we will cover today

1. The Shift Toward AI-Driven Enterprise
2. Understanding AI Workload in Enterprise Environment
3. Infrastructure Readiness for AI Adoption
4. Security & Governance Consideration in AI Ecosystem
5. Operational Sustainability & Cost Optimization
6. Enterprise Infrastructure Strategy in the AI Era
7. Opportunity and Challenge

---

## First, what do we mean by "AI"?

"AI" is a broad word. In this talk, it means one specific thing:

> When we say **AI**, we mean **Large Language Models (LLMs)** — the generative AI behind tools like **ChatGPT, Claude, and Gemini**, and the **AI agents** built on top of them.

We are **not** talking about every kind of AI (like the algorithm that recommends your next video). We focus on the wave that is reshaping enterprise infrastructure **right now**.

---

## The AI family tree — from "AI" to "Agents"

<div class="nest">
<div class="ai layer">Artificial Intelligence<small>Any machine that imitates human-like thinking — a 70-year-old idea</small>
<div class="ml layer">Machine Learning<small>Systems that learn patterns from data instead of being hand-coded</small>
<div class="dl layer">Deep Learning<small>Layered "neural networks" that power image and speech recognition</small>
<div class="llm layer">Generative AI / LLMs<small>Models trained on text that generate language — <strong>this talk lives here</strong></small>
<div class="agent layer">Agentic AI<small>An LLM that can also take actions: use tools, browse, send, decide</small></div>
</div>
</div>
</div>
</div>
</div>

---

Each box sits **inside** the one before it. **Agentic AI** is the newest layer: an LLM given the ability to **act**, not just answer.

---

> *"The technology is no longer the bottleneck. Data readiness, organizational change, and governance maturity are."* — industry commentary, 2026 (see sources)

---

# 1 · The Shift Toward AI-Driven Enterprise

## AI has moved from the lab into the boardroom

- Roughly **3 in 4 large enterprises** now run AI in production.
- Enterprise AI spending is estimated in the **hundreds of billions of dollars** in 2026.
- The time to move an AI idea into production has fallen from about **a year to a matter of months**.
- In Indonesia, a large number of enterprises already use AI, and worker adoption of generative AI is **among the highest in the world** (second only to India in Asia-Pacific).

---

<div class="note">Plain English: most big companies have stopped "experimenting" and now <strong>depend</strong> on AI day to day — and Indonesia is one of the fastest adopters.</div>

---

## Real-World: A telco that turned AI into savings

**Indosat Ooredoo Hutchison (IOH)** — Indonesia's second-largest operator — embedded AI into its core network, using machine learning to forecast traffic and plan capacity.

The outcome:
- Capacity-planning accuracy rose to about **98%**.
- **Capital expenditure was cut by ~22%** in a year — even while the network kept expanding.
- The same group is also building Indonesia's sovereign LLM, **Sahabat-AI**.

---

**Takeaway for leaders:**
- AI is **not an IT project** — it is a way to **redirect money and people** to higher-value work.
- The ROI does not come from "using AI". It comes from **changing how work happens** because of AI.

---

# 2 · Understanding AI Workload in Enterprise Environment

## AI workloads behave differently from normal applications

Think of a traditional app as a **marathon runner** — steady, predictable, paced. An AI workload is an **Olympic sprinter** — short, intense bursts that demand massive power, then stop.

---

| Aspect | Traditional App | AI Workload |
|---|---|---|
| Load pattern | Steady, predictable | Bursty, very spiky |
| Compute hardware | Regular CPU | Specialized GPU |
| Cost per hour | A few cents | **10–50× higher** |
| Storage demand | Moderate | Very high, continuous |
| Power per server rack | 5–20 kW | **Up to ~120 kW** today |

<div class="note">A <strong>GPU</strong> is a specialized chip originally built for video games; it turns out to be ideal for AI. It is far more powerful — and far more expensive — than the ordinary <strong>CPU</strong> in a normal server.</div>

---

## Real-World: The "Ghost Data Center" problem

In parts of the United States, brand-new facilities are full of expensive AI hardware — but the lights are off.

- The GPUs are installed.
- The buildings are ready.
- But the **electrical transformers** that step grid power down for the building have **multi-year waiting lists**.
- Industry analysts estimate **gigawatts of AI capacity** are sitting idle worldwide, waiting for electricity.

---

**The lesson:**
Buying GPUs is the easy part. The hard part is the **power, cooling, and grid connection** that comes with them. These must be planned at the same time, not after.

---

# 3 · Infrastructure Readiness for AI Adoption

## What "AI-ready" infrastructure actually means

Three layers, all working together:

1. **Compute** — the right type of GPU (or CPU) for the job, available when needed.
2. **Network** — fast, low-delay connections between servers, storage, and users.
3. **Operations** — visibility, automation, and the ability to grow or shrink quickly.

---

## Real-World: BDx CGK4, near Jakarta

Phase 1 live since 2024 and now scaling fast (Jatiluhur, West Java):

- One of the most connected AI campuses in Southeast Asia.
- **Powered by renewable energy**, aligned with Indonesian data residency rules.
- Built for high-density AI — **up to ~120 kW per rack** with liquid cooling.
- Designed to support **local AI businesses**, not just to host foreign workloads.

**Insight:**
"Sovereign AI" does not mean building everything ourselves. Indonesia is choosing a smarter middle path: **welcome foreign capital, but keep control of the data and the rules**. This is the model local hosting and cloud providers can win with.

---

# 4 · Security & Governance Consideration in AI Ecosystem

## AI introduces risks that old security tools cannot see

Surveys consistently rank **security as the top barrier** to scaling AI in the enterprise.

New risks to be aware of:

- **Prompt injection** — hiding secret instructions in text so the AI does something it shouldn't.
- **Data leakage** — sensitive data accidentally pasted into public AI tools.
- **Shadow AI** — employees using AI tools the company doesn't know about.
- **Agent risk** — AI that *takes actions* on real systems (sending emails, approving requests, moving money).

---

## Real-World: A leak that no firewall could catch

An analyst at a financial firm pastes an internal report into a public chatbot — *"just to summarize it quickly."*

- The sensitive data leaves the company.
- No alarm goes off, because it travels over normal encrypted web traffic.
- No one knows it happened until weeks later.

---

**What good governance looks like in 2026:**
- A single **AI gateway** that every AI call passes through.
- A **registry of every AI model and agent** in use.
- Clear rules: **what data can go where**, and **what an AI is allowed to decide on its own**.
- **Audit logs** so you can prove what happened, to whom, and when.

---

# 5 · Operational Sustainability & Cost Optimization

## Why AI cost gets out of control so fast

- GPUs typically run at only **30–50% utilization** — meaning more than half of the most expensive hardware in the building sits idle.
- **Inference** (running a trained AI to answer users) now costs **more than training** the model in the first place.
- AI spend grew from about **4% to 18%** of cloud bills in roughly three years at AI-active firms.

<div class="note"><strong>Training</strong> = teaching the model once (very intense, then done). <strong>Inference</strong> = using the model, every single request, forever. That's why inference is where the money goes.</div>

---

The main reasons:
- Models that are **too big** for the actual job.
- Hardware that runs **24/7 even when there is no traffic**.
- **No clear ownership** — nobody knows which team is spending what.

---

## Real-World: A 97% cost cut, same quality

A customer support team was running a **very large AI model** (70 billion parameters).

- It needed **4 powerful GPUs** — about USD 12 per hour.
- Answers took over 4 seconds.

After optimization:
- They switched to a **smaller model** plus **knowledge retrieval** (letting the AI look up the answer in company documents instead of memorizing everything).
- It needed **1 entry-level GPU** — about USD 0.35 per hour.
- Answers came in just over 1 second.
- **Quality was the same** for their use case.

---

<div class="note">"Parameters" are the model's internal dials — more parameters means a bigger, costlier brain. Bigger is <strong>not</strong> always better: the right-sized model often wins on cost <em>and</em> speed.</div>

---

# 6 · Enterprise Infrastructure Strategy in the AI Era

## A realistic roadmap for the next 12–24 months

Four phases that work in practice:

1. **Foundation (0–3 months)** — know every AI tool in use, fix the data plumbing, set up basic monitoring.
2. **Control (3–9 months)** — governance, identity for both humans and AI, cost guardrails.
3. **Scale (9–18 months)** — purpose-built platforms for training and inference.
4. **Continuous assurance (18–24 months)** — audit-ready evidence, ongoing optimization.

---

> Most projects stall at phase 1 — not because of technology, but because the **data is not ready**.

---

## Five practical lessons from the field

- **Start with data, not with models.** Clean data beats clever models.
- **Pick one architectural path first.** Avoid jumping between approaches every quarter.
- **Tag every resource from day one.** Without tagging, cost control is impossible.
- **Invest in people.** Indonesia faces a gap of about **3 million digital workers**.
- **Don't wait for perfect.** Time from idea to production is now measured in **months, not years**. Slow movers fall behind.

---

# 7 · Opportunity and Challenge

**The opportunity is real:**
- A sovereign AI stack is forming — BDx data campuses, Indosat AI Factory, Sahabat-AI.
- **Billions of dollars** in data-center investment are in the pipeline — a single Batam project alone is **US$5 billion**.
- Government-funded AI pilots are reaching **small and medium businesses**.

---

**The challenges are also real:**
- A **3-million digital talent gap**.
- Early-stage data and governance maturity.
- Power supply and where to site new data centers.

---

<!-- _class: lead -->

# Thank You

## Let's discuss

---

## A note on sources

<div class="note">Figures in this deck are drawn from a mix of <strong>primary reporting</strong> and <strong>industry commentary</strong>. Headline percentages from analyst blogs and vendor "research" pages should be read as <strong>directional</strong>, not precise. The strongest, independently verifiable anchors are: the <strong>Business Times / Kantar</strong> ASEAN survey, <strong>ANTARA</strong> reporting on Indonesian investment and policy, and <strong>Data Center Knowledge</strong> on infrastructure.</div>

The two telco / Indonesia data points worth trusting most:
- **IOH cut capital expenditure by ~22%** using AI for network capacity planning (on record, IOH CEO).
- **Indonesia faces a ~3 million digital-talent gap** (Deputy Minister, via ANTARA).

---

## References — primary / verified

- Business Times — [*Indonesia Leads ASEAN in AI Adoption (BT/Kantar Survey)*](https://www.businesstimes.com.sg/singapore/indonesia-leads-asean-ai-adoption-demand-sovereign-models-rises-bt-survey)
- Fierce Network — [*Indosat Cut Capex 22% Using AI for Network Planning*](https://www.fierce-network.com/wireless/indosat-using-ai-overhaul-its-operations-heres-how)
- BDx Data Centers — [*CGK4: Indonesia's First Renewable-Powered AI Campus (up to 120 kW/rack)*](https://www.bdxworld.com/press-release/bdx-data-centers-launches-first-phase-of-500mw-renewable-powered-ai-campus-in-indonesia/)
- ANTARA News — [*BP Batam Oversees US$5 Billion AI Data Center Investment*](https://en.antaranews.com/news/416917/bp-batam-oversees-us5-billion-investment-in-ai-data-center)
- Let's Data Science / ANTARA — [*Three Pillars of Indonesia AI Policy*](https://letsdatascience.com/news/indonesia-outlines-three-pillars-for-national-ai-policy-2985ba19)
- Data Center Knowledge — [*Data Center World 2026: AI Pushes Infrastructure to New Limits*](https://www.datacenterknowledge.com/build-design/data-center-world-2026-ai-pushes-infrastructure-to-new-limits)
- Ethyca — [*AI Governance: Framework, Compliance & Operational Guide (2026)*](https://www.ethyca.com/guides/ai-governance)
- Cloud Magazin — [*AI Inference Costs in the Cloud: FinOps for GPU Workloads 2026*](https://www.cloudmagazin.com/en/2026/04/03/ai-inference-costs-cloud-finops-gpu-workloads-2026/) (cites Flexera, TensorMesh)

---

## References — industry commentary (directional)

- Presenc AI — [*Enterprise AI Adoption Statistics 2026*](https://presenc.ai/research/enterprise-ai-adoption-statistics-2026)
- AI Vanguard — [*State of AI Report 2026*](https://aivanguard.tech/state-of-ai-report-2026/) — note: independent of the better-known Air Street "State of AI Report"
- AI in Asia — [*Indonesia's AI Enterprise Wave*](https://aiinasia.com/asean/indonesias-ai-enterprise-wave-from-experimentation-to-production) & [*Sovereign AI Stack*](https://aiinasia.com/asean/indonesia-sovereign-ai-stack-bdx-nvidia-2027-fund-asean-2026)
- Nonce Media — [*The $750 Billion Build: 2026 AI Infrastructure Sprint*](https://www.noncemedia.com/ai-infrastructure-capex-2026-datacenter-buildout/)
- Tech Macro Archive — [*Transformer Scarcity 2026: The 12GW Crisis*](https://techmacroarchive.com/transformer-scarcity-2026-ai-infrastructure/)
- The Diligence Stack — [*Liquid Cooling: The Thermal Prerequisite*](https://www.thediligencestack.com/p/liquid-cooling-the-thermal-prerequisite)
- EC-Council — [*ADG AI Security Governance Framework*](https://aigovernance.eccouncil.org/adgframework/) · CTAIO — [*AI Security for Enterprise Leaders*](https://ctaio.dev/en/ai-security/) · Luca Berton — [*FinOps for AI*](https://lucaberton.com/blog/finops-ai-gpu-workloads-cost-optimization-2026/)

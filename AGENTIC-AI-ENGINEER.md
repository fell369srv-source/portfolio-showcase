# Felipe Bianchi — Agentic AI Engineer

Building production agentic systems end-to-end: discovery → architecture → implementation → deployment, with verification and control built in, not bolted on.

---

## Why most of my work is closed-source

I'm going to answer the obvious question up front, because it's the honest one: **why is your public GitHub thin?**

Almost everything I've shipped in the last seven years sits behind a closed door. Three reasons, all legitimate:

1. **Five years of client work under NDA (2019–2024).** I built distributed systems for international clients in the Solana ecosystem — network protocols and smart contracts in Rust, promoted from junior engineer to team lead. Every repo, every commit, belongs to those clients. I can describe the systems and walk through the patterns in a live session; I cannot publish the source. That's the nature of client-facing engineering.

2. **I co-founded a company, and its product is its IP.** B&N Health Solutions builds Domus, a home-care SaaS that handles sensitive health data under Brazil's LGPD. The codebase is simultaneously a business asset and a privacy obligation — so it stays private by design, not by accident.

3. **The rest is product and experiment, not demo.** ResidênciaXP (an LLM-powered medical-education platform, ~93k lines) and my local fine-tuning work are real systems with real users and real data — not showcase repos.

**What I can show:**

- **[10 production code samples](https://github.com/fell369srv-source?tab=repositories)** — MCP servers, AWS deployments, RAG pipelines, observability dashboards, multi-agent coordination, enterprise gateways, legacy bridges, and CI/CD pipelines
- **The pattern:** the architecture decisions (ADRs), the measured results (benchmarks, latency, cost), and a live walkthrough on request

The receipts, without the source.

---

## How my experience maps to this role

### Agentic frameworks, sub-agents, lifecycle hooks

**WhatsApp Campaign Agent (B&N Health Solutions)**

A sub-agent that runs a real sales motion:
- Reads WhatsApp Web via browser automation
- Classifies each reply against a decision table (robot / human / interested / booked / referral)
- Applies response templates (M1–M7) with escalation rules
- Reveals itself as AI on human-in-the-loop triggers
- Wired with lifecycle hooks (cron-based routines) and structured tool calling

This isn't a chatbot. It's an agent that does work, makes decisions, and escalates appropriately.

### Model Context Protocol (MCP)

**Antigravity MCP Bridge**

Built an MCP integration to connect my agent to Google AI Pro models (Gemini 4, Claude Sonnet/Opus 5.5). The bridge:
- Exposes model selection as tools (neon, carbon, hydrogen, sonnet, opus)
- Handles authentication and rate limiting
- Routes prompts based on task type (creative → Sonnet, reasoning → Opus, fast → Gemini Neon)
- Returns structured responses for downstream tool use

**MCP Server for Operations Panel**

Built an MCP server that exposes internal tools for my operations dashboard:
- `get_metrics()` — returns KPIs from the data pipeline
- `rank_actions()` — ranks tasks by urgency/importance
- `confirm_action()` — gate for irreversible actions
- `write_daily_reading()` — LLM-generated summary of daily metrics

The server runs alongside the panel, and the agent calls these tools via MCP to make decisions.

### TypeScript + Python, production-grade

**ResidênciaXP**

- ~93k lines (TypeScript + Python)
- 614 commits over 5 weeks
- 241 test files (Vitest, pytest, Hypothesis, Playwright)
- CI running against real Postgres
- 14 ADRs documenting architecture decisions

This isn't a toy. It's a platform with real users, real data, and real constraints.

### Verification & control in agentic systems

**Operations Panel (B&N Health Solutions)**

- Panel of 3 LLMs with 94–96% agreement on classification
- Any public or irreversible action (send, publish, reply) requires explicit human confirmation
- Autonomous where safe, gated where not

This is the balance this role is asking for.

### LLM integration, deterministic + non-deterministic workflows

- Benchmarked 24 models through OpenRouter
- Fine-tuned a local model (LoRA on Qwen2.5-0.5B)
- Quantized to GGUF, cutting inference latency 4× (7.6s → 1.9s)
- Built RAG pipelines with LangChain
- Treated the classical baseline (TF-IDF + logistic regression) as a real competitor — and reported honestly when it beat the LLM

That instinct is exactly what "deterministic and non-deterministic" demands.

### Full lifecycle

Design docs and ADRs through automated testing and CI/CD to production deployment (Fly.io), with observability and a change log.

### Client-facing, translating ambiguity into systems

- Five years shipping to international clients under NDA, leading a team, and turning vague business requirements into working, maintainable software
- As a founder and DPO, I also sit on the *other* side of the table — I know what a client is actually afraid of

---

## Selected work

### 1. WhatsApp Campaign Agent — B&N Health Solutions

A sub-agent that runs a real sales motion: reads WhatsApp Web, classifies each reply (robot / human / interested / booked), applies a decision table (M1–M7 response templates + escalation rules), and reveals itself as AI on a human-in-the-loop trigger. Scheduled via lifecycle hooks, with dedupe and a hard daily cap.

### 2. Operations Panel — B&N Health Solutions

A dashboard that collects commercial/marketing/operations into one place, updates twice a day, and ranks what needs action. A 3-LLM panel (94–96% agreement) writes the daily reading; irreversible actions are gated behind an explicit confirmation click.

### 3. ResidênciaXP — LLM-powered medical education

~93k lines (TypeScript + Python), 614 commits, 241 test files, 14 ADRs, CI on real Postgres. LLM extraction pipeline from exam PDFs, benchmark of 24 models via OpenRouter, and a 3-LLM classification panel.

### 4. Local model fine-tuning (revalida-ft)

LoRA fine-tuning of Qwen2.5-0.5B on 9,464 real medical-exam questions; GGUF quantization (Q8_0/Q4_K_M) cutting latency 7.6s → 1.9s. Published an honest benchmark: the classical baseline won on raw accuracy, so I kept it where accuracy mattered most.

### 5. Cold-outreach automation (bn-outreach)

End-to-end prospecting pipeline in Python: source collection → email verification → personalized sends → bounce handling → dedupe log, running on a scheduled cadence with LGPD-compliant opt-out.

---

## Technical stack

- **Languages:** TypeScript, Python, Rust
- **Frameworks:** Express 5, Prisma, React, React Native, LangChain
- **AI/ML:** LLM fine-tuning (LoRA, QLoRA), RAG, GGUF quantization, OpenRouter
- **Testing:** Vitest, pytest, Hypothesis, Playwright
- **Deployment:** Fly.io, Docker, CI/CD
- **Databases:** PostgreSQL (with RLS), vector embeddings

---

*Full source is available for private review under mutual NDA, or via a live walkthrough. The architecture is documented; the results are measured.*


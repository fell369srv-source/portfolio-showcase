# Felipe Bianchi — Operations & AI Systems

> **Showcase note:** the B&N/Domus projects below are closed-source — they handle health data and are subject to Brazil's data protection law (LGPD). This document describes what was built and the results; the code stays private, and a live walkthrough or screen recording is available on request.

I don't keep to-do lists — I build the system that does the work and shows me where a human decision is needed. AI is part of that system, not a toy.

---

## [Agentic AI Engineer portfolio →](./AGENTIC-AI-ENGINEER.md)

For roles focused on agentic frameworks, MCP integrations, and LLM-powered systems, see the dedicated portfolio that maps my experience to those requirements.

---

## Production code samples

These repos show how I structure production systems:

### 🎯 Unified Platform

- **[agentic-ai-platform](https://github.com/fell369srv-source/portfolio-showcase/tree/main/examples/agentic-ai-platform)** — Complete platform integrating all components (MCP, multi-agent, RAG, AWS, observability)

### 🧩 Individual Components

- **[mcp-operations-server](https://github.com/fell369srv-source/mcp-operations-server)** — MCP server exposing operations tools
- **[aws-llm-inference-deploy](https://github.com/fell369srv-source/aws-llm-inference-deploy)** — LLM inference on AWS ECS with auto-scaling
- **[rag-pipeline-pinecone](https://github.com/fell369srv-source/rag-pipeline-pinecone)** — RAG pipeline with Pinecone and LangChain
- **[ai-observability-dashboard](https://github.com/fell369srv-source/ai-observability-dashboard)** — Observability for LLM apps
- **[multi-agent-coordinator](https://github.com/fell369srv-source/multi-agent-coordinator)** — Multi-agent coordination system
- **[enterprise-ai-gateway](https://github.com/fell369srv-source/enterprise-ai-gateway)** — Enterprise AI gateway with auth and rate limiting
- **[legacy-llm-bridge](https://github.com/fell369srv-source/legacy-llm-bridge)** — Bridge for legacy system integration
- **[typescript-backend-template](https://github.com/fell369srv-source/typescript-backend-template)** — Production TypeScript backend
- **[python-backend-template](https://github.com/fell369srv-source/python-backend-template)** — Production Python backend
- **[ci-cd-llm-pipeline](https://github.com/fell369srv-source/portfolio-showcase/tree/main/examples/ci-cd-llm-pipeline)** — CI/CD for LLM apps

---

## The operations dashboard (`bn-painel`)

**Problem:** as a co-founder I was the only person across commercial, marketing and operations at once — and the state of each lived in a different place (inbox, Instagram, a spreadsheet, the website). To know how the company was doing I had to check four places by hand, so decisions were made on feel.

**What I built:** a single dashboard that collects cold-email campaigns, the commercial funnel, Instagram publishing and the website into one page, updating itself twice a day. Every interaction is logged as `channel / company / outcome`, goals live in a `metas.json` file, and the funnel is structured data, not prose — so decisions get made on numbers, not memory.

**The design decision that matters:** the dashboard collects and displays everything, but any public or irreversible action (reply to a comment, send a DM, send an email, publish to the site) only happens when I explicitly click to confirm. The server refuses requests from anywhere but the panel itself. The system does the repetitive work; the risky step keeps a human in the loop.

**It doesn't just show numbers — it acts like a chief of staff.** The panel ranks everything that needs action into `URGENTE` / `ATENÇÃO` / `INFO`, and writes a short narrative "reading of the numbers" each cycle. Examples of what it flags automatically: a 404 on a landing page the bio links to, a bounce rate that jumped to 15.4% (healthy is 2–3%) with a recommendation to pause and re-verify the list, unanswered Instagram comments, posts missing captions, and "97 companies are due for a second contact." I built it so the first thing I see in the morning is the prioritized list of decisions, not a pile of metrics to interpret.

**Result:** my co-founder and I see the whole operation on one page instead of reconstructing it from four apps, and I can trust the automations precisely because they can't act on their own where a mistake is expensive.

---

## The outreach automation (`bn-outreach`)

**Problem:** manual prospecting was slow, error-prone and uncontrolled — no record of who had been contacted, a real risk of double-sending, and bounced emails getting lost. Sending cold email to invalid addresses also damages the domain's reputation.

**What I built:** a Python pipeline that scrapes company contacts from Google Maps, personalizes emails, sends them via SMTP with a controlled daily volume, keeps an opt-out list and a send log (no one is ever emailed twice), and processes bounces automatically. It runs unattended on weekdays.

**A technical problem I solved:** early campaigns came back with a flood of mailer-daemon bounces. Reading the raw bounce messages showed the pattern: almost all were "address not found" — mailboxes that never existed. The fix was to stop discovering the problem through damage: I built a verifier that checks a mailbox **before** sending, without sending anything — it resolves the domain's MX, opens an SMTP session on port 25, and does `MAIL FROM` + `RCPT TO`, stopping at `RCPT` (never `DATA`). It also probes a random address on the same domain to catch catch-all servers. Confirmed-invalid addresses are dropped from the CSV before the campaign goes out, and bounces are marked in the send log so they're never re-sent.

**Result:** end-to-end automated outreach with no duplicate sends, opt-out respected (LGPD), and the domain reputation protected.

---

## AI creative production (`bn-instagram`)

**Problem:** producing social content for the brand was manual and slow.

**What I built:** a pipeline that generates and publishes content programmatically — reels, posts and clips — through the official Instagram API, scheduled on weekdays. AI assists the production; I review before anything goes public (same human-in-the-loop principle as the dashboard).

---

## Local model fine-tuning (`revalida-ft`)

**Problem:** the ResidênciaXP platform classified ~9,500 medical exam questions using a panel of frontier LLMs — accurate, but paid per call and dependent on external APIs. Could a tiny local model do it, free and offline?

**What I did:** fine-tuned **Qwen2.5-0.5B-Instruct** with **LoRA** (PyTorch, Hugging Face Transformers, PEFT) to classify questions into 5 areas and 46 topics, outputting structured JSON. Data: 9,464 real questions from 120 exams (32 boards), split by exam — no leakage. Trained on CPU in FP32, fitting in ~4 GB of RAM by computing the loss only on answer tokens and projecting the LM head only at answer positions. Then merged the LoRA, exported **GGUF Q8_0 and Q4_K_M** with llama.cpp, and served it locally.

**Result (measured on a fixed 300-question sample):**

| Model | Topic accuracy | Area accuracy | Valid JSON | Latency |
|---|---|---|---|---|
| Qwen2.5-0.5B, no training | 0.3% | 33.7% | 99% | 7.6 s |
| TF-IDF + logistic regression (no LLM) | 66.3% | 79.3% | — | <1 ms |
| Qwen2.5-0.5B + LoRA | 48.3% | 76.7% | 100% | 3.1 s |
| Fine-tuned GGUF Q8_0 (llama.cpp) | 50.3% | 77.7% | 100% | 1.9 s |
| Fine-tuned GGUF Q4_K_M (llama.cpp) | 50.7% | 76.7% | 100% | 2.3 s |

I report honestly that the classical baseline beat the LLM on both accuracies — that comparison is part of the deliverable, not an embarrassment. Chart: `assets/fine-tuning-comparison.png`.

---

## Shift reminder integration (Domus)

**Problem:** home-care professionals need shift reminders (the day before and one hour before), and a duplicate notification is worse than a missed one.

**What I built:** an hourly cron job that reads upcoming shifts from PostgreSQL (multi-tenant, row-level security), and sends reminders through two channels — email (Resend) and push (Expo). The failure handling is built around a single guarantee: **exactly-once delivery**.

- If the cron crashes mid-run, the dedupe record is written *before* the send (unique per shift + type), so re-running skips what was already handled.
- If one push fails (bad token, API down), it's per-recipient with a 10 s timeout, caught and logged without killing the batch.
- If a credential is missing, it degrades safely: logs a warning, keeps the channel that has a key, and the dedupe record is already written so no retroactive burst when the key is added.

---

## Engineering depth (ResidênciaXP)

A ~93,000-line TypeScript + Python platform for medical residency exam prep: LLM pipelines that turn PDFs into structured data (the LLM points at line spans, the text is cut from the PDF — hallucination removed by construction, ~50x less output), a 24-model benchmark by cost and quality, a 3-LLM panel with 94–96% agreement, 240+ test files, strict typing, CI with calibration gates, and 14 ADRs documenting the decisions.

---

## How I think about priorities

Two questions before I build anything: **is it repetitive?** and **is the cost of a mistake high?**

- Repetitive + high-cost → automate with a confirmation gate (human in the loop).
- Repetitive + low-cost → fully automate.
- One-off → don't build, just do it.

And whenever a decision can be made from a number, I make that number visible before I make the call. Memory doesn't scale; judgment stays exactly where a wrong answer is expensive.

---

Felipe C. C. F. Bianchi — felipecesarbianchi@gmail.com · Campo Limpo Paulista, SP, Brazil (remote)

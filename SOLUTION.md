# EazyLab Backend Challenge — Track B (Middle)

## My Perspective

From my experience building SaaS platforms (ERP, POS, CRM, E-Commerce), products like this are mainly **reliability problems disguised as feature problems**. A system that connects merchants with shipping, payment, and notification providers lives or dies by **trust** — orders must be processed correctly, external failures must be handled safely, and merchants need visibility when something goes wrong.

---

## 1. Risks and Pain Points

### External Dependency Instability
The biggest risk is that core user flows depend on systems we don't control. Payment gateways timeout, shipping APIs go partially down, notification providers rate-limit requests, webhooks arrive duplicated or out of order. Backend code must treat **failure as normal**, not exceptional.

If retries, idempotency, and fallback handling are weak, merchants see duplicate charges, missed shipments, or inconsistent order states — and they lose trust fast.

### Data Consistency Across Async Flows
Integration-heavy systems are inherently asynchronous: a merchant creates an order, payment confirmation arrives via webhook later, shipping labels are generated in another service, notifications depend on final state. If events arrive out of order or get processed twice, data becomes inconsistent across systems.

"It worked in one system but not another" is one of the hardest problems for both support and engineering. This is why I'd treat integration flows as **stateful workflows** with idempotent handlers, clear status transitions, and audit logs.

### Lack of Observability
Failures in integration products are often invisible until a merchant reports them. Technical logs alone aren't enough — the platform needs request tracing, correlation IDs, delivery/retry history, and a simple way to answer: **"What happened to this order?"**

In my previous work, adding structured logging with correlation IDs and distributed tracing (CloudWatch + X-Ray) cut average debugging time by ~40%. Without this, every issue becomes expensive to investigate.

### Integration Sprawl
As more providers are added, teams often implement each one slightly differently — different retry behavior, different error mapping, different webhook validation. This creates long-term maintenance cost and makes onboarding new integrations slower. A consistent **adapter pattern** with shared contracts, standard error handling, and isolated provider-specific logic prevents this.

---

## 2. What I Would Prioritize in 2–3 Months

### Priority 1 — Reliability Foundation
Make integration flows safe first:
- **Idempotency** for webhook/event processing (prevent duplicate side effects)
- **Retry policies** with exponential backoff + dead-letter queues for failed jobs
- **Circuit breakers** for external API calls (prevent cascading failures)
- **Clear state machines** for order/payment/shipping flows

Why first: reliability problems hurt both revenue and reputation. A merchant who sees a duplicate charge will not care about new features.

### Priority 2 — Observability
Make failures easy to detect, explain, and resolve:
- Structured logs with correlation IDs across all services
- Metrics per provider (latency, error rate, success rate)
- Dashboards and alerts for failed deliveries and webhook errors
- Traceability: merchant action → async job → provider response → result

This helps not just engineering, but also support and product teams make better decisions.

### Priority 3 — Standardize Integration Architecture
Define a simple internal contract for provider adapters:
- Shared interface for all integrations (request/response normalization)
- Consistent error model and webhook signature verification
- Reusable testing strategy (mock provider responses, simulate failures)

Adding a new provider should be predictable and fast — not a project.

### Priority 4 — Merchant-Facing Visibility (if time permits)
- Integration status pages, retry history, human-readable failure reasons
- Internal admin tooling for debugging merchant issues quickly

A platform becomes more valuable when users can understand and recover from issues without waiting on engineering support.

---

## 3. One Decision I Would Intentionally Postpone

### Full Microservices Decomposition

Even though I've worked extensively with event-driven microservices (Kafka, AWS SQS/SNS, Lambda), I would **not** rush to split the product further in the first 2–3 months.

Instead, I'd focus on:
- Clean modular architecture with clear domain boundaries
- Strong async processing where genuinely needed
- Operational reliability and observability first

**Why postpone:**
- **Premature decomposition adds complexity** without proportional benefit at early-stage scale
- **Debugging becomes harder** before observability infrastructure is mature — distributed tracing across 10 services when you can't even trace a single webhook? That's backwards
- **Team velocity drops** when deployment, testing, and debugging overhead increases
- Many pain points at this stage come from **weak integration contracts and operational gaps**, not from monolith limitations

I'd reconsider decomposition when there's clear evidence: independent scaling needs, team ownership boundaries, or sustained provider-specific load patterns. Until then, **clarity and reliability beat architectural ambition**.

---

## 4. AI Usage & Critical Thinking

### The AI suggestion:
> "Start with a strong architecture and add all necessary infrastructure early so you don't need to rewrite later."

**I partially disagree.** This sounds reasonable in theory, but in practice it's risky advice for an early-stage product.

**Why it's dangerous:**
- "All necessary infrastructure early" assumes you know what you'll need — but early-stage products are still discovering their shape. You will over-build for scenarios that never happen and under-build for scenarios you didn't predict.
- Rewrites aren't inherently bad. **Intentional, incremental rewrites** are a sign of a healthy product that learned from real usage. The goal isn't to avoid rewrites — it's to make the system **safe to change** when requirements evolve.
- Over-investing in infrastructure early burns runway and delays the feedback loop with real merchants. A product that ships slower because it's "architecturally perfect" often loses to one that ships fast, learns, and evolves.

**What I'd do instead:** Start with a simple, well-structured codebase. Invest early in the things that are **expensive to retrofit** (observability, data model design, security, integration contracts). Delay the things that are **easy to add later** (microservice splits, advanced caching, complex orchestration). Let real production data guide architectural decisions, not upfront speculation.

### How I used AI in this assignment
I used AI as a brainstorming partner — to validate my initial outline, check if I missed important angles, and refine phrasing. All reasoning, priorities, and trade-off decisions are based on my own experience building similar platforms. The final content is written in my own words.

---

## Assumptions
- The product uses a relational database (PostgreSQL or similar) as primary storage
- The team is small (3–8 engineers) and ships frequently
- Merchants interact through a web dashboard and/or API
- External integrations communicate via REST APIs and webhooks

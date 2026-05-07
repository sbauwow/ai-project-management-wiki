# AI Project Management Wiki

A first-principles reference for running projects in the age of AI. Dense, hyperlinked, opinionated. Each concept lives on its own page; this index connects them.

> Project management used to mean coordinating humans doing work. In the age of AI, it means coordinating humans, agents, workflows, context, approvals, telemetry, and decisions. The unit of management is no longer just tasks — it is delegated cognition under constraints.

---

## Mental model

```
                    Strategy / Objective        ← what winning means
                           │
                    Portfolio / Bets            ← what deserves attention
                           │
                    Program / Workstream        ← grouped outcomes
                           │
                  Backlog / Decision Queue      ← candidate work
                           │
               ┌───────────┴───────────┐
         Human-owned                Agent-owned
         ambiguity, stakes          throughput, execution
               │                         │
         decomposition           delegation / automation
               └───────────┬───────────┘
                           │
                  review / approval gates       ← safety + quality
                           │
                   telemetry / evidence         ← what actually happened
                           │
                    synthesis / learning        ← update plans, prompts, systems
```

Top-down: strategy → bets → workstreams → queue → execution. Bottom-up: telemetry and learning reshape the system weekly.

---

## Core idea

AI project management is about five things:

1. Choosing the right work
2. Decomposing it into pieces humans and agents can each execute well
3. Preserving enough context so execution is high quality
4. Installing review / approval / telemetry loops
5. Converting every cycle into reusable organizational memory

If you only add AI to an old task board, you get faster chaos.

---

## Core concepts

### Operating model
- [Human-Agent Operating Model](concepts/human-agent-operating-model.md) — who owns what, when humans stay in the loop, and where agent autonomy breaks down
- [Agentic Execution Spine](concepts/agentic-execution-spine.md) — the practical end-to-end loop from objective to delegated execution to review to learning
- [Portfolio in the Age of AI](concepts/portfolio-in-the-age-of-ai.md) — how portfolios change when execution gets cheap but attention stays scarce

### Work design
- [Work Decomposition for Agents](concepts/work-decomposition-for-agents.md) — how to slice work into modules, prompts, tickets, and decision points that agents can execute reliably
- [Parallelism and Orchestration](concepts/parallelism-and-orchestration.md) — when to run many agents, when not to, and how to coordinate outputs without creating merge hell
- [Approval and Safety Gates](concepts/approval-and-safety-gates.md) — where human approval belongs and how to avoid both reckless autonomy and pointless friction

### Information architecture
- [Context Management](concepts/context-management.md) — how to feed the right information to humans and agents without drowning either
- [Knowledge Capture and Distillation](concepts/knowledge-capture-and-distillation.md) — how completed work becomes durable memory, templates, and playbooks instead of disappearing into chat logs

### Measurement and control
- [Telemetry and Review Loops](concepts/telemetry-and-review-loops.md) — the observability layer for agentic project work: throughput, quality, failure modes, review load, latency

---

## Practical workflows
- [Agentic Execution Spine](concepts/agentic-execution-spine.md) — the practical operating backbone
- [Human-Agent Operating Model](concepts/human-agent-operating-model.md) — define ownership boundaries
- [Work Decomposition for Agents](concepts/work-decomposition-for-agents.md) — turn ambiguous work into executable slices
- [Context Management](concepts/context-management.md) — make execution grounded instead of hallucinated
- [Parallelism and Orchestration](concepts/parallelism-and-orchestration.md) — increase throughput without causing coordination collapse
- [Approval and Safety Gates](concepts/approval-and-safety-gates.md) — install the right brakes
- [Telemetry and Review Loops](concepts/telemetry-and-review-loops.md) — measure what happened
- [Knowledge Capture and Distillation](concepts/knowledge-capture-and-distillation.md) — convert work into organizational memory

---

## Start here if you're building an AI-native execution system

Read in this order:
1. [Human-Agent Operating Model](concepts/human-agent-operating-model.md)
2. [Agentic Execution Spine](concepts/agentic-execution-spine.md)
3. [Work Decomposition for Agents](concepts/work-decomposition-for-agents.md)
4. [Context Management](concepts/context-management.md)
5. [Approval and Safety Gates](concepts/approval-and-safety-gates.md)
6. [Telemetry and Review Loops](concepts/telemetry-and-review-loops.md)
7. [Knowledge Capture and Distillation](concepts/knowledge-capture-and-distillation.md)

---

## Reading order (if new)
1. [Human-Agent Operating Model](concepts/human-agent-operating-model.md) — the philosophical prerequisite
2. [Agentic Execution Spine](concepts/agentic-execution-spine.md) — the workflow skeleton
3. [Work Decomposition for Agents](concepts/work-decomposition-for-agents.md) — how to structure work
4. [Context Management](concepts/context-management.md) — how to make execution reliable
5. [Approval and Safety Gates](concepts/approval-and-safety-gates.md) — how to prevent damage
6. [Parallelism and Orchestration](concepts/parallelism-and-orchestration.md) — how to scale throughput
7. [Telemetry and Review Loops](concepts/telemetry-and-review-loops.md) — how to know what is real
8. [Knowledge Capture and Distillation](concepts/knowledge-capture-and-distillation.md) — how the system gets smarter over time

---

## Reading order (if practitioner)
- **Operating system first** → [Human-Agent Operating Model](concepts/human-agent-operating-model.md) → [Agentic Execution Spine](concepts/agentic-execution-spine.md)
- **Execution quality** → [Work Decomposition for Agents](concepts/work-decomposition-for-agents.md) → [Context Management](concepts/context-management.md) → [Approval and Safety Gates](concepts/approval-and-safety-gates.md)
- **Scale and throughput** → [Parallelism and Orchestration](concepts/parallelism-and-orchestration.md) → [Telemetry and Review Loops](concepts/telemetry-and-review-loops.md)
- **Long-term leverage** → [Knowledge Capture and Distillation](concepts/knowledge-capture-and-distillation.md) → [Portfolio in the Age of AI](concepts/portfolio-in-the-age-of-ai.md)

---

## Glossary
See [glossary.md](glossary.md) for one-line definitions of the core terms used across the wiki.

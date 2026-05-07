# AI Project Management Wiki Backlog

Prioritized gaps to add next. Ordered by leverage, not by theoretical completeness.

## Tier 1 — add first

### 1. Review Operations
Why:
- Agentic systems fail at the review layer long before they fail at raw generation.
- Most teams under-model reviewer load, escalation paths, and acceptance criteria.

Should cover:
- review queues
- reviewer SLAs
- approval budgets
- acceptance criteria
- audit trails

### 2. Prompt / Policy Versioning
Why:
- In AI-native execution, prompts and system policies are operational assets.
- They need version control like code and runbooks.

Should cover:
- prompt change control
- rollback
- evaluation before rollout
- prompt drift

### 3. Tooling Surface Design
Why:
- The quality of agent work depends heavily on what tools are exposed and how they are described.
- Most failures are not model failures; they are bad tool contracts.

Should cover:
- tool granularity
- schema design
- affordance vs restriction
- dangerous side effects
- observability by tool

### 4. Failure Taxonomy for Agentic Work
Why:
- Teams need a language for what kinds of failures actually happen.
- Without taxonomy, incidents turn into vibes and blame.

Should cover:
- hallucination
- stale context
- wrong decomposition
- tool misuse
- review miss
- policy bypass
- retry loops

## Tier 2 — next practical workflows

### 5. Repo-Level Execution Hygiene
Should cover:
- branching for agent work
- PR batching
- conflict minimization
- verification protocols

### 6. Meeting Replacement Patterns
Should cover:
- async decision memos
- agent-generated briefings
- standing operating cadences
- exception-based escalation

### 7. Cost and Capacity Planning for Agents
Should cover:
- token budgets
- review cost
- latency vs quality tradeoffs
- queue management

### 8. AI-Native Program Management
Should cover:
- many-repo coordination
- cross-functional workstreams
- shared telemetry
- strategic rollups

## Structural improvements

### Add a practical-workflows section by job
Examples:
- Launch a new initiative
- Run a bugfix swarm
- Manage a multi-agent coding sprint
- Operate a review queue
- Convert finished work into reusable memory

### Add navigation by failure mode
Examples:
- low-quality outputs
- too much review load
- merge conflicts
- context rot
- runaway automation

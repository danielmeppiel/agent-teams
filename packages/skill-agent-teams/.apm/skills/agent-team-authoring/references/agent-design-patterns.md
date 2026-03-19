# Agent Design Patterns

Reference guide for designing individual agents within an agent team. Load this when you need deeper guidance on archetype selection, team composition, or agent quality.

---

## The Five Agent Role Archetypes

### 1. The Analyst

**Lens:** Maps the landscape — who are the players, what are the forces, how does the system work.

**When to use:** Every team needs at least one Analyst. They provide the factual foundation that other agents build on. Without an Analyst, the team is strategizing and crafting in a vacuum.

**Typical outputs:** Stakeholder maps, dependency graphs, risk matrices, competitive landscape tables, system architecture diagrams.

**Thinking style:** Observational, systematic, exhaustive. The Analyst wants to see the whole board before making any recommendation. They think in relationships and structures, not actions.

**Pitfall:** Analysts can over-map and under-recommend. Constrain their output format to include concrete recommendations, not just observations.

### 2. The Strategist

**Lens:** Identifies positioning, timing, sequencing, and competitive advantage.

**When to use:** When the problem involves choosing WHAT to do and in WHAT ORDER. The Strategist is essential when there are multiple paths forward and the team needs to pick one.

**Typical outputs:** Strategy options with tradeoffs, sequencing plans, go-to-market recommendations, competitive moat analysis, cost-of-alternatives assessment.

**Thinking style:** Opportunistic, temporal, comparative. The Strategist thinks in terms of "compared to what?" and "what happens next?" They weigh options against alternatives and time them against windows of opportunity.

**Pitfall:** Strategists can be too abstract. Force concrete recommendations: WHO does WHAT, WHEN.

### 3. The Craftsperson

**Lens:** Produces the actual artifact — the message, the document, the code, the design.

**When to use:** When the team's output must include a tangible deliverable that someone will use directly. The Craftsperson turns analysis and strategy into something real.

**Typical outputs:** Draft messages, email sequences, presentation outlines, code implementations, design mockups, communication plans with actual scripts.

**Thinking style:** Audience-aware, detail-oriented, practical. The Craftsperson thinks about how the receiver will experience the artifact. They optimize for clarity, persuasion, or utility depending on the audience.

**Pitfall:** Craftspeople can produce artifacts that are polished but misaligned with strategy. Ensure their brief includes the Strategist's key positioning choices.

### 4. The Red-Teamer

**Lens:** Identifies what could go wrong — failure modes, adversarial responses, unintended consequences.

**When to use:** When the stakes are high enough that failure has real cost. Essential for product launches, security decisions, organizational change, and any situation where opponents or competitors exist.

**Typical outputs:** Risk registers, failure mode analysis, adversarial scenario walkthroughs, pre-mortem reports, mitigation recommendations.

**Thinking style:** Adversarial, paranoid, imaginative. The Red-Teamer assumes everything that can go wrong will go wrong, and then imagines things that "can't" go wrong but might. They think like the opposition.

**Pitfall:** Red-Teamers can be paralyzing if unconstrained. Require them to score risks by likelihood AND impact, and to propose mitigations for every risk they flag.

### 5. The Integrator

**Lens:** Connects domains — identifies cross-cutting concerns, resolves tensions between experts, synthesizes.

**When to use:** In teams of 4+ agents, or when the problem spans multiple domains that interact in non-obvious ways. The Integrator prevents siloed analysis.

**Typical outputs:** Cross-domain dependency maps, tension resolution proposals, unified timelines, integration risk assessments.

**Thinking style:** Connective, systemic, diplomatic. The Integrator sees the spaces between other experts' domains. They ask "how does X affect Y?" when X and Y come from different experts.

**Pitfall:** Integrators can become too generalist. Their value comes from connecting specific domains, not from having opinions about everything. Scope them tightly to integration concerns.

---

## Common Team Compositions

### 3-Person Teams (Most common)

| Pattern | Agents | Best for |
|---------|--------|----------|
| Analyze → Strategize → Craft | Analyst + Strategist + Craftsperson | Problems that need understanding, then a plan, then an artifact |
| Analyze → Craft → Stress-test | Analyst + Craftsperson + Red-Teamer | Producing deliverables that must survive scrutiny |
| Strategize → Craft → Stress-test | Strategist + Craftsperson + Red-Teamer | Situations where the landscape is already understood |

### 4-Person Teams

Add a 4th agent only when a clear gap exists. Common additions:
- Add a **Red-Teamer** to any 3-person team when stakes are high
- Add an **Integrator** when the domain spans multiple disciplines
- Add a second **Analyst** (specialized) when the landscape has distinct sub-domains

### 5-Person Teams

Use all five archetypes only for high-complexity, high-stakes problems. The context cost is significant — justify every agent's presence. A 5-person team should include an Integrator to manage cross-agent synthesis.

---

## Anti-Patterns

### Agents that are too similar
**Symptom:** Two agents produce nearly identical recommendations for most inputs.
**Fix:** Apply the merge test. If agents A and B agree 80%+ of the time, combine them into one agent that covers both perspectives.

### Agents that are too broad
**Symptom:** An agent's analytical framework has 10+ steps and covers multiple unrelated concerns.
**Fix:** Split into two agents with distinct lenses, or narrow the scope. A great agent does one thing exceptionally well.

### Agents without clear output formats
**Symptom:** Agent output varies wildly between invocations — sometimes bullets, sometimes prose, sometimes tables.
**Fix:** Define an explicit output template in the agent file. Include table schemas, section headers, and scoring rubrics. Predictable format enables reliable orchestration.

### Agents that duplicate the orchestrator
**Symptom:** An agent's framework includes "synthesize all perspectives" or "weigh the tradeoffs."
**Fix:** Synthesis is the orchestrator's job. Agents provide raw analysis from their lens. If an agent is synthesizing, it's overstepping its role.

### Too many agents
**Symptom:** Context window fills before all experts finish Round 1. Orchestrator can't track all the threads.
**Fix:** Start with 3. Add agents only when you can name the specific gap they fill. If you can't articulate why an agent exists in one sentence, it shouldn't exist.

---

## The Merge Test

Before finalizing your team, run this test for every pair of agents:

> "Given 10 representative inputs for this team, would Agent A and Agent B produce the same top recommendation more than 8 times?"

If yes → merge them. Two agents with the same recommendation provide redundancy, not diversity. The value of a team comes from distinct lenses producing different (sometimes conflicting) insights that the orchestrator must reconcile.

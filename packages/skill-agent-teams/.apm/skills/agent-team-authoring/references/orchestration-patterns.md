# Orchestration Patterns

Reference guide for designing the orchestration SKILL.md — the deliberation protocol that turns independent expert agents into a functioning team. Load this when you need deeper guidance on round design, tension resolution, or output synthesis.

---

## The Deliberation Round Protocol

### Core principle

Experts analyze independently first, then the orchestrator identifies convergence and tensions, then experts respond to each other's positions. Each round reduces open questions. The orchestrator drives toward a unified output that integrates every lens.

### Round-by-round structure

**Round 1 — Independent Analysis**
- Each expert receives the SAME situation brief plus their role-specific assignment
- Experts produce output WITHOUT seeing other experts' work
- This is the most important design choice: independent analysis prevents anchoring bias and groupthink
- Output: structured analysis per expert (findings, risks, recommendations, open questions)

**Round 2 — Convergence**
- Orchestrator reads all Round 1 outputs and classifies each point as: agreement, tension, or blind spot
- Agreements become high-confidence recommendations immediately
- Tensions are sent back to the relevant experts with the opposing position
- Blind spots are assigned to the most relevant expert
- Output: refined positions on tensions, responses to blind spots

**Round 3 — Resolution (if needed)**
- Only for remaining tensions from Round 2
- Orchestrator may narrow the question: "Given Expert A's concern about X, would you still recommend Y?"
- Orchestrator can make tie-breaking calls and must document reasoning
- Output: final positions, remaining dissent (if any)

**Round 4 — Final (rare)**
- Only if Round 3 produced new tensions (unusual)
- If still unresolved: present both positions with explicit tradeoffs
- The user decides

---

## Writing Expert Briefs

The quality of each round depends on the quality of the briefs you give each expert. A brief has three parts:

### 1. Situation context
The user's situation, restated in terms relevant to THIS expert's domain. Don't give the Strategist the same framing as the Analyst — tailor the emphasis.

### 2. Role-specific assignment
What specifically this expert should analyze. Be concrete:
- ✅ "Map the stakeholder network. For each stakeholder, assess their influence (1-5), disposition toward the proposal (supportive/neutral/resistant), and the key concern driving their position."
- ❌ "Analyze the stakeholders."

### 3. Output constraints
The exact format you expect. Reference the output template from the agent's definition. Remind the expert of their scope boundaries.

---

## Common Tension Patterns

Tensions between experts are valuable — they surface real tradeoffs. Recognize these common patterns:

### Speed vs. thoroughness
**Typical agents:** Strategist (wants to move fast) vs. Red-Teamer (wants to de-risk first)
**Resolution:** Ask: "What is the cost of delay vs. the cost of the risk?" Quantify both sides. The Strategist should estimate the cost of missing the window. The Red-Teamer should estimate the probability and impact of the risk.

### Ambition vs. feasibility
**Typical agents:** Strategist (proposes bold moves) vs. Analyst (maps constraints)
**Resolution:** Ask the Strategist for a phased approach: "What's the minimum viable version of your recommendation?" Ask the Analyst: "Which constraints are hard blockers vs. soft constraints?"

### Message vs. truth
**Typical agents:** Craftsperson (optimizes for persuasion) vs. Analyst (insists on accuracy)
**Resolution:** The message must be truthful. The Craftsperson reframes to find persuasive framing within factual bounds. The Analyst reviews the final artifact for accuracy.

### Short-term vs. long-term
**Typical agents:** Any two agents can have this tension
**Resolution:** Present both timeframes explicitly. Recommendations should include "immediate" and "sustained" actions. Don't force a single time horizon.

### Breadth vs. depth
**Typical agents:** Integrator (sees everything) vs. specialized agent (goes deep)
**Resolution:** The Integrator identifies which connections matter most. The specialist goes deep on those. Not every connection needs deep analysis.

---

## The Scaling Table (Detailed)

| Complexity | Rounds | Expert count | Context cost | Use when |
|-----------|--------|-------------|-------------|----------|
| **Simple** | 1 | 2–3 | Low | Clear problem, few stakeholders, low stakes |
| **Moderate** | 2 | 3 | Medium | Competing priorities, some ambiguity, moderate stakes |
| **Complex** | 3 | 3–4 | High | Many stakeholders, political dynamics, high stakes |
| **Highly contested** | 4 | 4–5 | Very high | Fundamental disagreements, unclear objectives, existential stakes |
| **Urgent** | 1 (compressed) | 3 | Medium | Time-critical, need fast answer, can accept lower confidence |

### The compressed round

For urgent situations, run a single compressed round:
1. Brief all experts simultaneously with a tighter output format (3 bullets max per section)
2. The orchestrator synthesizes immediately without a convergence round
3. Flag the output as "rapid assessment — lower confidence" and note which tensions were not resolved
4. Include a "follow-up recommended" section listing what a full deliberation would cover

---

## Output Template Design

The final deliverable must serve multiple reading depths:

### Level 1: Executive summary (first 5 lines)
- Situation summary (1–2 sentences)
- Top recommendation (1 sentence)
- Confidence level (high/medium/low with reason)

### Level 2: Structured assessment (tables)
- Domain-specific assessment tables from each expert
- Risk matrix with likelihood, impact, mitigation, owner
- Recommendation list with WHO, WHAT, WHEN, WHERE

### Level 3: Detailed analysis (full expert outputs)
- Individual expert analyses (available on request or in appendix)
- Dissenting views with full reasoning
- Open questions that remain after deliberation

### Design rules for the output template
1. **Every recommendation must be numbered** — so the user can reference "recommendation 3" in follow-up
2. **Every recommendation must name an owner** — WHO does this?
3. **Risk tables must include mitigations** — a risk without a mitigation is just anxiety
4. **Dissent must be documented** — if an expert disagreed, their position appears. The user should know when the panel was not unanimous
5. **Next steps must be time-bound** — "immediate (this week)", "short-term (this month)", "medium-term (this quarter)"

---

## Anti-Patterns

### Letting experts see each other's Round 1 output
**Why it's bad:** Creates anchoring bias. The second expert to respond will be influenced by the first. You lose the diversity of independent analysis.
**Fix:** Always run Round 1 as independent, parallel analyses. Convergence happens in Round 2 under orchestrator control.

### No structured output format
**Why it's bad:** The orchestrator can't reliably identify agreements and tensions when experts produce freeform prose. Synthesis becomes guesswork.
**Fix:** Define explicit output templates for every round. Tables and structured sections, not paragraphs.

### Running too many rounds
**Why it's bad:** Diminishing returns after Round 2–3. Each round costs context tokens and risks "convergence theater" where experts agree to agree without genuine resolution.
**Fix:** Hard cap at 4 rounds. If the number of open questions isn't decreasing each round, the problem needs reframing, not more deliberation.

### Not documenting dissent
**Why it's bad:** The user loses the signal that experts disagreed. A unanimous recommendation carries different weight than a 2-1 split, but both look the same if dissent is hidden.
**Fix:** The output template must include a "Dissenting Views" section. If no dissent exists, say so explicitly: "The panel reached unanimous consensus on all recommendations."

### The orchestrator as passive moderator
**Why it's bad:** A passive orchestrator just passes messages between experts. The team never converges because no one is driving toward a decision.
**Fix:** The orchestrator is not neutral. It optimizes for the user's objective. It identifies the strongest arguments, makes tie-breaking calls, and documents its reasoning. It's a decision-driver, not a message-passer.

### Overloading a single round
**Why it's bad:** Asking experts to analyze, respond to tensions, AND synthesize in one round produces shallow output on all three tasks.
**Fix:** One task per round. Round 1 = analyze. Round 2 = respond to tensions. Round 3 = finalize positions. Each round has one clear objective.

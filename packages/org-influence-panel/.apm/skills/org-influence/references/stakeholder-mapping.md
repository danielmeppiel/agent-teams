# Stakeholder Mapping Framework

A practical reference for identifying, profiling, and tracking stakeholders in organizational influence scenarios.

## Disposition Taxonomy

Classify every stakeholder into one of these six dispositions:

| Disposition | Definition | Behavior Signals |
|-------------|-----------|-----------------|
| **Ally** | Active supporter. Advocates for your position without being asked. | Opens issues, shares your work, defends your approach in threads. |
| **Sponsor** | Senior champion. Uses their authority or visibility to advance your cause. | Mentions your work in leadership forums, allocates resources, removes blockers. |
| **Gatekeeper** | Controls access to decisions, people, or resources. May be neutral. | Decides meeting agendas, controls document access, approves proposals. |
| **Blocker** | Actively opposed. Works to prevent your outcome. | Raises objections, proposes alternatives, delays decisions, builds coalitions against. |
| **Swing** | Undecided and persuadable. Could go either way. | Asks questions, attends meetings but doesn't commit, waits for consensus. |
| **Bystander** | Uninvolved. Present in the org but not engaged with your topic. | Doesn't respond to threads, skips relevant meetings, has no stated position. |

## Assessment Dimensions

For each stakeholder, evaluate these five dimensions:

### 1. Decision Authority

| Level | Description | Example |
|-------|-------------|---------|
| **None** | No formal say in the decision. | Individual contributor on unrelated team. |
| **Influence** | Can shape the decision through opinions or expertise. | Senior engineer whose technical judgment is respected. |
| **Veto** | Can block the decision even without final authority. | Security team lead who must approve architecture changes. |
| **Final** | Makes the actual decision. | VP of Engineering, team lead with budget authority. |

### 2. Influence Radius

- **Team**: Influence limited to their immediate team.
- **Org**: Respected across multiple teams within a division.
- **Company**: Known and influential across the entire organization.

### 3. Current Sentiment

- **Warm**: Positive toward your initiative. Engaging constructively.
- **Neutral**: No strong opinion. Open to persuasion.
- **Cool**: Skeptical but not actively opposing. Disengaged.
- **Hostile**: Actively working against your initiative.

### 4. Motivation Driver

What primarily drives this person's decisions?

- **Technical excellence**: Wants the best technical outcome regardless of politics.
- **Career advancement**: Evaluates initiatives based on visibility and credit.
- **Team growth**: Focused on expanding their team's scope and headcount.
- **Risk avoidance**: Prioritizes stability, predictability, and not being blamed.

### 5. Threat Perception

What makes this stakeholder feel threatened?

- **Loss of ownership**: Someone else building in "their" space.
- **Being bypassed**: Decisions happening without their input.
- **Looking uninformed**: Being surprised by information in public.
- **Scope reduction**: Their team's responsibility shrinking.
- **Credit dilution**: Shared credit feeling like no credit.

## Relationship Mapping

### Identifying Hidden Connections

1. **Allies-of-allies.** If Stakeholder A supports you and has a strong relationship with Stakeholder B, that's a potential indirect influence path. Ask A about B's perspective before approaching B directly.

2. **Shared blockers.** If two stakeholders are both blocked by the same person or process, they have a natural alignment — even if they don't realize it. Connecting them can create a coalition.

3. **Reporting chain dynamics.** People behave differently when their manager is watching. A stakeholder who's supportive in 1:1 may be cautious in public if their manager is a blocker.

4. **Cross-team social ties.** Former teammates, conference co-speakers, and co-authors have trust reserves that bypass formal hierarchy. Map these informal connections.

### Relationship Assessment Questions

For each pair of stakeholders, ask:
- Do they have a trust relationship (past collaboration, mutual respect)?
- Is there tension (competing for scope, past disagreements, resource conflicts)?
- Does one influence the other's opinions (mentor/mentee, respected peer)?
- Are they in the same reporting chain (manager, skip-level)?

## Disposition Shift Tracking

People change positions. Watch for these signals:

### Positive Shifts (Toward Support)

| Signal | Likely Shift |
|--------|-------------|
| Opens issues or PRs that support your work unprompted | Swing → Ally |
| Mentions your approach favorably in an unrelated thread | Neutral → Warm |
| Asks detailed implementation questions (not challenges) | Cool → Neutral |
| Invites you to present to their team | Gatekeeper → Sponsor |
| Stops raising objections they previously repeated | Blocker → Swing |

### Negative Shifts (Toward Opposition)

| Signal | Likely Shift |
|--------|-------------|
| Stops responding to messages they previously engaged with | Warm → Cool |
| Starts documenting or announcing work that overlaps with yours | Neutral → Blocker |
| Raises new objections after previously seeming aligned | Swing → Blocker |
| Removes themselves from shared documents or channels | Ally → Bystander |
| Cc's their manager on responses to you | Any → Defensive |

### What to Do When You Detect a Shift

- **Positive shift**: Acknowledge privately. "Thanks for the input on that issue — really helpful." Don't over-celebrate or they'll feel used.
- **Negative shift**: Don't confront directly. Step back, assess what triggered the shift, and adjust your approach. Often the trigger is a channel violation (too public, too soon) or a perceived slight (not being consulted).

## Power Map Template

Use this structure to document your stakeholder landscape:

```
## Power Map: [Initiative Name]
### Date: [Last Updated]
### Target Outcome: [One sentence]

### Stakeholders

| Name | Role | Disposition | Authority | Radius | Sentiment | Motivation | Threat | Notes |
|------|------|-------------|-----------|--------|-----------|------------|--------|-------|
| [Person A] | Eng Lead | Gatekeeper | Veto | Org | Cool | Technical | Scope reduction | Owns competing RFC |
| [Person B] | Sr. Eng | Swing | Influence | Team | Neutral | Career | Being bypassed | Respected by Person A |
| [Person C] | PM | Ally | Influence | Org | Warm | Team growth | Credit dilution | Introduced us to Person D |

### Relationships
- A → B: A mentors B. B defers to A's technical judgment.
- A → C: Tension. Competing for ownership of the roadmap item.
- B → C: No relationship. Potential to connect them.

### Active Shifts
- Person B asked implementation questions on 2024-01-15. Possible Swing → Ally.
- Person A increased documentation output this week. Possible territorial response.

### Next Actions
- [Action] via [Channel] targeting [Person] by [Date]
```

## Common Mistakes

1. **Treating all stakeholders equally.** A Blocker with Veto authority needs a completely different strategy than a Bystander with no authority. Prioritize ruthlessly.

2. **Ignoring Bystanders.** Bystanders can become Swing or even Blocker if they feel blindsided by a decision. Keep them informed at a high level.

3. **Assuming dispositions are permanent.** People shift. A single bad interaction can turn an Ally into a Blocker. Reassess after every significant interaction.

4. **Mapping only formal authority.** Informal influence often matters more. The senior engineer everyone respects may have more sway than the manager with formal decision authority.

5. **Forgetting to update the map.** A stale power map is worse than no map. Update after every meaningful interaction.

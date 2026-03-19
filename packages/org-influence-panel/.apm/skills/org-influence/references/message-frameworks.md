# Message Construction Frameworks

Practical reference for crafting precise messages in organizational influence scenarios.

## Message Variant Methodology

Always produce 2-3 variants for important messages. Each variant takes a different approach. Name them so you can discuss trade-offs.

### The Questioner

Leads with questions that converge on your position without stating it.

**When to use:** NIH risk is Medium+. The audience is in defend mode. You need them to arrive at the conclusion themselves.

**Structure:** Observation about their challenge → Question that highlights a gap → Offer to explore together.

**Example:**
> "The resolution ordering problem you described is really interesting — have you run into cases where transitive dependencies create cycles? That was one of the non-obvious challenges we hit. Curious how you're thinking about it."

### The Contributor

Adds technical depth that demonstrates expertise without claiming solutions.

**When to use:** Public threads where you want to establish credibility. When the audience values technical substance.

**Structure:** Specific technical insight → Evidence or experience → Open-ended exploration.

**Example:**
> "One thing worth considering with the graph traversal approach: memoization of subgraph results can cut resolution time by 10x on deep trees, but it introduces cache invalidation complexity when any node updates. We found the sweet spot was scoping the cache to the current resolution session rather than persisting it."

### The Connector

Links people and ideas, positioning yourself as a hub without claiming ownership.

**When to use:** When the audience is fragmented. When you want to build social capital. When direct advocacy would trigger NIH.

**Structure:** Reference to Person A's work → Connection to Person B's challenge → Suggestion to connect.

**Example:**
> "This reminds me of what @personA was exploring around dependency materialization — they hit a similar edge case with nested resolution. Might be worth syncing — I think there's a lot of overlap in the problem space."

## Word-Level Precision Rules

Individual words carry more weight than most people realize. Choose deliberately.

### Framing Words

| Word/Phrase | Effect | Use When |
|-------------|--------|----------|
| "btw" | Casual anchor. Defuses formality and reduces lobbying perception. | Introducing your key point as a secondary observation. Private channels. |
| "non-obvious" | Anchors fear of unknown unknowns. Makes the listener want to hear more. | Describing challenges you've navigated. Signaling depth of experience. |
| "love it" | Authentic enthusiasm signal. Builds relationship. | Reacting to someone else's idea. Once per thread maximum — overuse dilutes it. |
| "key insight" | Elevates someone else's contribution. Relationship investment. | Attributing a breakthrough to the other party, even if you guided them there. |
| "fwiw" | Low-pressure framing. "Take it or leave it." | Offering an opinion without pushing. |
| "curious" | Signals genuine interest, not interrogation. | Asking questions in public threads. |

### Collaborative vs. Possessive Language

| Avoid (Possessive/Claiming) | Use Instead (Collaborative/Offering) |
|------------------------------|--------------------------------------|
| "We've got a solution" | "We've had some experience with this" |
| "We've found the answer" | "They've surfaced an interesting pattern" |
| "What we've built" | "What we've learned" |
| "Our approach handles this" | "One approach that's worked" |
| "You should use X" | "X might be worth exploring" |
| "We already solved this" | "We ran into something similar" |

### Register Signals

| Register | Key Phrases | When |
|----------|-------------|------|
| **Subordinate** | "Happy to support," "if it's useful," "no pressure" | You're the outsider. NIH risk is high. Building initial trust. |
| **Peer** | "Would love to," "let's explore," "I think we could" | Established credibility. Mutual respect exists. |
| **Expert** | "In our experience," "one pattern that works," "the trade-off is" | Public threads. Demonstrating domain knowledge. |
| **Casual** | "btw," "fwiw," "just a thought" | DMs. Low-stakes observations. Relationship maintenance. |

## Channel-Specific Templates

### Public Thread Opening

**Goal:** Establish credibility and create an opening for deeper engagement.

**Template:**
```
[Specific technical observation about the topic]

[Question that demonstrates deep understanding]

[Brief mention of relevant experience, framed as learning not building]

[Open offer: "Happy to dig into this more if useful."]
```

**Example:**
> "The challenge with lazy resolution in deep dependency trees is that you don't know the full cost until you're committed to the path. Have you considered bounded lookahead as a middle ground?
>
> We explored this space pretty extensively — the trade-offs between eager and lazy get really interesting past depth 5. Happy to share what we learned if it's relevant."

### Private DM Structure

**Goal:** Build relationship and create a path to deeper collaboration.

**Template:**
```
[Relationship opener — reference a specific thing they said/did]

[Genuine question about their work or perspective]

[Meeting ask — specific, low-commitment, easy to say yes to]

[Optional casual aside — traction info or context, placed AFTER the ask]
```

**Example:**
> "Hey — really liked your point about resolution ordering in that thread. The cycle detection angle is one most people skip over.
>
> Would you be up for a quick 20-min chat? I'd love to understand more about the constraints you're working with.
>
> btw, we've been seeing some similar patterns come up in a few other contexts — might be useful background for what you're building."

### Follow-Up After Silence

**Goal:** Re-engage without pressure or guilt.

**Template:**
```
[New value add — a new insight, link, or observation related to their work]

[NO reference to your previous message]

[NO "did you see...?" or "following up on..."]
```

**Example:**
> "Saw this paper on incremental graph resolution that reminded me of the problem you described — the bounded memoization approach in Section 3 is clever. Thought you might find it interesting."

**Why it works:** You're providing value, not applying pressure. If they're interested, they'll engage. If not, you've deposited social capital without demanding a withdrawal.

## Anti-Pattern Checklist

Run through this before sending any important message.

### Content Checks

- [ ] **Does any sentence start with "[Your Tool/Team] already..."?** Rewrite. This triggers NIH instantly.
- [ ] **Am I using my vocabulary or their vocabulary?** Translate. See [NIH Prevention Playbook](nih-prevention.md) for the vocabulary mapping technique.
- [ ] **Is there possessive language?** ("our solution," "our approach," "what we built"). Swap to neutral framing.
- [ ] **Am I listing features or solving their stated problem?** Feature lists read as sales pitches. Solve the specific problem they described.
- [ ] **Could a hostile reader interpret this as a sales pitch?** If yes, rewrite from their perspective.

### Channel Checks

- [ ] **Is this the right channel for this level of specificity?** Product details belong in DMs, not public threads.
- [ ] **Am I the right person to send this?** Sometimes an ally or a neutral third party is more effective.
- [ ] **Is this the right time?** Check the thread energy. If the conversation has moved on, don't drag it back.

### Tone Checks

- [ ] **Does my message match the thread's energy?** Don't bring formal energy to a casual thread or vice versa.
- [ ] **Am I responding to what they said or what I want to say?** Always respond to them first, then bridge to your point.
- [ ] **Is my message proportional?** A three-paragraph response to a one-line question feels heavy. Match their energy.

## Closing Construction

How you end a message sets the expectation for what happens next.

| Closing | Positioning | Effect |
|---------|-------------|--------|
| "Happy to [verb]" | Subordinate, offering | Low pressure. Ball is in their court. Good for first contact. |
| "Would love to [verb]" | Peer, enthusiastic | Signals genuine interest at equal standing. |
| "Let me know if [condition]" | Available but not pushing | Clean exit. No pressure. Easy for them to re-engage later. |
| "What do you think about [specific thing]?" | Conversational, question | Keeps the thread alive. Gives the other party control of direction. |
| "Anyway, just a thought." | Ultra-casual, low commitment | Maximum deniability. Use after planting an important seed. |

### Closings to Avoid

| Closing | Problem |
|---------|---------|
| "Let me know what you decide" | Implies they owe you a response. |
| "Looking forward to hearing back" | Pressure disguised as politeness. |
| "Thoughts?" (alone) | Demands engagement. Feels like a homework assignment. |
| "Just following up" | Signals impatience. Feels like being chased. |

## Putting It All Together

For any important message:

1. Choose a variant approach (Questioner, Contributor, or Connector).
2. Draft using word-level precision rules.
3. Select the appropriate register and channel template.
4. Run the anti-pattern checklist.
5. Craft the closing based on your desired positioning.
6. Read it once from the recipient's perspective — especially from a hostile reading.
7. If in doubt, sleep on it. The cost of sending a bad message is always higher than the cost of waiting a day.

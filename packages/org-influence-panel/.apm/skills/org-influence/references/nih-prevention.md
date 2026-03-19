# NIH Prevention Playbook

A practical guide for detecting, scoring, and defusing Not Invented Here syndrome in organizational influence scenarios.

## NIH Trigger Taxonomy

These actions trigger NIH resistance. Know them so you can avoid them.

### High-Risk Triggers

| Trigger | Why It Causes Resistance | Example |
|---------|-------------------------|---------|
| **Claiming prior art** | Implies their problem is already solved and they missed it. | "We already built this — you should use ours." |
| **Feature-listing in their thread** | Reads as a sales pitch in someone else's space. | Replying to their RFC with a bullet list of your tool's capabilities. |
| **Using your vocabulary** | Signals you're promoting your thing, not solving their problem. | Saying "package" when they say "context primitive." |
| **Ally over-advocacy** | Third-party promotion feels orchestrated and inauthentic. | Your teammate enthusiastically recommending your tool in every thread. |
| **Leading with capabilities** | "Look what we can do" instead of "what do you need?" | Opening with a demo instead of asking about their requirements. |
| **Demonstrating completeness** | A finished solution threatens their autonomy more than expertise does. | Showing a polished product when they expected a conversation. |

### Subtle Triggers (Easy to Miss)

- **Naming your tool in public threads.** Even a casual mention creates a "product vs. product" frame.
- **Linking to your repo unprompted.** Feels like dropping a business card.
- **Using "we" to mean your team** when the thread involves multiple teams. Sounds exclusionary.
- **Responding too fast** with too much detail. Implies you were waiting to pitch.
- **Possessive language.** "Our approach," "our solution," "what we've built." Swap to "one approach," "an option," "what we've learned."

## NIH Risk Scoring

Score the risk before choosing your approach.

| Level | Criteria | Strategy Shift |
|-------|----------|---------------|
| **Low** | No overlap with existing work. Fresh topic. No one has a stake. | Normal technical discussion. Can reference prior work directly. |
| **Medium** | Some conceptual overlap. No one has publicly committed to an alternative. Early stage. | Lead with questions. Frame as "lessons learned." Avoid product names in public. |
| **High** | Direct overlap with another team's work. They've invested publicly (RFCs, blog posts, demos). | Zero product mentions in public. Pure expertise demonstration. All specifics go through private channels. |
| **Critical** | Ego and reputation stakes. Competing proposals exist. Public positions taken. People have been promoted or evaluated based on the competing work. | Offer co-authorship. Let them lead. Subordinate your positioning. Exercise patience measured in weeks, not days. |

### Scoring Checklist

Ask these questions to determine your risk level:

- [ ] Does your proposal overlap with another team's stated scope? (+1 if yes)
- [ ] Has the other team published artifacts about their approach? (+1 if yes)
- [ ] Are there public threads where people have taken positions? (+1 if yes)
- [ ] Has anyone been promoted, praised, or recognized for the competing work? (+1 if yes)
- [ ] Is there a "build vs. adopt" tension in the org? (+1 if yes)
- [ ] Has the topic come up before and been rejected or tabled? (+1 if yes)

Score: 0 = Low, 1-2 = Medium, 3-4 = High, 5-6 = Critical.

## Defusal Protocols by Risk Level

### Low Risk: Standard Engagement

- Reference your prior work directly. "We ran into this too — here's what worked."
- Share artifacts openly (docs, code, examples).
- Use your own vocabulary; there's no territorial conflict.
- Move at normal conversational pace.

### Medium Risk: Question-Led Approach

- **Lead with questions, not answers.** "What constraints are you working with?" before "Here's what we found."
- **Frame as lessons learned.** "We went through a similar exploration — happy to share what we learned" instead of "We built a solution."
- **Avoid product names in public.** Describe concepts, not tools.
- **Let them ask.** If they want details about your work, they'll ask. Wait for the invitation.

### High Risk: Expertise-Only Mode

- **Zero product mentions in public threads.** You are an expert contributor, not a product advocate.
- **Demonstrate expertise, not solutions.** Share knowledge about the problem domain, not your implementation.
- **Private channel for specifics.** Any discussion of your actual work happens in DMs or 1:1 meetings.
- **Elevate their work.** Find genuine things to praise in their approach. "I like how you've handled [X] — that's a non-obvious design choice."
- **Ask questions whose answers converge on your position.** "Have you considered how [edge case] would work?" when you know your approach handles it well.

### Critical Risk: Subordinate & Co-Author

- **Offer co-authorship.** "Would it help if we drafted this together?" makes it a joint effort.
- **Let them lead.** They set the direction, you provide input. Even if your idea is further along.
- **Subordinate positioning.** "Happy to support however is useful" not "We should collaborate."
- **Exercise patience.** This will take weeks. Premature pushing will set you back months.
- **Build the relationship first.** Multiple positive interactions before any substantive proposal.
- **Accept partial outcomes.** Getting 60% of what you wanted through their framing is better than getting 0% through yours.

## The Vocabulary Translation Technique

Map your concepts to their language. This is not deception — it's meeting people where they are.

| Your Term | Their Likely Term | Why It Matters |
|-----------|------------------|---------------|
| Package | Context primitive, module, bundle | "Package" may signal a specific ecosystem they don't identify with. |
| Install | Resolve, fetch, acquire | "Install" implies a product with an installer. |
| Lockfile | Resolution graph, dependency manifest | "Lockfile" is implementation-specific. |
| Compile | Materialize, render, generate | "Compile" implies your build system, not their workflow. |
| Config | Specification, definition, declaration | "Config" can sound like product configuration. |

**How to translate:** Read their RFCs, issues, and threads. Note the exact words they use for concepts. Adopt those words in your public communication. In private, you can use any vocabulary — translation is a public-channel technique.

## The "Casual Aside" Technique

Introduce important information as an afterthought to reduce perceived lobbying intensity.

**Structure:** [Main point about their topic] + "btw" + [Your key information framed casually]

**Example:**
> "That edge case around resolution ordering is really tricky — we spent a while on something similar. btw, if it's useful, happy to walk through what we learned about the dependency graph approach. No pressure either way."

**Why it works:** The "btw" signals "this isn't the main thing I wanted to say," which reduces the feeling that you're pushing an agenda. The "no pressure either way" gives them an easy out.

**When NOT to use it:** Don't use the casual aside for critical information, formal proposals, or when the stakes are high. It's a private-channel and low-medium risk technique only.

## Ally Management

Your allies can help or hurt. Calibrate their advocacy.

### When to Amplify

- When the ally has independent credibility on the topic (not just loyalty to you).
- When the thread needs a second voice to show breadth of support.
- When the ally can speak to aspects you can't (different team perspective, different use case).

### When to Ask Them to Pause

- When the thread has more of "your side" than "their side" speaking. Imbalance looks orchestrated.
- When the ally is being more aggressive than you would be. "Hey, I think we should let the thread breathe a bit."
- When the ally is using your vocabulary instead of the audience's vocabulary.
- When one person is doing all the supporting. Spread support across multiple people or let it come organically.

### The Ally Briefing

Before a critical thread or meeting, align with allies on:
- What points to make and what to avoid
- Whose vocabulary to use
- How much to push vs. let the thread develop
- When to stop (agree on a signal or a "we've made our point" threshold)

## Recovery from NIH Triggers

If you've already triggered NIH resistance, these steps can help recover:

1. **Stop immediately.** Don't try to fix it in the same thread. Let the thread cool.
2. **Acknowledge privately.** DM the person: "I think I came on too strong in that thread — sorry about that."
3. **Reset in a new context.** Find a different topic where you can be genuinely helpful without any agenda. Rebuild trust.
4. **Slow down your timeline.** Whatever you thought would take a week now takes a month. Adjust expectations.
5. **Let them re-engage on their terms.** Don't follow up on the original topic until they bring it up. If they don't, find a new angle months later.
6. **Debrief with your allies.** Make sure they also recalibrate — an ally pushing after you've pulled back sends mixed signals.

Recovery is slow. Prevention is always cheaper.

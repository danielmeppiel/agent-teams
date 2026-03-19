# org-influence-panel

Strategic advisory panel for navigating organizational influence in matrixed organizations.

## What's in the box

Three expert agents and one procedural skill for driving cross-team conversations where product, engineering, and strategy intersect.

### Agents

| Agent | Domain | When to use |
|-------|--------|-------------|
| **Yael** | Org Influence | Stakeholder mapping, NIH prevention, power dynamics, internal politics |
| **Marcus** | GTM Strategy | Market positioning, adoption narratives, competitive framing, build-vs-buy |
| **Rin** | Persuasion | Message crafting, linguistic precision, channel strategy, audience calibration |

### Skill

**org-influence** — Procedural framework for driving conversations in matrixed organizations. Covers situation assessment, power dynamics analysis, NIH risk evaluation, channel strategy, message architecture, and timing.

## Install

```bash
apm install danielmeppiel/org-influence-panel
```

## Usage

After installation, invoke agents directly in your AI coding tool:

- `@yael` — Get organizational influence advice
- `@marcus` — Get GTM and positioning strategy
- `@rin` — Get message crafting and persuasion advice

The `org-influence` skill activates automatically when you ask for advice on driving conversations, navigating politics, or influencing decisions in a matrixed organization.

## Architecture

Built following [PROSE constraints](https://danielmeppiel.github.io/awesome-ai-native/docs/prose/):

- **Progressive Disclosure**: Skill body stays focused; deep frameworks live in `references/`
- **Reduced Scope**: Each agent is a focused specialist
- **Orchestrated Composition**: Agents are composable — use one or combine perspectives
- **Safety Boundaries**: Agents advise but don't act on your behalf
- **Explicit Hierarchy**: Skill provides procedure; agents provide expert lens

## License

MIT

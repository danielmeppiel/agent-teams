# skill-agent-teams

Meta-skill that teaches agents how to design and build **agent team packages** — composable `.agent.md` subagents orchestrated by a `SKILL.md` deliberation protocol.

## What this teaches

When an agent loads this skill, it learns the complete methodology for:

- **Team composition** — how to decide which expert agents a team needs
- **Agent persona design** — writing `.agent.md` files with clear identity, analytical frameworks, and structured output
- **Orchestration authoring** — building a `SKILL.md` that runs multi-round deliberation across the panel
- **PROSE compliance** — progressive disclosure, reduced scope, orchestrated composition
- **APM packaging** — structuring the result for distribution via APM

## Install

```bash
apm install danielmeppiel/skill-agent-teams
```

## Usage

Once installed, ask your agent to:

> "Build me an agent team for [domain]"
> "Create a panel of experts that can analyze [problem]"
> "Design a multi-agent deliberation system for [use case]"

The skill activates automatically and walks the agent through team design, agent authoring, orchestration, and packaging.

## Example teams you can build

| Team | Agents | Purpose |
|------|--------|---------|
| Org influence | Analyst + Strategist + Craftsperson | Navigate organizational dynamics |
| Architecture review | Analyst + Red-Teamer + Integrator | Evaluate system design decisions |
| Product launch | Strategist + Craftsperson + Red-Teamer | Plan and de-risk a product launch |

## References

- [PROSE Framework](https://danielmeppiel.github.io/awesome-ai-native/docs/prose/) — the constraint system for agent skill design
- [Agent Skills Specification](https://agentskills.io/specification) — the open spec for SKILL.md files
- [APM — Agent Package Manager](https://github.com/microsoft/apm) — package distribution

## License

MIT

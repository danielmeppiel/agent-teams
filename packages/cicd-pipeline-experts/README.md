# cicd-pipeline-experts

APM package containing expert panel agents for CI/CD pipeline architecture, reliability assessment, and security hardening. Designed for structured, multi-perspective analysis of GitHub Actions workflows.

## Contents

### Agents

| Agent | Role |
|---|---|
| `product-strategy` | Evaluates whether CI/CD test gates align with product UVPs and enterprise confidence requirements. |
| `release-reliability` | Quantifies blast radius of test failures, calculates false-negative rates, and designs test pyramids. |
| `supply-chain-security` | Threat-models CI/CD pipelines for secret exposure, fork PR security, and supply chain attack vectors. |

### Skills

| Skill | Purpose |
|---|---|
| `cicd-planning` | Orchestrates the expert panel to produce structured CI/CD optimization plans with phased implementation checklists. |

## Installation

```bash
apm install danielmeppiel/cicd-pipeline-experts
```

## Usage

The `cicd-planning` skill activates automatically during CI/CD planning tasks — pipeline optimization, test gate evaluation, release reliability assessment, or supply chain hardening.

Each agent can also be activated independently via its description trigger in your AI-assisted workflow.

## Structure

```
.apm/
  agents/
    product-strategy.agent.md
    release-reliability.agent.md
    supply-chain-security.agent.md
  skills/
    cicd-planning/
      SKILL.md
```

## License

MIT

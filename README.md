# railbook-docs

Project documentation, agent skill files, and implementation reference for the RailBook platform.

## Contents

```
agents/
  supervisor/SKILL.md         # Supervisor Agent — orchestration, DoD gates, sprint cadence
  architect/SKILL.md          # Architect Agent — AWS CDK, VPC, IAM, observability
  ui-developer/SKILL.md       # UI Developer Agent — Next.js, Tailwind, components, a11y
  backend-developer/SKILL.md  # Backend Developer Agent — TypeScript, Lambdas, Redis, Zod
  ux-reviewer/SKILL.md        # UX Reviewer Agent — Nielsen heuristics, design tokens, a11y
  tester/SKILL.md             # Tester Agent — Playwright, Jest, k6, axe, CI gates

week1/
  AGENT_CONTRACTS.md          # Agent contracts, communication protocol, branch strategy, Phase 1 DoD

NEXTJS_CONCEPTS.md            # Next.js App Router key concepts guide (quick reference)
COMPETITOR_UI_ANALYSIS.md     # UI analysis: Trainline, Eurail, Rail Europe, Omio
```

## How to use the SKILL files

Each SKILL.md defines **trigger conditions** — phrases that activate that agent in a Claude conversation. When you prefix a request with the agent name (e.g. "hey @BackendDeveloper"), reference the SKILL.md to give Claude the full context it needs.

## Related repos

| Repo | Contents |
|---|---|
| `railbook-infrastructure` | AWS CDK stacks (Architect Agent) |
| `railbook-backend` | TypeScript monorepo — API client, middleware, Lambda handlers |
| `railbook-web` | Next.js 16 frontend |
| `railbook-docs` | This repo — documentation and agent skills |

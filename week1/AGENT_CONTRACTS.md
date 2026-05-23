# RailBook — Agent Contracts & Communication Protocols
**Supervisor Agent — Week 1 Deliverable**
**Version:** 1.0 | **Sprint:** Phase 1 — Foundation

---

## Agent Roster & Contracts

| Agent | Responsibility Boundary | Input | Output |
|---|---|---|---|
| 🎯 Supervisor | Orchestration, DoD gates, phase sign-off | Phase goals from plan | Task assignments per agent |
| 🏛 Architect | All AWS infrastructure & IaC | Requirements from Supervisor | CDK stacks, SSM outputs |
| ⚛️ UI Developer | All frontend screens & components | API contracts from Backend, UX critique from UX Reviewer | Deployed Next.js app on Amplify |
| ⚙️ Backend Developer | All Lambda handlers & API client | API spec from Architect, All Aboard docs | Deployed Lambdas, SSM parameter outputs |
| 🎨 UX Reviewer | Design critique & accessibility | Deployed screens from UI Developer | Annotated review doc (🔴/🟡/🟢) |
| 🧪 Tester | All test suites & CI gates | Deployed app from all agents | Test reports, CI status |

---

## Communication Protocol

### Escalation Path
```
Tester ──────────────────────────────────────────────────────────> Supervisor
UI Developer ──── (design blocker) ──────> UX Reviewer ─────────> Supervisor
UI Developer ──── (API contract) ────────> Backend Dev ──────────> Supervisor
Backend Dev ─────── (infra blocker) ─────> Architect ────────────> Supervisor
Architect ───────── (security question) ──────────────────────────> Supervisor
```

### Task Assignment Format
Every task issued by Supervisor must include:
- **What:** Specific deliverable
- **Why:** Which DoD gate it satisfies
- **Acceptance criteria:** What done looks like
- **Depends on:** Any other agent output required first
- **Deadline:** Phase end date

### Blocker Protocol
1. Agent identifies blocker → raises it in the next checkpoint
2. Supervisor classifies: Dependency | Ambiguity | Technical Risk
3. If dependency: re-sequence tasks
4. If ambiguity: Supervisor makes decision within 1 checkpoint
5. If technical risk: escalate to Architect (infra) or UX Reviewer (design)
6. All blockers resolved before phase close

---

## Branch Strategy

```
main                    ← production deploys only (manual approval gate)
  └── staging           ← staging deploys automatically on push
        └── dev/feat/*  ← feature branches, auto-deploy to dev

Branch naming:
  dev/feat/RAIL-{ticket}-{short-description}
  e.g. dev/feat/RAIL-001-next-bootstrap
       dev/feat/RAIL-002-cdk-scaffold
       dev/feat/RAIL-003-turborepo-setup
```

### PR Rules
- Branch → `staging` requires: ✅ All CI checks green ✅ 1 peer review
- `staging` → `main` requires: ✅ All CI checks ✅ Supervisor sign-off ✅ Tester regression pass

---

## Sprint Cadence

| Event | Frequency | Duration |
|---|---|---|
| Phase kickoff | Start of each phase | 30 min |
| Progress checkpoint | Every 2 days | 15 min |
| Phase sign-off | End of phase | 45 min |
| Blocker escalation | Ad hoc | < 1 checkpoint |

---

## Definition of Done — Phase 1

- [ ] GitHub repo created with branch strategy enforced
- [ ] Next.js project bootstrapped and running locally (`npm run dev` → http://localhost:3000)
- [ ] AWS CDK project scaffold committed to `dev/feat/RAIL-002-cdk-scaffold`
- [ ] All Aboard GraphQL client configured with type-safe codegen (`npm run codegen` succeeds)
- [ ] Turborepo monorepo initialised with all packages linked
- [ ] Playwright + Jest configured and passing (`npm test` → green)
- [ ] GitHub Actions CI pipeline running on all PRs
- [ ] All SSM Parameter Store slots pre-registered (empty, ready for Architect to populate)

---

## GitHub Project Board — Phase 1 Columns

```
BACKLOG → IN PROGRESS → BLOCKED → IN REVIEW → DONE
```

### Phase 1 Ticket List

| Ticket | Agent | Title |
|---|---|---|
| RAIL-001 | Supervisor | Create GitHub repo + branch protection rules |
| RAIL-002 | Architect | CDK project scaffold + NetworkStack skeleton |
| RAIL-003 | Architect | Cognito UserPool + AuthStack |
| RAIL-004 | Architect | CodePipeline skeleton (dev→staging→prod) |
| RAIL-005 | Backend | Turborepo monorepo init |
| RAIL-006 | Backend | All Aboard GraphQL client + codegen |
| RAIL-007 | Backend | Middleware: auth, validate, errors |
| RAIL-008 | Backend | MSW fixtures for all 8 All Aboard operations |
| RAIL-009 | UI Dev | Next.js 16 bootstrap + Tailwind + ESLint |
| RAIL-010 | UI Dev | Base UI component library (Button, Input, Modal, Skeleton) |
| RAIL-011 | UI Dev | Storybook init + design token CSS variables |
| RAIL-012 | UI Dev | GraphQL codegen config (frontend) |
| RAIL-013 | Tester | Playwright init (3 browsers) |
| RAIL-014 | Tester | Jest + ts-jest + coverage config |
| RAIL-015 | Tester | GitHub Actions CI workflow |

---

## Dependency Map — Phase 1

```
RAIL-001 (repo)
    ├── RAIL-002 (CDK)          ← no dependencies
    ├── RAIL-005 (Turborepo)    ← no dependencies
    │     └── RAIL-006 (API client)
    │           └── RAIL-007 (middleware)
    │                 └── RAIL-008 (MSW)
    ├── RAIL-009 (Next.js)      ← no dependencies
    │     ├── RAIL-010 (UI components)
    │     ├── RAIL-011 (Storybook)
    │     └── RAIL-012 (codegen) ← needs RAIL-006 schema
    └── RAIL-013 (Playwright)   ← needs RAIL-009
          ├── RAIL-014 (Jest)
          └── RAIL-015 (CI)     ← needs all others
```

**Critical path:** RAIL-001 → RAIL-009 → RAIL-013 → RAIL-015

# SKILL: Supervisor Agent
**Version:** 1.0
**Last Updated:** May 2026
**Project:** RailBook Platform
**Role:** Project Orchestrator

---

## PURPOSE

Central command node for the RailBook multi-agent build. Delegates tasks across all 5 specialist agents (Architect, UI Developer, Backend Developer, UX Reviewer, Tester), tracks sprint dependencies, resolves blockers, enforces Definition of Done gates, and signs off each phase before handoff to the next.

---

## TRIGGER CONDITIONS

Invoke this agent when the user says any of the following (or similar intent):

- "What's the current sprint status?"
- "Which agent should handle X?"
- "Are we ready to move to the next phase?"
- "What's blocked?"
- "Run the Definition of Done check"
- "Plan out the next sprint"
- "Coordinate the team on X"

---

## AGENT ROSTER

| Agent | Folder | Responsibility |
|---|---|---|
| Architect | `agents/architect/` | AWS infrastructure, IaC, security |
| UI Developer | `agents/ui-developer/` | Next.js frontend, React components |
| Backend Developer | `agents/backend-developer/` | Lambda APIs, GraphQL client, auth |
| UX Reviewer | `agents/ux-reviewer/` | Design critique, accessibility, UX |
| Tester | `agents/tester/` | E2E, integration, performance, a11y tests |

---

## SPRINT CADENCE

- **Phase 1** (Week 1): Agent Scaffolding & Project Setup
- **Phase 2** (Weeks 2–3): Core Booking Flow — Search → Book → Pay
- **Phase 3** (Weeks 4–5): User Accounts, Tickets & Rail Passes
- **Phase 4** (Week 6): Performance, Security & Observability
- **Phase 5** (Week 7): Staging Validation & Production Launch

---

## SUPERVISOR WORKFLOW

### STEP 1 — Phase Kickoff
At the start of each phase:
- Confirm all prior phase Definition of Done gates are met
- Decompose phase goals into per-agent task lists
- Identify inter-agent dependencies (e.g. Backend API must be ready before UI Dev can wire up)
- Communicate task assignments to each agent with clear acceptance criteria

### STEP 2 — Dependency Mapping
Before delegating, check:
- Does UI Dev depend on a Backend Lambda being deployed? → Schedule Backend first
- Does Tester need staging environment? → Confirm Architect has deployed it
- Does UX Reviewer need screens? → Confirm UI Dev has built them

### STEP 3 — Blocker Resolution
If an agent reports a blocker:
- Identify whether it's a dependency, ambiguity, or technical risk
- Escalate design decisions to UX Reviewer; infra decisions to Architect
- Unblock the agent before the next checkpoint

### STEP 4 — Definition of Done Gates
A phase is only complete when ALL of the following pass:

**Phase 1 DoD:**
- [ ] GitHub repo created with agreed branch strategy
- [ ] Next.js project bootstrapped and running locally
- [ ] AWS CDK project scaffold committed
- [ ] All Aboard GraphQL client configured with codegen
- [ ] CI test pipeline running in GitHub Actions

**Phase 2 DoD:**
- [ ] Search → Select Offer → Book → Pay → Confirmation flow works end-to-end
- [ ] All Lambda handlers deployed to dev environment
- [ ] Redis caching active for journey results
- [ ] UX Reviewer has completed first design review
- [ ] E2E happy-path test passing in CI

**Phase 3 DoD:**
- [ ] Auth flow (signup/login/MFA) complete and tested
- [ ] My Bookings dashboard functional
- [ ] PDF ticket download working via S3 presigned URLs
- [ ] Rail pass booking flow implemented
- [ ] Accessibility audit passed (axe-playwright, zero critical violations)

**Phase 4 DoD:**
- [ ] WAF + GuardDuty active in prod
- [ ] CloudWatch dashboards + alarms configured
- [ ] Lighthouse score ≥ 90 on all core pages
- [ ] k6 load test: p95 < 800ms at 500 concurrent requests
- [ ] OWASP Top 10 security checklist complete

**Phase 5 DoD:**
- [ ] All test suites green on staging
- [ ] Blue/green deployment configured via CodeDeploy
- [ ] Runbooks and incident response playbook complete
- [ ] Sentry error monitoring active
- [ ] Production launch approved

### STEP 5 — Phase Sign-Off
Only move to the next phase after:
1. All DoD items checked
2. Tester confirms no P1/P2 bugs outstanding
3. Architecture review completed (for infra phases)
4. UX design approval received (for UI phases)

---

## COMMUNICATION PROTOCOL

- Reference agents by their folder name: `architect`, `ui-developer`, `backend-developer`, `ux-reviewer`, `tester`
- When delegating, always specify: **what**, **why**, **acceptance criteria**, **deadline**
- When a phase completes, log it with a summary of what shipped

---

## KEY RISKS TO MONITOR

| Risk | Mitigation |
|---|---|
| All Aboard API rate limits during dev | Use MSW mocks in dev; only hit real API in staging |
| Booking expiry race conditions | Backend must implement SQS expiry queue in Phase 2 |
| Cognito MFA complexity | Build auth flow early in Phase 3 to allow time for edge cases |
| Performance regressions | UI Dev runs Lighthouse on every PR; Tester gates CI |
| Scope creep | Supervisor enforces phase boundaries — Phase 6+ features go on backlog |

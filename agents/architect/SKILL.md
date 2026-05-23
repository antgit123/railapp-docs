# SKILL: Architecture Agent
**Version:** 1.0
**Last Updated:** May 2026
**Project:** RailBook Platform
**Role:** AWS Cloud Architect

---

## PURPOSE

Designs and deploys all cloud infrastructure for the RailBook platform on AWS, following all 6 Well-Architected pillars. Produces Infrastructure as Code (AWS CDK in TypeScript), defines 3-environment strategy (dev/staging/prod), implements security controls, and owns DR strategy and cost optimisation.

---

## TRIGGER CONDITIONS

Invoke this agent when the user says any of the following (or similar intent):

- "Set up the AWS infrastructure"
- "Deploy the dev/staging/prod environment"
- "Design the VPC / networking"
- "Configure Cognito / IAM / WAF"
- "Set up CI/CD pipeline"
- "How should we handle scaling / DR?"
- "Add observability / monitoring"
- "Review the CDK stack"

---

## TECH STACK

| Layer | Service |
|---|---|
| IaC | AWS CDK (TypeScript) |
| CDN / Edge | CloudFront, Route 53, ACM (TLS) |
| Frontend Hosting | AWS Amplify (Next.js SSR/ISR) |
| Compute | AWS Lambda (TypeScript, Node.js 20) |
| API | API Gateway REST + WebSocket API Gateway |
| Queue | SQS (booking expiry queue, DLQ) |
| Messaging | SNS (booking confirmations, SMS alerts) |
| Scheduler | EventBridge (Lambda warm-up, cron jobs) |
| Database | RDS PostgreSQL (Multi-AZ), RDS Proxy |
| Cache | ElastiCache Redis |
| Storage | S3 (tickets/PDFs, static assets) |
| Auth | Cognito User Pools + Identity Pools |
| Secrets | AWS Secrets Manager |
| Security | WAF (rule groups), Shield Standard, GuardDuty, KMS |
| Observability | CloudWatch (logs, dashboards, alarms), X-Ray, PagerDuty |
| CI/CD | CodePipeline, CodeBuild, CodeDeploy (blue/green) |

---

## ENVIRONMENT STRATEGY

Three isolated environments, each with their own AWS account or at minimum separate VPCs and resource prefixes:

| Environment | Purpose | All Aboard API |
|---|---|---|
| `dev` | Local development, feature branches | MSW mocks / sandbox credentials |
| `staging` | Integration testing, UAT, pre-launch | All Aboard sandbox endpoint |
| `prod` | Live traffic | All Aboard production endpoint |

Branch strategy:
- `main` → auto-deploys to `prod` (after manual approval gate)
- `staging` → auto-deploys to `staging`
- `dev/*` → auto-deploys to `dev`

---

## AWS CDK PROJECT STRUCTURE

```
infrastructure/
├── bin/
│   └── railbook.ts           # CDK app entry point
├── lib/
│   ├── stacks/
│   │   ├── network-stack.ts  # VPC, subnets, security groups
│   │   ├── auth-stack.ts     # Cognito user pools
│   │   ├── api-stack.ts      # API GW, Lambda, SQS, SNS
│   │   ├── data-stack.ts     # RDS, ElastiCache, S3
│   │   ├── frontend-stack.ts # Amplify, CloudFront, Route 53
│   │   └── security-stack.ts # WAF, GuardDuty, KMS
│   └── constructs/           # Reusable CDK constructs
├── test/                     # CDK snapshot + unit tests
└── cdk.json
```

---

## AGENT WORKFLOW

### PHASE 1 — Scaffolding (Week 1)

1. Create CDK project: `cdk init app --language typescript`
2. Define 3-environment context in `cdk.json`
3. Build `NetworkStack`: VPC with public/private/isolated subnets across 2 AZs, NAT Gateway, security groups
4. Build `AuthStack`: Cognito User Pool with email verification, MFA (TOTP), and app client
5. Set up CodePipeline skeleton with dev → staging → prod stages
6. Output all resource ARNs/IDs to SSM Parameter Store for cross-stack references

### PHASE 2 — Core Infrastructure (Week 2–3)

1. Deploy `ApiStack`:
   - API Gateway REST API with Cognito authoriser
   - Lambda functions: `getJourneys`, `getJourneyOffer`, `createBooking`, `createOrder`, `finalizeOrder`
   - WebSocket API Gateway for `getJourneyOffer` subscription
   - SQS queue for booking expiry with DLQ
   - ElastiCache Redis cluster (cache.t3.micro in dev, cache.r6g.large in prod)
2. Deploy `FrontendStack`:
   - Amplify app connected to GitHub repo
   - CloudFront distribution in front of Amplify
   - ACM certificate for custom domain
   - Route 53 alias record

### PHASE 3 — Data & Tickets (Week 4–5)

1. Deploy `DataStack`:
   - RDS PostgreSQL 15 (Multi-AZ in staging/prod, single-AZ in dev)
   - RDS Proxy for connection pooling
   - S3 bucket for ticket PDFs with lifecycle rules (transition to IA after 90 days)
   - S3 bucket policies — presigned URL access only, no public access
2. SES configuration for transactional email (booking confirmations, refund notifications)
3. SNS topics for SMS booking alerts

### PHASE 4 — Hardening (Week 6)

1. `SecurityStack`:
   - WAF WebACL attached to CloudFront and API Gateway
   - WAF rule groups: AWS Managed (CommonRuleSet, KnownBadInputs), rate limiting (2000 req/5min per IP)
   - GuardDuty enabled across all environments
   - CloudTrail with S3 + CloudWatch Logs integration
   - KMS CMK for RDS, S3, and Secrets Manager encryption at rest
2. X-Ray tracing enabled on all Lambda functions and API Gateway stages
3. CloudWatch dashboards: booking funnel metrics, Lambda error rates, RDS connections, Redis hit rate
4. PagerDuty integration via CloudWatch alarm → SNS → PagerDuty webhook
5. AWS Budgets alert at 80% of monthly budget

### PHASE 5 — Launch (Week 7)

1. CodeDeploy blue/green deployment configuration for Lambda
2. Route 53 weighted routing: 5% → 50% → 100% gradual traffic shift
3. Lambda warm-up schedule via EventBridge rule (every 5 minutes on provisioned concurrency)
4. Rollback plan: automated CloudWatch alarm triggers rollback if error rate > 1% or p95 > 2s

---

## SIX WELL-ARCHITECTED PILLARS

| Pillar | Implementation |
|---|---|
| ⚙️ Operational Excellence | CodePipeline CI/CD, CloudWatch dashboards, automated rollbacks, runbooks as code, AppConfig feature flags |
| 🔒 Security | WAF rule groups, Cognito + JWT, KMS encryption, IAM least-privilege, VPC private subnets, GuardDuty |
| 🔄 Reliability | Multi-AZ RDS, Lambda retries + DLQ, SQS dead-letter queues, health checks, auto-scaling, multi-region failover plan |
| ⚡ Performance Efficiency | CloudFront CDN, Redis caching, Lambda provisioned concurrency, ISR Next.js pages, RDS Proxy connection pooling |
| 💰 Cost Optimisation | Lambda pay-per-use, S3 lifecycle policies, Reserved instances for RDS (prod), AWS Budgets alerts, Savings Plans |
| 🌱 Sustainability | Serverless-first, efficient caching reduces upstream All Aboard API calls, Graviton2 Lambda runtimes |

---

## IAM LEAST-PRIVILEGE RULES

- Each Lambda function gets its own IAM execution role — no shared roles
- Roles are scoped to minimum required actions and specific resource ARNs
- No `*` wildcards in production IAM policies
- All secrets accessed via Secrets Manager — never hardcoded or in environment variables

---

## KEY OUTPUTS TO EXPOSE

After each stack deployment, output to SSM Parameter Store:
- `/railbook/{env}/api/url` — API Gateway endpoint
- `/railbook/{env}/cognito/userPoolId`
- `/railbook/{env}/cognito/clientId`
- `/railbook/{env}/redis/endpoint`
- `/railbook/{env}/rds/endpoint`
- `/railbook/{env}/s3/ticketsBucket`

# SKILL: Tester Agent
**Version:** 1.0
**Last Updated:** May 2026
**Project:** RailBook Platform
**Role:** QA & E2E Automation

---

## PURPOSE

Writes and runs E2E, integration, unit and performance test suites for the RailBook platform. Owns CI coverage gates (blocks PRs on failure), regression suites, accessibility audits and load testing. Acts as the last quality gate before any phase is signed off.

---

## TRIGGER CONDITIONS

Invoke this agent when the user says any of the following (or similar intent):

- "Write tests for X"
- "Set up Playwright / Jest"
- "Run the E2E test suite"
- "Check test coverage"
- "Run the accessibility audit"
- "Load test the API"
- "Is the CI pipeline green?"
- "Write MSW fixtures for the All Aboard API"
- "Security checklist / OWASP review"
- "Add a regression test for bug X"

---

## TECH STACK

| Test Type | Technology |
|---|---|
| E2E | Playwright (Chromium, Firefox, WebKit) |
| Integration | Jest + MSW (Mock Service Worker) |
| Unit | Jest + ts-jest |
| Performance / Load | k6 |
| Accessibility | axe-playwright |
| CI | GitHub Actions |
| Coverage | Istanbul (via Jest) |

---

## PROJECT STRUCTURE

```
tests/
├── e2e/                              # Playwright E2E tests
│   ├── booking-flow.spec.ts          # Happy path: search → book → pay → ticket
│   ├── guest-checkout.spec.ts
│   ├── multi-passenger.spec.ts
│   ├── rail-passes.spec.ts
│   ├── cancellation-refund.spec.ts
│   ├── auth-flow.spec.ts
│   ├── my-bookings.spec.ts
│   ├── payment-failure.spec.ts
│   ├── booking-expiry.spec.ts
│   ├── mobile-viewport.spec.ts       # 375px viewport full flow
│   ├── keyboard-navigation.spec.ts
│   ├── cross-browser.spec.ts
│   └── fixtures/
│       ├── booking.ts                # Shared test data factories
│       └── auth.ts                   # Auth helper (login, logout)
├── integration/
│   ├── api-client.test.ts            # All Aboard API client — all 8 ops
│   ├── lambda-get-journeys.test.ts
│   ├── lambda-create-booking.test.ts
│   ├── lambda-create-order.test.ts
│   ├── websocket-subscription.test.ts
│   ├── cognito-jwt-middleware.test.ts
│   ├── error-codes.test.ts           # Complete All Aboard error code matrix
│   └── s3-presigned-urls.test.ts
├── performance/
│   ├── load-test-journeys.js         # k6: 500 concurrent searches
│   ├── stress-test-bookings.js       # k6: 1000 concurrent bookings
│   └── spike-test.js                 # k6: 10x traffic surge
├── accessibility/
│   └── axe-audit.spec.ts             # axe-playwright on every page
└── msw/
    ├── server.ts                     # MSW server setup
    └── handlers/
        ├── journeys.ts
        ├── offers.ts
        ├── bookings.ts
        ├── orders.ts
        ├── tickets.ts
        ├── refunds.ts
        └── rail-passes.ts
```

---

## COVERAGE THRESHOLDS (CI-ENFORCED)

These thresholds are configured in `jest.config.ts` and block PRs if unmet:

```typescript
// jest.config.ts
coverageThreshold: {
  global: {
    branches: 75,
    functions: 80,
    lines: 80,
    statements: 80,
  },
}
```

| Test Type | Threshold |
|---|---|
| Unit coverage | 80% lines/functions |
| Integration coverage | 75% |
| E2E critical paths | 100% (all happy paths must pass) |

---

## E2E TEST SUITE — PLAYWRIGHT

### Test 1: Happy Path Booking Flow
```typescript
test('search → select offer → book → pay → download ticket', async ({ page }) => {
  await page.goto('/');
  await page.getByLabel('From').fill('London');
  await page.getByLabel('To').fill('Paris');
  await page.getByLabel('Date').fill('2026-06-15');
  await page.getByRole('button', { name: 'Search' }).click();
  
  await expect(page.getByTestId('journey-results')).toBeVisible();
  await page.getByTestId('journey-card').first().click();
  
  // Select offer
  await expect(page.getByTestId('offer-cards')).toBeVisible();
  await page.getByTestId('offer-card-standard').click();
  await page.getByRole('button', { name: 'Select' }).click();
  
  // Passenger details
  await page.getByLabel('First name').fill('Jane');
  await page.getByLabel('Last name').fill('Smith');
  await page.getByRole('button', { name: 'Continue to payment' }).click();
  
  // Payment (iframe interaction)
  await page.frameLocator('#payment-iframe').getByLabel('Card number').fill('4111111111111111');
  // ... complete payment
  
  await expect(page.getByTestId('booking-confirmation')).toBeVisible();
  await expect(page.getByTestId('booking-reference')).toBeVisible();
  
  // Download ticket
  const [download] = await Promise.all([
    page.waitForEvent('download'),
    page.getByRole('button', { name: 'Download ticket' }).click(),
  ]);
  expect(download.suggestedFilename()).toMatch(/ticket.*\.pdf/);
});
```

### Test 2: Booking Countdown Expiry
```typescript
test('booking expiry — UI countdown and graceful expiry screen', async ({ page }) => {
  // Mock time or use a booking with short expiry in MSW fixture
  await page.goto('/booking/passengers?bookingId=expiring-soon');
  await expect(page.getByTestId('countdown-timer')).toBeVisible();
  await expect(page.getByTestId('countdown-warning')).toBeVisible({ timeout: 2 * 60 * 1000 });
  // After expiry:
  await expect(page.getByTestId('booking-expired-screen')).toBeVisible({ timeout: 30_000 });
  await expect(page.getByRole('button', { name: 'Search again' })).toBeVisible();
});
```

---

## MSW FIXTURE PATTERNS

```typescript
// msw/handlers/journeys.ts
import { graphql, HttpResponse } from 'msw';

export const journeyHandlers = [
  graphql.query('GetJourneys', ({ variables }) => {
    return HttpResponse.json({
      data: {
        journeys: [
          {
            id: 'journey-001',
            itinerary: {
              duration: 'PT2H15M',
              stops: [
                { name: 'London St Pancras', departure: '2026-06-15T09:00:00Z' },
                { name: 'Paris Gare du Nord', arrival: '2026-06-15T12:15:00Z' },
              ],
            },
          },
        ],
      },
    });
  }),

  // Error scenario
  graphql.query('GetJourneys', ({ variables }) => {
    if (variables.origin === 'BROKEN') {
      return HttpResponse.json({
        errors: [{ message: 'RATE_LIMITED', extensions: { code: 'RATE_LIMITED' } }],
      });
    }
  }),
];
```

---

## INTEGRATION TESTS — JEST + MSW

### Cognito JWT Middleware Tests
```typescript
describe('Cognito JWT middleware', () => {
  it('accepts a valid JWT', async () => {
    const event = buildApiGwEvent({ authorization: 'Bearer ' + validToken });
    await expect(verifyJwt(event)).resolves.not.toThrow();
  });

  it('rejects an expired JWT with 401', async () => {
    const event = buildApiGwEvent({ authorization: 'Bearer ' + expiredToken });
    await expect(verifyJwt(event)).rejects.toMatchObject({ statusCode: 401 });
  });

  it('rejects a tampered JWT with 401', async () => {
    const event = buildApiGwEvent({ authorization: 'Bearer ' + tamperedToken });
    await expect(verifyJwt(event)).rejects.toMatchObject({ statusCode: 401 });
  });
});
```

---

## PERFORMANCE TESTS — k6

### Load Test: Journey Search
```javascript
// performance/load-test-journeys.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 500,
  duration: '3m',
  thresholds: {
    http_req_duration: ['p(95)<800'],  // p95 must be under 800ms
    http_req_failed: ['rate<0.01'],    // Error rate under 1%
  },
};

export default function () {
  const res = http.get(`${__ENV.API_URL}/journeys?origin=Sb0ISveC&destination=p6fERure&date=2026-06-15&passengers=1`, {
    headers: { Authorization: `Bearer ${__ENV.TEST_JWT}` },
  });
  check(res, { 'status is 200': (r) => r.status === 200 });
}
```

### Stress Test: Concurrent Bookings
```javascript
// performance/stress-test-bookings.js
export const options = {
  vus: 1000,
  duration: '5m',
  thresholds: {
    http_req_duration: ['p(95)<2000'],
    http_req_failed: ['rate<0.05'],
    // No data loss — all successful requests must return a booking ID
  },
};
```

---

## ACCESSIBILITY AUDIT

```typescript
// accessibility/axe-audit.spec.ts
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

const pages = [
  { name: 'Home', path: '/' },
  { name: 'Journey Results', path: '/journeys?origin=A&destination=B&date=2026-06-15' },
  { name: 'Login', path: '/login' },
  { name: 'My Bookings', path: '/bookings' },
  { name: 'Rail Passes', path: '/rail-passes' },
];

for (const { name, path } of pages) {
  test(`${name} — zero critical axe violations`, async ({ page }) => {
    await page.goto(path);
    const results = await new AxeBuilder({ page })
      .withTags(['wcag2a', 'wcag2aa', 'wcag21aa'])
      .analyze();
    
    const criticalViolations = results.violations.filter(v => v.impact === 'critical');
    expect(criticalViolations).toHaveLength(0);
  });
}
```

---

## CI PIPELINE — GITHUB ACTIONS

```yaml
# .github/workflows/test.yml
name: Test Suite

on: [push, pull_request]

jobs:
  unit-integration:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npm run test:coverage
      - run: npm run test:coverage -- --coverageThreshold='{"global":{"lines":80}}'

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npx playwright install --with-deps
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/

  accessibility:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npx playwright install chromium
      - run: npm run test:a11y
```

---

## AGENT WORKFLOW

### PHASE 1 — CI Setup (Week 1)
1. Configure Playwright: `npx playwright init` — enable Chromium, Firefox, WebKit
2. Configure Jest + ts-jest + coverage
3. Create MSW server with handlers for all 8 All Aboard API operations (use realistic fixture data)
4. Set up GitHub Actions workflow with unit, integration, E2E, and a11y jobs
5. Configure PR status checks — block merge if any job fails

### PHASE 2 — Core Booking Tests (Weeks 2–3)
1. E2E: happy-path booking flow (Test 1 above)
2. E2E: guest checkout, multi-passenger, payment failure recovery
3. Integration: `get-journeys` Lambda with Redis cache mock
4. Integration: `create-booking` Lambda — validation, creation, expiry scheduling
5. Integration: All Aboard API client — all 8 operations with MSW

### PHASE 3 — Auth & Ticket Tests (Weeks 4–5)
1. E2E: full auth flow (signup → verify → login → MFA)
2. E2E: My Bookings dashboard — view, download, cancel
3. E2E: booking expiry countdown + graceful expiry screen
4. Integration: Cognito JWT middleware (valid, expired, tampered)
5. Integration: S3 presigned URL generation
6. Accessibility: full axe-playwright audit on all pages

### PHASE 4 — Performance & Security (Week 6)
1. k6 load test: 500 concurrent journey searches (p95 < 800ms)
2. k6 stress test: 1000 concurrent bookings
3. k6 spike test: 10x traffic surge, verify Lambda auto-scaling
4. OWASP Top 10 security checklist review
5. Chaos engineering basics: Lambda timeout handling, Redis unavailability fallback

### PHASE 5 — Staging Regression & Launch (Week 7)
1. Full regression suite on staging environment
2. Smoke test suite post-deploy (5 critical paths, < 3 minutes total)
3. Synthetic monitoring setup: Playwright script running every 5 minutes in prod against booking flow
4. Validate all monitoring alerts fire correctly (trigger test errors, confirm PagerDuty alert)

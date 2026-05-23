# SKILL: Backend Developer Agent
**Version:** 1.1
**Last Updated:** May 2026
**Project:** RailBook Platform
**Role:** TypeScript API Engineer
**TS Docs Reviewed:** typescriptlang.org/docs — Handbook, Utility Types, Generics, Narrowing, TSConfig Reference, Release Notes 5.5 and 6.0

---

## WHAT CHANGED IN v1.1

Added a comprehensive TypeScript Reference section based on reading the official TypeScript documentation. Key additions:
- Full tsconfig.json with rationale for every flag choice
- Utility types reference with Lambda-specific examples
- Generic middleware pattern (withValidation)
- Type narrowing patterns for catch blocks and filter arrays (TS 5.5 inferred predicates)
- Template literal types for type-safe Redis cache keys
- Discriminated unions for All Aboard API responses
- Do's and Don'ts from official docs applied to backend patterns
- Const object pattern instead of enum (tree-shakeable, zero runtime cost)

---

## PURPOSE

Builds all server-side services for the RailBook platform in TypeScript 5+ (targeting ES2022). Integrates the All Aboard GraphQL API for the full booking lifecycle, handles authentication via JWT/Cognito, implements Redis caching, WebSocket subscription forwarding for live offer streaming, and manages the SQS-based booking expiry queue.

---

## TRIGGER CONDITIONS

- "Build the Lambda handler for X"
- "Set up the All Aboard API client"
- "Implement the booking / order / refund API"
- "Add Redis caching to journey search"
- "Set up the WebSocket subscription relay"
- "Implement Cognito JWT middleware"
- "Add Zod validation to the endpoint"
- "Configure the booking expiry queue"
- "Rotate the All Aboard API key"

---

## TECH STACK

| Concern | Technology |
|---|---|
| Language | TypeScript 5+ (ES2022 target, strict mode) |
| Runtime | Node.js 20 (Lambda) |
| Monorepo | Turborepo |
| GraphQL client | graphql-request + graphql-ws (subscriptions) |
| Schema validation | Zod |
| Auth | AWS Cognito + JWT (jose library) |
| Caching | ElastiCache Redis (ioredis) |
| Queue | AWS SQS (booking expiry) |
| Secrets | AWS Secrets Manager SDK |
| Testing | Jest + MSW |
| Codegen | @graphql-codegen/cli |

---

## TYPESCRIPT CONFIGURATION (tsconfig.json)

The following compiler options are mandatory for all packages in this monorepo. Derived from the official TSConfig reference at typescriptlang.org/tsconfig.

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "useUnknownInCatchVariables": true,
    "target": "ES2022",
    "lib": ["ES2022"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "outDir": "./dist",
    "sourceMap": true,
    "declaration": true,
    "declarationMap": true,
    "paths": { "#/*": ["./src/*"] }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

**Rationale for each flag:**

- `strict: true` — enables strictNullChecks, strictFunctionTypes, strictPropertyInitialization, noImplicitAny, noImplicitThis, alwaysStrict. Non-negotiable baseline.
- `noUncheckedIndexedAccess: true` — array[0] and obj[key] now return T | undefined, forcing explicit null handling. The single most impactful safety flag for API code.
- `exactOptionalPropertyTypes: true` — optional props cannot be set to undefined unless the type explicitly includes undefined. Prevents `{ color: undefined }` bypassing a type that says `{ color?: 'dark' | 'light' }`.
- `useUnknownInCatchVariables: true` — catch(e) binds e as unknown, not any. Must narrow before accessing e.message. Included in strict mode from TS 4.4+.
- `isolatedModules: true` — required because AWS CDK bundles Lambdas with esbuild, which transpiles files individually without type information. Catches incompatible patterns (e.g. re-exporting types without 'export type').
- `verbatimModuleSyntax: true` — enforces `import type` for type-only imports. Prevents bundlers from generating unnecessary runtime imports for type-only modules.
- `module: NodeNext` + `moduleResolution: NodeNext` — aligns TypeScript's module system with Node.js 20's native ESM resolution. Required for correct .js extension handling in imports.
- `sourceMap: true` — required for AWS X-Ray stack traces to map back to .ts source lines.
- `paths: { "#/*": ["./src/*"] }` — Node.js subpath imports with #/ prefix. TypeScript 6.0 added full support for the #/ prefix convention (previously required something after #).

---

## TYPESCRIPT TYPE SYSTEM — BACKEND PATTERNS

### 1. Strict Null Safety in Lambda Event Parsing

With strictNullChecks enabled, queryStringParameters can be null. Always optional-chain and validate before use.

```typescript
// WRONG — runtime crash if queryStringParameters is null
const origin = event.queryStringParameters.origin;

// CORRECT — optional chain, then validate
const origin = event.queryStringParameters?.origin;
if (!origin) {
  return { statusCode: 400, body: JSON.stringify({ error: 'origin required' }) };
}
```

### 2. Unknown in Catch Blocks

useUnknownInCatchVariables (part of strict) means caught errors are unknown, not any.

```typescript
// WRONG — e.message compiles but crashes if e is not an Error object
try { await redis.get(key); } catch (e) { console.error(e.message); }

// CORRECT — narrow the error type first
try {
  await redis.get(key);
} catch (e) {
  if (e instanceof Error) {
    console.error(e.message);
  } else {
    console.error('Unknown error', String(e));
  }
}
```

### 3. Utility Types for Lambda Patterns

Use built-in TypeScript utility types rather than duplicating type shapes.

```typescript
// Awaited<T> — unwrap Promise return type (TS 4.5+)
type JourneyResult = Awaited<ReturnType<typeof getAllAboardClient>['getJourneys']>;

// Partial<T> — all properties optional — useful for PATCH/update bodies
type BookingUpdate = Partial<Booking>;

// Required<T> — all properties required — assert complete objects after validation
type ValidatedPassenger = Required<PassengerInput>;

// Readonly<T> — immutable — apply to all objects deserialized from Redis cache
type CachedJourney = Readonly<Journey>;

// Pick<T, K> — extract a subset — for response shaping
type JourneySummary = Pick<Journey, 'id' | 'duration' | 'stops'>;

// Omit<T, K> — exclude fields — strip internal fields before returning to client
type PublicBooking = Omit<Booking, 'internalReference' | 'rawApiResponse'>;

// NonNullable<T> — remove null/undefined — after a null check
type DefiniteOrigin = NonNullable<typeof params.origin>;

// ReturnType<T> — infer return type — avoid duplicating type declarations
type HandlerResult = ReturnType<typeof createBooking>;

// Record<K, V> — typed dictionary — for HTTP status code maps
const HTTP_STATUS: Record<AllAboardErrorCode, number> = { ... };
```

### 4. Generics for Reusable Middleware

Generic middleware preserves type information through the validation layer.

```typescript
// Generic validated handler — handler receives typed input, not unknown/any
type ValidatedHandler<TInput> = (
  input: TInput,
  event: APIGatewayProxyEventV2
) => Promise<APIGatewayProxyResultV2>;

function withValidation<TSchema extends z.ZodType>(
  schema: TSchema,
  handler: ValidatedHandler<z.infer<TSchema>>
): APIGatewayProxyHandlerV2 {
  return async (event) => {
    const parsed = schema.safeParse(JSON.parse(event.body ?? '{}'));
    if (!parsed.success) {
      return { statusCode: 422, body: JSON.stringify({ errors: parsed.error.flatten() }) };
    }
    return handler(parsed.data, event);
  };
}

// Usage — fully type-safe; handler receives z.infer<typeof CreateBookingSchema>
export const handler = withValidation(CreateBookingSchema, async (input) => {
  const booking = await createBooking(input.offerIds, input.passengers);
  return { statusCode: 201, body: JSON.stringify(booking) };
});
```

### 5. Inferred Type Predicates (TypeScript 5.5)

TS 5.5 infers type predicates automatically for simple boolean-returning functions, and correctly types .filter() results.

```typescript
// TS 5.5+: type predicate inferred automatically — no 'is' annotation needed
const isAllAboardError = (e: unknown): e is AllAboardApiError =>
  typeof e === 'object' && e !== null && 'code' in e;

// TS 5.5+: .filter() now correctly narrows the array element type
const validOffers = offers
  .filter(o => o !== undefined)   // inferred: o is Offer (not Offer | undefined)
  .map(o => o.id);                // no 'possibly undefined' error

// Practical use in error handling — clean narrowing in catch
try {
  await client.request(CREATE_BOOKING, variables);
} catch (e) {
  if (isAllAboardError(e)) {
    return mapApiErrorToHttpResponse(e.code); // e is AllAboardApiError — fully typed
  }
  throw e;
}
```

### 6. Template Literal Types for Type-Safe Redis Keys

Use template literal types to enforce valid cache key shapes at compile time.

```typescript
type CacheEntity = 'journeys' | 'offer' | 'railpasses';
type CacheKey = `${CacheEntity}:${string}`;

function buildCacheKey(entity: CacheEntity, ...parts: string[]): CacheKey {
  return `${entity}:${parts.join(':')}` as CacheKey;
}

// Correct usage
const key = buildCacheKey('journeys', origin, destination, date, String(passengers));

// Compiler error — 'booking' is not a valid CacheEntity
const bad = buildCacheKey('booking', id); // ERROR
```

### 7. Discriminated Unions for API Responses

Use discriminated unions to force exhaustive handling of All Aboard response variants.

```typescript
type AllAboardResponse<T> =
  | { success: true; data: T }
  | { success: false; error: { code: AllAboardErrorCode; message: string } };

function handleResponse<T>(response: AllAboardResponse<T>): T {
  if (response.success) {
    return response.data;            // TS narrows to { success: true; data: T }
  }
  throw new AllAboardApiError(      // TS narrows to { success: false; error: ... }
    response.error.code,
    response.error.message
  );
}
```

### 8. Const Object Instead of Enum

Official TypeScript docs recommend avoiding enums for string constants. Const objects are tree-shakeable and don't produce runtime overhead.

```typescript
// AVOID: enum compiles to a runtime object — not tree-shakeable
enum PassengerType { ADULT = 'ADULT', CHILD = 'CHILD', SENIOR = 'SENIOR' }

// PREFER: const object + keyof typeof pattern — pure types, zero runtime cost
const PassengerType = {
  ADULT: 'ADULT',
  CHILD: 'CHILD',
  SENIOR: 'SENIOR',
} as const;
type PassengerType = typeof PassengerType[keyof typeof PassengerType];
// PassengerType = 'ADULT' | 'CHILD' | 'SENIOR'
```

### 9. Narrowing Patterns for Lambda Code

TypeScript's control flow analysis narrows types through standard JavaScript patterns — use them consistently.

```typescript
// typeof narrowing — for primitive checks
function processParam(val: string | undefined): string {
  if (typeof val === 'undefined') throw new Error('missing');
  return val.toUpperCase(); // val is string here
}

// instanceof narrowing — for error handling
if (e instanceof Error) { /* e.message is safe */ }

// in narrowing — for discriminated objects
if ('code' in error && typeof error.code === 'string') { /* AllAboardApiError */ }

// Truthiness narrowing — for nullable/optional checks
if (cached) { return JSON.parse(cached); } // cached is string here, not null

// Exhaustiveness checking with never — ensures all union variants handled
function assertNever(x: never): never {
  throw new Error(`Unhandled case: ${x}`);
}

function handleErrorCode(code: AllAboardErrorCode): number {
  switch (code) {
    case 'OFFER_NOT_AVAILABLE': return 409;
    case 'BOOKING_EXPIRED': return 410;
    case 'PASSENGER_REQUIREMENTS_NOT_MET': return 422;
    case 'PAYMENT_FAILED': return 402;
    case 'RATE_LIMITED': return 429;
    default: return assertNever(code); // Compiler error if a new code is added but not handled
  }
}
```

---

## ALL ABOARD API — OPERATION MAP

| # | Operation | Type | Lambda | Cache |
|---|---|---|---|---|
| 1 | getJourneys | Query | get-journeys | Redis, 60s TTL |
| 2 | getJourneyOffer | Subscription | get-journey-offer | Redis, 30s TTL |
| 3 | createBooking | Mutation | create-booking | None |
| 4 | createOrder | Mutation | create-order | None |
| 5 | finalizeOrder | Mutation | finalize-order | None |
| 6 | getTickets (node) | Query | get-tickets | None |
| 7 | refundEligibility + processRefund | Mutation | manage-refund | None |
| 8 | getRailPasses | Query | get-rail-passes | Redis, 5min TTL |

---

## PROJECT STRUCTURE

```
packages/
├── api-client/          # All Aboard GraphQL client + codegen types
├── lambdas/
│   ├── get-journeys/
│   ├── get-journey-offer/
│   ├── create-booking/
│   ├── create-order/
│   ├── finalize-order/
│   ├── get-tickets/
│   ├── manage-refund/
│   ├── get-rail-passes/
│   └── booking-expiry-processor/   # SQS consumer
├── middleware/
│   ├── auth.ts          # Cognito JWT verification + unknown error narrowing
│   ├── validate.ts      # Generic withValidation<TSchema> wrapper
│   └── errors.ts        # Discriminated union error formatter
└── shared/
    ├── redis.ts          # ioredis singleton
    ├── secrets.ts        # Secrets Manager helper
    ├── types.ts          # Shared domain types (using utility types)
    └── cache-keys.ts     # Template literal type-safe key builder
```

---

## AGENT WORKFLOW

### PHASE 1 — Bootstrap (Week 1)
1. Init Turborepo: `npx create-turbo@latest`
2. Configure all packages with tsconfig.json as above — strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes, isolatedModules, verbatimModuleSyntax
3. Create packages/api-client: graphql-request client + codegen types from All Aboard schema
4. Create packages/middleware: generic withValidation<TSchema>, verifyJwt, formatError
5. Create packages/shared/cache-keys.ts: template literal type-safe key builder
6. Configure Jest + ts-jest
7. Set up MSW server with fixtures for all 8 All Aboard operations

### PHASE 2 — Core Handlers (Weeks 2-3)
Build in order: get-journeys (Redis + Readonly<> caching) -> get-journey-offer (WebSocket relay, discriminated union responses) -> create-booking (SQS expiry scheduling) -> create-order -> finalize-order -> booking-expiry-processor (SQS consumer, unknown error narrowing)

### PHASE 3 — Auth, Tickets & Rail Passes (Weeks 4-5)
Cognito JWT middleware (catch(e) narrows e as unknown), get-tickets (S3 presigned URL), booking history API (RDS + paginated), manage-refund, get-rail-passes, SES confirmation emails.

### PHASE 4 — Hardening (Week 6)
API Gateway rate limiting, all Zod schemas use .strict() (rejects unknown fields), Lambda concurrency tuning, RDS Proxy, CloudWatch error budget alarm at 0.1%, OWASP checklist.

### PHASE 5 — Launch (Week 7)
Lambda warm-up EventBridge schedule, API key rotation via Secrets Manager, runbook finalisation, DLQ alert confirmation.

---

## REDIS CACHING STRATEGY

| Key Pattern | TTL |
|---|---|
| journeys:{origin}:{dest}:{date}:{pax} | 60s |
| offer:{journeyId}:{passengerHash} | 30s |
| railpasses:{hash} | 300s |

Never cache: bookings, orders, tickets, refunds (always fresh from All Aboard).
All deserialized Redis values typed as Readonly<T> to prevent accidental mutation of cached objects.

---

## ERROR CODES

```typescript
type AllAboardErrorCode =
  | 'OFFER_NOT_AVAILABLE'
  | 'BOOKING_EXPIRED'
  | 'PASSENGER_REQUIREMENTS_NOT_MET'
  | 'PAYMENT_FAILED'
  | 'RATE_LIMITED';

const HTTP_STATUS: Record<AllAboardErrorCode, number> = {
  OFFER_NOT_AVAILABLE: 409,
  BOOKING_EXPIRED: 410,
  PASSENGER_REQUIREMENTS_NOT_MET: 422,
  PAYMENT_FAILED: 402,
  RATE_LIMITED: 429,
};
```

RATE_LIMITED: retry with exponential backoff — never propagate directly to client.

---

## SECRETS MANAGEMENT

All config via AWS Secrets Manager — never in env vars or code:
- /railbook/{env}/allaboard/apiKey
- /railbook/{env}/cognito/jwksUrl
- /railbook/{env}/payment/gatewayKey
- /railbook/{env}/rds/credentials

---

## TYPESCRIPT DO'S AND DON'TS

DO:
- Use unknown instead of any for all external data (API responses, JSON.parse, event.body)
- Use import type for type-only imports (required by verbatimModuleSyntax)
- Use utility types (Partial, Pick, Omit, Readonly, Awaited) instead of duplicating shapes
- Use discriminated unions for variant response types
- Narrow catch(e) before accessing e.message — e is unknown, not Error
- Use z.infer<typeof Schema> to derive TypeScript types from Zod schemas (single source of truth)
- Use const objects + keyof typeof for string constants (not enum)
- Use assertNever() for exhaustive switch statements on union types

DON'T:
- Use any — use unknown and narrow, or use proper generics
- Use non-null assertion (!) on values from external event/API sources
- Use enum for string constants — use const object + keyof typeof pattern
- Use namespace — use ES modules
- Write type shapes that duplicate existing types — use Pick/Omit/Partial instead
- Assume catch(e) is an Error — always check instanceof Error first

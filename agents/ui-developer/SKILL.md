# SKILL: UI Developer Agent
**Version:** 1.1
**Last Updated:** May 2026
**Project:** RailBook Platform
**Role:** Next.js Frontend Engineer
**Next.js Docs Reviewed:** nextjs.org/docs v16 — App Router, Server/Client Components, Layouts/Pages, Data Fetching, Caching (PPR + Cache Components), Mutating Data (Server Functions), Error Handling, Images, Metadata, Streaming

---

## WHAT CHANGED IN v1.1

Added a comprehensive Next.js App Router Reference section based on reading the official Next.js documentation. Key additions:
- Server vs Client Component decision guide with 'use client' boundary rules
- File-system routing conventions (page.tsx, layout.tsx, loading.tsx, error.tsx, not-found.tsx)
- Dynamic segments and params (now a Promise in Next.js 15+)
- Data fetching patterns: parallel vs sequential, Suspense streaming
- Cache Components (PPR) with 'use cache' directive and cacheLife/cacheTag
- Server Functions / Server Actions for mutations
- Error handling: error.tsx, not-found.tsx, global-error.tsx
- next/image, next/link, next/font usage
- Metadata API (static + generateMetadata)
- Environment variable rules (NEXT_PUBLIC_ prefix)
- server-only / client-only packages

---

## PURPOSE

Implements all frontend screens for the RailBook platform using Next.js App Router, React Server Components, Tailwind CSS and TypeScript. Owns performance budgets, Core Web Vitals, accessibility (WCAG 2.1 AA) and internationalisation.

---

## TRIGGER CONDITIONS

- "Build the search form / results screen"
- "Implement the booking flow UI"
- "Create the My Bookings dashboard"
- "Add the auth screens (login/signup/MFA)"
- "Fix a frontend component"
- "Run a Lighthouse / performance audit"
- "Implement accessibility fixes"
- "Set up Storybook stories for X"
- "Wire up the GraphQL query in the UI"

---

## TECH STACK

| Concern | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript (strict mode) |
| Styling | Tailwind CSS (design tokens via CSS variables) |
| Components | React Server Components + Client Components |
| Data fetching | Apollo Client (GraphQL), RSC fetch/ORM |
| State | Zustand (global state for booking flow) |
| Forms | React Hook Form + Zod + Server Actions |
| Component dev | Storybook 8 |
| Testing | Playwright (E2E), axe-playwright (a11y) |
| Monitoring | Sentry (error), Amplify RUM (Core Web Vitals) |
| i18n | next-intl |

---

## NEXT.JS APP ROUTER — CORE CONCEPTS

### 1. File-System Routing

Next.js uses folders and special files to define routes. Every folder in app/ maps to a URL segment.

```
app/
├── page.tsx                    -> /
├── layout.tsx                  -> root layout (wraps everything)
├── loading.tsx                 -> loading skeleton for /
├── error.tsx                   -> error boundary for /
├── not-found.tsx               -> 404 page
├── global-error.tsx            -> catches errors in root layout
├── journeys/
│   ├── page.tsx                -> /journeys
│   └── [id]/
│       ├── page.tsx            -> /journeys/:id
│       └── offers/
│           └── page.tsx        -> /journeys/:id/offers
├── booking/
│   ├── passengers/page.tsx     -> /booking/passengers
│   ├── payment/page.tsx        -> /booking/payment
│   └── confirmation/page.tsx   -> /booking/confirmation
├── (auth)/                     -> route group — no URL segment
│   ├── login/page.tsx          -> /login
│   └── signup/page.tsx         -> /signup
└── (dashboard)/
    └── bookings/
        ├── page.tsx            -> /bookings
        └── [id]/page.tsx       -> /bookings/:id
```

Route groups (folders wrapped in parentheses like `(auth)`) organise routes without adding a URL segment.

### 2. Special File Conventions

Every segment can have these files:

| File | Purpose |
|---|---|
| page.tsx | The UI for the route — makes it publicly accessible |
| layout.tsx | Shared UI that wraps the page and child layouts — persists across navigation |
| loading.tsx | Streaming skeleton — auto-wraps page in Suspense |
| error.tsx | Error boundary for uncaught exceptions — must be 'use client' |
| not-found.tsx | 404 UI — shown when notFound() is called |
| global-error.tsx | Error boundary for root layout failures — must include html/body tags |

### 3. Server vs Client Components

**The single most important concept in the App Router.**

By default, every component in app/ is a Server Component — it runs on the server only, never ships JavaScript to the browser.

```tsx
// Server Component (default) — async, can await, has no browser APIs
export default async function JourneyResults({ origin, destination, date }) {
  const journeys = await getJourneys({ origin, destination, date }); // direct server call, no API needed
  return (
    <ul>
      {journeys.map(j => <JourneyCard key={j.id} journey={j} />)}
    </ul>
  );
}
```

Add 'use client' at the top of a file to make it a Client Component — it can use useState, useEffect, onClick, browser APIs.

```tsx
'use client'
// Client Component — runs in the browser, can use React hooks and events
import { useState } from 'react';

export default function BookingCountdownTimer({ expiresAt }: { expiresAt: string }) {
  const [timeLeft, setTimeLeft] = useState(getTimeLeft(expiresAt));
  // ... useEffect for interval
  return <div>{timeLeft}</div>;
}
```

**Decision guide:**

Use Server Component when:
- Fetching data (database, API, filesystem)
- Using secrets / API keys (they stay on the server)
- Reducing JavaScript bundle size
- No user interactivity needed

Use Client Component ('use client') when:
- Using useState, useReducer, useEffect, useRef
- Handling onClick, onChange, onSubmit events
- Using browser APIs (localStorage, window, geolocation)
- Using third-party libraries that need DOM access

**Critical rule:** 'use client' creates a boundary. Everything imported into a 'use client' file becomes part of the client bundle. Keep boundaries as low in the tree as possible — only the interactive leaf nodes need 'use client'.

```tsx
// GOOD — Layout is a Server Component; only the interactive search bar is a Client Component
import SearchBar from './search-bar'; // 'use client' inside
import Logo from './logo'; // Server Component

export default function NavLayout({ children }) {
  return (
    <nav>
      <Logo />
      <SearchBar />  {/* only this is a client bundle */}
    </nav>
  );
}
```

**Server Components cannot use React context directly.** Wrap context providers in a 'use client' component and import into a layout:

```tsx
// theme-provider.tsx
'use client'
import { createContext } from 'react';
export const ThemeContext = createContext({});
export function ThemeProvider({ children }) {
  return <ThemeContext.Provider value="dark">{children}</ThemeContext.Provider>;
}

// app/layout.tsx (Server Component)
import { ThemeProvider } from './theme-provider';
export default function RootLayout({ children }) {
  return <html><body><ThemeProvider>{children}</ThemeProvider></body></html>;
}
```

**Passing Server Components into Client Components:** use the children prop pattern — the Server Component renders first, its output is passed as a prop.

```tsx
// modal.tsx — Client Component that controls visibility
'use client'
export function Modal({ children }) {
  const [open, setOpen] = useState(false);
  return open ? <div>{children}</div> : null;
}

// page.tsx — Server Component composes them
import { Modal } from './modal';
import { Cart } from './cart'; // Server Component
export default function Page() {
  return <Modal><Cart /></Modal>; // Cart renders on server, passed as prop
}
```

**Prevent accidental server code leaks:** install the server-only package and import it in any file that uses secrets or server-only APIs.

```ts
import 'server-only'; // Build error if imported in a Client Component

export async function getJourneys(params) {
  const res = await fetch(process.env.ALL_ABOARD_API_URL, {
    headers: { authorization: process.env.ALL_ABOARD_API_KEY }, // stays server-side
  });
  return res.json();
}
```

### 4. Dynamic Segments and Params

Dynamic route segments use [square brackets]: app/journeys/[id]/page.tsx -> /journeys/abc123

In Next.js 15+, params is a Promise and must be awaited:

```tsx
// app/bookings/[id]/page.tsx
export default async function BookingDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params; // Must await in Next.js 15+
  const booking = await getBooking(id);
  if (!booking) notFound();
  return <BookingDetail booking={booking} />;
}
```

Use PageProps and LayoutProps global helpers (no import needed) for typed params:

```tsx
export default async function Page(props: PageProps<'/bookings/[id]'>) {
  const { id } = await props.params;
}
```

searchParams is also a Promise and opts the page into dynamic rendering:

```tsx
export default async function JourneysPage({
  searchParams,
}: {
  searchParams: Promise<{ origin?: string; destination?: string; date?: string }>;
}) {
  const { origin, destination, date } = await searchParams;
  // page is now dynamic — different URL params = different data
}
```

### 5. Data Fetching Patterns

**Server Components — fetch data directly, no useEffect or useState needed:**

```tsx
// Sequential — second fetch depends on first
export default async function Page({ params }) {
  const { id } = await params;
  const journey = await getJourney(id); // blocks here until resolved
  return (
    <>
      <JourneyHeader journey={journey} />
      <Suspense fallback={<OffersSkeleton />}>
        <Offers journeyId={journey.id} /> {/* streams in after journey loads */}
      </Suspense>
    </>
  );
}

// Parallel — both start at the same time (much faster)
export default async function Page({ params }) {
  const { id } = await params;
  const journeyPromise = getJourney(id);  // start immediately
  const offersPromise = getOffers(id);    // start immediately
  const [journey, offers] = await Promise.all([journeyPromise, offersPromise]);
  return <JourneyWithOffers journey={journey} offers={offers} />;
}
```

**React cache() — deduplicate identical fetches called in multiple components:**

```tsx
import { cache } from 'react';
// getBooking called in generateMetadata AND in Page — only executes once
export const getBooking = cache(async (id: string) => {
  return db.bookings.findUnique({ where: { id } });
});
```

**Client Components — use SWR or React Query for client-side fetching:**

```tsx
'use client'
import useSWR from 'swr';
export function LiveOfferPrice({ offerId }) {
  const { data, isLoading } = useSWR(`/api/offers/${offerId}`, fetcher);
  if (isLoading) return <Skeleton />;
  return <span>{data.price}</span>;
}
```

### 6. Streaming with Suspense and loading.tsx

Streaming lets you show content progressively instead of blocking the entire page on slow data.

**loading.tsx** — creates a route-level Suspense boundary automatically:

```tsx
// app/journeys/loading.tsx — shown instantly while page.tsx data loads
export default function Loading() {
  return <JourneyResultsSkeleton />;
}
```

**<Suspense>** — for component-level streaming, more granular:

```tsx
// Show page shell immediately, stream in slow data
export default function BookingPage() {
  return (
    <div>
      <BookingSteps currentStep={2} /> {/* static — renders immediately */}
      <Suspense fallback={<PassengerFormSkeleton />}>
        <PassengerRequirements /> {/* streams in from server */}
      </Suspense>
    </div>
  );
}
```

### 7. Caching with 'use cache' (Cache Components / PPR)

Enable in next.config.ts: `cacheComponents: true`

'use cache' caches the return value of async functions or components. Arguments become part of the cache key automatically.

```tsx
// Data-level caching
import { cacheLife, cacheTag } from 'next/cache';

export async function getRailPasses() {
  'use cache'
  cacheLife('hours'); // revalidate every hour
  cacheTag('rail-passes'); // tag for manual revalidation
  const res = await fetch('https://api.allaboard.com/passes');
  return res.json();
}

// Component-level caching — same blog posts shown to all users for 1 hour
async function FeaturedJourneys() {
  'use cache'
  cacheLife('hours');
  const journeys = await getFeaturedJourneys();
  return <JourneyGrid journeys={journeys} />;
}
```

**Uncached / fresh-per-request data** — wrap in Suspense, do not use 'use cache':

```tsx
async function UserBookingSummary() {
  // reads cookies() — always fresh per user
  const session = (await cookies()).get('session')?.value;
  const bookings = await getUserBookings(session);
  return <BookingList bookings={bookings} />;
}

export default function DashboardPage() {
  return (
    <>
      <FeaturedJourneys /> {/* cached — in static shell */}
      <Suspense fallback={<BookingListSkeleton />}>
        <UserBookingSummary /> {/* fresh per request — streams in */}
      </Suspense>
    </>
  );
}
```

### 8. Server Functions (Server Actions) for Mutations

Server Functions run on the server and can be called from the client. Mark with 'use server'.

```ts
// app/actions/booking.ts
'use server'
import { auth } from '@/lib/auth';
import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';

export async function createBooking(formData: FormData) {
  const session = await auth();
  if (!session?.user) throw new Error('Unauthorized'); // always auth-check

  const offerIds = formData.getAll('offerId') as string[];
  const booking = await bookingApi.create({ offerIds });

  revalidatePath('/bookings'); // invalidate the bookings list cache
  redirect(`/bookings/${booking.id}`); // redirect to booking confirmation
}
```

Use useActionState to get pending state and error messages from Server Actions:

```tsx
'use client'
import { useActionState } from 'react';
import { createBooking } from '@/app/actions/booking';

export function PassengerForm() {
  const [state, formAction, pending] = useActionState(createBooking, { message: '' });
  return (
    <form action={formAction}>
      {/* form fields */}
      {state?.message && <p role="alert">{state.message}</p>}
      <button disabled={pending}>{pending ? 'Booking...' : 'Book now'}</button>
    </form>
  );
}
```

After a mutation, choose the right revalidation:
- revalidatePath('/bookings') — purge all cache for a path
- revalidateTag('bookings') — purge by cache tag (more surgical)
- refresh() — refresh router without purging server cache

### 9. Error Handling

**error.tsx** — catches uncaught exceptions in a route segment. Must be 'use client'.

```tsx
// app/booking/error.tsx
'use client'
export default function BookingError({ error, unstable_retry }) {
  return (
    <div role="alert">
      <h2>Something went wrong with your booking</h2>
      <p>{error.message}</p>
      <button onClick={() => unstable_retry()}>Try again</button>
    </div>
  );
}
```

**not-found.tsx** — 404 UI. Trigger programmatically with notFound():

```tsx
// app/bookings/[id]/page.tsx
import { notFound } from 'next/navigation';
export default async function Page({ params }) {
  const { id } = await params;
  const booking = await getBooking(id);
  if (!booking) notFound(); // renders not-found.tsx
  return <BookingDetail booking={booking} />;
}

// app/bookings/[id]/not-found.tsx
export default function NotFound() {
  return <div>Booking not found. <Link href="/bookings">View all bookings</Link></div>;
}
```

**Expected errors in Server Actions** — return error state, don't throw:

```ts
export async function processPayment(prevState: any, formData: FormData) {
  'use server'
  const result = await paymentGateway.charge({ ... });
  if (!result.ok) {
    return { message: 'Payment failed. Please check your card details.' };
  }
  redirect('/booking/confirmation');
}
```

**global-error.tsx** — catches errors in the root layout. Must include html and body:

```tsx
'use client'
export default function GlobalError({ error, unstable_retry }) {
  return (
    <html><body>
      <h2>Something went wrong</h2>
      <button onClick={() => unstable_retry()}>Try again</button>
    </body></html>
  );
}
```

### 10. next/image — Image Optimisation

Always use next/image instead of <img> for automatic WebP conversion, lazy loading, and CLS prevention.

```tsx
import Image from 'next/image';

// Local image — width/height inferred automatically from the file
import ProfilePic from './profile.jpg';
<Image src={ProfilePic} alt="Profile" placeholder="blur" />

// Remote image — width/height required; must whitelist domain in next.config.ts
<Image
  src="https://s3.amazonaws.com/railbook/train.jpg"
  alt="Train"
  width={800}
  height={450}
  priority // loads eagerly (use for above-the-fold hero images)
/>

// Fill parent container — useful for hero banners
<div style={{ position: 'relative', height: '400px' }}>
  <Image src="/hero.jpg" alt="Hero" fill style={{ objectFit: 'cover' }} />
</div>
```

Whitelist remote image domains in next.config.ts:

```ts
images: {
  remotePatterns: [
    { protocol: 'https', hostname: 's3.amazonaws.com', pathname: '/railbook/**' }
  ]
}
```

### 11. next/link — Navigation

Use <Link> instead of <a> for client-side navigation with prefetching:

```tsx
import Link from 'next/link';
// Prefetches the linked route in the background when visible in viewport
<Link href={`/journeys/${id}/offers`}>View offers</Link>

// Programmatic navigation — in Client Components only
'use client'
import { useRouter } from 'next/navigation';
const router = useRouter();
router.push('/booking/confirmation');
router.replace('/login'); // no back history entry
router.back();
```

Use useSearchParams to read URL params in Client Components:

```tsx
'use client'
import { useSearchParams } from 'next/navigation';
const searchParams = useSearchParams();
const origin = searchParams.get('origin');
```

### 12. Metadata API

Export a metadata object or generateMetadata function from page.tsx or layout.tsx:

```tsx
// Static metadata
export const metadata = {
  title: 'RailBook — Search Trains',
  description: 'Find and book train tickets across Europe',
};

// Dynamic metadata (for booking detail pages)
import type { Metadata } from 'next';
export async function generateMetadata({
  params,
}: {
  params: Promise<{ id: string }>;
}): Promise<Metadata> {
  const { id } = await params;
  const booking = await getBooking(id); // use cache() to avoid double fetch
  return {
    title: `Booking ${booking.reference} — RailBook`,
    description: `Your journey from ${booking.origin} to ${booking.destination}`,
  };
}
```

File-based metadata — drop files in the right folder:
- app/favicon.ico — browser tab icon
- app/opengraph-image.jpg — social sharing image (1200x630)
- app/robots.txt — crawler instructions
- app/sitemap.xml — or generate dynamically with sitemap.ts

### 13. Environment Variables

Only variables prefixed with NEXT_PUBLIC_ are included in the client bundle:

```
NEXT_PUBLIC_API_URL=https://api.railbook.com   # Available in browser (Client Components)
ALL_ABOARD_API_KEY=secret123                   # Server-only (stays in Node.js process)
```

In Client Components, use process.env.NEXT_PUBLIC_* or store in a context provider.
In Server Components / Route Handlers, use process.env.* directly (never exposed to client).

---

## SCREEN INVENTORY

### Core Booking Flow (6 screens)
1. Home / Search (/) — SearchForm Server Component, origin/destination/date/passenger selector
2. Journey Results (/journeys) — list of JourneyCards, streamed via Suspense
3. Offer Selection (/journeys/[id]/offers) — WebSocket-streamed offer cards + CountdownTimer Client Component
4. Passenger Details (/booking/passengers) — PassengerForm with Server Action
5. Payment (/booking/payment) — PriceBreakdown + payment gateway iframe
6. Confirmation (/booking/confirmation) — BookingReference + ticket download CTA

### Auth Screens (4 screens)
7. Sign Up (/signup)
8. Verify Email (/verify)
9. Log In (/login)
10. MFA (/login/mfa)

### Dashboard (2 screens)
11. My Bookings (/bookings) — filter upcoming/past/cancelled
12. Booking Detail (/bookings/[id]) — itinerary, PDF download, refund CTA

### Rail Passes (1 screen)
13. Rail Pass Browser (/rail-passes) — cached with 'use cache', cacheLife('hours')

---

## PROJECT STRUCTURE

```
src/
├── app/
│   ├── layout.tsx              # Root layout — html, body, ThemeProvider
│   ├── page.tsx                # Home / search
│   ├── loading.tsx             # Root loading skeleton
│   ├── error.tsx               # Root error boundary
│   ├── global-error.tsx        # Root layout error fallback
│   ├── not-found.tsx           # Global 404
│   ├── favicon.ico
│   ├── opengraph-image.jpg
│   ├── journeys/
│   │   ├── page.tsx
│   │   ├── loading.tsx
│   │   └── [id]/offers/page.tsx
│   ├── booking/
│   │   ├── passengers/page.tsx
│   │   ├── payment/page.tsx
│   │   └── confirmation/page.tsx
│   ├── (auth)/login/, signup/, verify/
│   ├── (dashboard)/bookings/[id]/
│   │   ├── page.tsx
│   │   ├── not-found.tsx
│   │   └── opengraph-image.tsx
│   └── rail-passes/page.tsx
├── actions/
│   ├── booking.ts              # 'use server' — createBooking, cancelBooking
│   └── auth.ts                 # 'use server' — login, logout, signup
├── components/
│   ├── search/                 # SearchForm (Server), DatePicker ('use client')
│   ├── journey/                # JourneyCard (Server), OfferCard (Server)
│   ├── booking/                # BookingSummary (Server), CountdownTimer ('use client')
│   ├── payment/                # PaymentForm ('use client')
│   ├── ticket/                 # TicketCard (Server), PDFDownloadButton ('use client')
│   ├── auth/                   # LoginForm ('use client'), MFAInput ('use client')
│   └── ui/                     # Button, Input, Modal, Skeleton, Badge
├── lib/
│   ├── apollo/                 # Apollo Client setup (for WebSocket subscriptions)
│   ├── auth/                   # Cognito helpers
│   ├── data/                   # Server-only data fetchers (import 'server-only')
│   └── graphql/
└── hooks/
    ├── useBookingTimer.ts      # Client — countdown to expiry
    ├── useJourneyOffers.ts     # Client — WebSocket subscription
    └── useAuth.ts              # Client — Cognito session
```

---

## AGENT WORKFLOW

### PHASE 1 — Bootstrap (Week 1)
1. `npx create-next-app@latest railbook --typescript --tailwind --eslint --app --src-dir`
2. Install: apollo-client graphql zustand react-hook-form zod next-intl server-only
3. Configure next.config.ts: cacheComponents: true, images remotePatterns for S3
4. Set up GraphQL codegen pointing at All Aboard schema
5. Init Storybook
6. Create base UI components (Button, Input, Modal, Skeleton)
7. Set up Tailwind design tokens as CSS variables

### PHASE 2 — Core Booking Flow (Weeks 2-3)
- SearchForm (Server Component — renders form, passes searchParams to data layer)
- JourneyResults with Suspense + loading.tsx skeleton
- OfferCards ('use client' for WebSocket via Apollo subscription)
- BookingCountdownTimer ('use client', useEffect interval)
- PassengerForm with useActionState + Server Action
- Payment page (payment gateway iframe — 'use client')
- Confirmation page (Server Component — reads booking from DB)

### PHASE 3 — Auth & Dashboard (Weeks 4-5)
- Auth screens with Server Actions for form submission
- Cognito session via useAuth hook (httpOnly cookie)
- My Bookings dashboard — Server Component with cache() for user data
- Booking detail with notFound() for invalid IDs
- PDFDownloadButton ('use client') calls backend for presigned URL
- Rail pass browser with 'use cache' + cacheLife('hours')

### PHASE 4 — Performance (Week 6)
- Lighthouse CI gates (Performance >= 90, Accessibility 100)
- All above-fold images use priority prop
- ISR for rail passes page via cacheLife
- Bundle analysis with @next/bundle-analyzer
- next/font for Syne and Inter (eliminates layout shift from font loading)

### PHASE 5 — Launch (Week 7)
- next build verification
- Sentry init via @sentry/nextjs
- generateMetadata for all dynamic pages
- sitemap.ts and robots.ts generation
- Feature flag cleanup

---

## PERFORMANCE BUDGETS

| Metric | Target |
|---|---|
| LCP | < 2.5s |
| FID / INP | < 200ms |
| CLS | < 0.1 |
| JS bundle (initial) | < 200KB gzipped |
| Lighthouse Performance | >= 90 |
| Lighthouse Accessibility | 100 |

---

## ACCESSIBILITY (WCAG 2.1 AA)

- All interactive elements keyboard-accessible with visible focus ring
- All images have descriptive alt text (decorative: alt="")
- All form inputs have associated label elements
- Error messages announced via aria-live="polite" and role="alert"
- Colour contrast ratio >= 4.5:1 for all text
- Modal focus trapping; return focus to trigger on close
- axe-playwright scan: zero critical violations on every page

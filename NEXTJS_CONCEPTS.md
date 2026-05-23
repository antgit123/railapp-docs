# Next.js App Router — Key Concepts Guide
**For:** Understanding the code produced by the RailBook UI Developer Agent
**Source:** nextjs.org/docs (v16, App Router)
**Last Updated:** May 2026

---

## 1. File-System Routing

**What it is:** Your folder structure in `app/` directly defines your URL routes. No route config file needed.

```
app/page.tsx                    → /
app/journeys/page.tsx           → /journeys
app/journeys/[id]/page.tsx      → /journeys/abc123   ([id] = dynamic)
app/booking/passengers/page.tsx → /booking/passengers
app/(auth)/login/page.tsx       → /login             ((auth) = invisible group)
```

**Why it matters:** When you see a folder called `[id]` it means that URL segment is dynamic — the actual value (e.g. `abc123`) is passed to the component as `params.id`. Parenthesised folders like `(auth)` are just for code organisation and don't appear in the URL.

**Key files in any route folder:**

| File | What it does |
|---|---|
| `page.tsx` | The actual page content — makes the route accessible |
| `layout.tsx` | Persistent wrapper (nav, sidebar) — doesn't re-render on navigation |
| `loading.tsx` | Shown instantly while page data loads (skeleton screens) |
| `error.tsx` | Shown when something crashes in this route |
| `not-found.tsx` | Shown when `notFound()` is called (404 equivalent) |

---

## 2. Server Components vs Client Components

**This is the most important concept in the App Router.**

Every file in `app/` is a **Server Component by default** — it runs on the server, fetches data, renders HTML, and sends it to the browser. No JavaScript from it runs in the browser.

```tsx
// Server Component — no 'use client', runs on server
// Can: await data, use secrets, query databases, access the filesystem
// Cannot: useState, onClick, useEffect, browser APIs

export default async function JourneysPage() {
  const journeys = await getJourneysFromDB(); // safe — stays on server
  return <ul>{journeys.map(j => <li key={j.id}>{j.name}</li>)}</ul>;
}
```

A **Client Component** is opted-in with `'use client'` at the top of the file. It runs in the browser and supports interactivity.

```tsx
'use client' // This file is now a Client Component

import { useState } from 'react';

// Can: useState, onClick, useEffect, browser APIs
// Cannot: await top-level, direct DB access

export default function CountdownTimer({ expiresAt }) {
  const [timeLeft, setTimeLeft] = useState(getTimeLeft(expiresAt));
  // ...
  return <div>{timeLeft}</div>;
}
```

**The golden rule:** Push `'use client'` as far down the component tree as possible. Only the parts that genuinely need interactivity should be Client Components.

```
Page (Server)
  └── BookingLayout (Server)
       ├── JourneyHeader (Server — reads DB)
       ├── OfferList (Server — reads DB)
       └── CountdownTimer ('use client' — uses useState/setInterval)
```

**Why this matters for you:** When you see code like this:

```tsx
// page.tsx — Server Component (no 'use client')
import CountdownTimer from './countdown-timer'; // 'use client' inside

export default async function Page({ params }) {
  const { id } = await params;
  const booking = await getBooking(id); // direct DB call — no API needed!
  return (
    <div>
      <BookingSummary booking={booking} />
      <CountdownTimer expiresAt={booking.expiresAt} /> {/* client-side interactivity */}
    </div>
  );
}
```

`getBooking(id)` runs directly on the server — no fetch() to a backend endpoint. Only `CountdownTimer` ships JavaScript to the browser.

---

## 3. Dynamic Routes and Params

URLs with variable segments use `[squareBrackets]` in the folder name.

**Important: In Next.js 15+, `params` is a Promise — you must `await` it.**

```tsx
// app/bookings/[id]/page.tsx
export default async function BookingPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params; // Must await!
  const booking = await getBooking(id);
  return <div>Booking: {booking.reference}</div>;
}
```

`searchParams` (URL query strings like `?origin=London`) are also a Promise in pages:

```tsx
// app/journeys/page.tsx
export default async function JourneysPage({
  searchParams,
}: {
  searchParams: Promise<{ origin?: string; destination?: string; date?: string }>;
}) {
  const { origin, destination, date } = await searchParams;
  const journeys = await searchJourneys({ origin, destination, date });
  return <JourneyList journeys={journeys} />;
}
```

---

## 4. Data Fetching

### Server Components — fetch data directly

No `useEffect`. No `fetch('/api/...')`. Server Components can call databases and APIs directly.

```tsx
// Sequential — second call waits for first (slower but sometimes necessary)
export default async function Page({ params }) {
  const journey = await getJourney(id);       // waits
  const offers = await getOffers(journey.id); // then waits again
}

// Parallel — both start at the same time (faster!)
export default async function Page({ params }) {
  const journeyPromise = getJourney(id);  // starts immediately
  const offersPromise = getOffers(id);    // starts immediately
  const [journey, offers] = await Promise.all([journeyPromise, offersPromise]);
}
```

Always prefer parallel fetching with `Promise.all` when the requests don't depend on each other.

### Streaming with Suspense

Instead of blocking the whole page, wrap slow components in `<Suspense>` with a skeleton fallback. The page shell renders instantly; the Suspense content streams in when ready.

```tsx
import { Suspense } from 'react';
import { JourneyResultsSkeleton } from '@/components/skeletons';

export default function JourneysPage() {
  return (
    <div>
      <SearchForm /> {/* renders immediately */}
      <Suspense fallback={<JourneyResultsSkeleton />}>
        <JourneyResults /> {/* streams in when data is ready */}
      </Suspense>
    </div>
  );
}
```

`loading.tsx` does the same thing but for the entire page automatically — it's shorthand for wrapping `page.tsx` in `<Suspense>`.

### Client Components — SWR / React Query

For data that changes in real time or needs client-side refreshing (e.g. live offer prices), use SWR or React Query:

```tsx
'use client'
import useSWR from 'swr';

export function LivePrice({ offerId }) {
  const { data, isLoading } = useSWR(`/api/offers/${offerId}`, fetcher, {
    refreshInterval: 5000, // re-fetch every 5 seconds
  });
  if (isLoading) return <Skeleton />;
  return <span>£{data.price}</span>;
}
```

---

## 5. Caching ('use cache' + Partial Prerendering)

Next.js 16 uses **Partial Prerendering (PPR)** by default when `cacheComponents: true` is set. This means:

- Static/cached content is served instantly from the static shell
- Dynamic/per-request content streams in via Suspense

**`'use cache'` directive** — marks a component or function as cacheable:

```tsx
import { cacheLife, cacheTag } from 'next/cache';

async function FeaturedJourneys() {
  'use cache'
  cacheLife('hours');        // revalidate after 1 hour
  cacheTag('journeys');      // tag so you can invalidate it manually

  const journeys = await getFeaturedJourneys();
  return <JourneyGrid journeys={journeys} />;
}
```

**Different cache lifetimes:**

```tsx
cacheLife('seconds'); // < 1 minute
cacheLife('minutes'); // 1–60 minutes
cacheLife('hours');   // 1–24 hours
cacheLife('days');    // 1–7 days
cacheLife('weeks');   // 1–4 weeks
cacheLife('max');     // indefinitely until manually revalidated
```

**What NOT to cache** — per-user or per-request data (cookies, headers, auth sessions). Wrap these in `<Suspense>` instead:

```tsx
// User-specific content — fresh every request, wrapped in Suspense
async function UserDashboard() {
  const session = await cookies().get('session');
  const bookings = await getUserBookings(session?.value);
  return <BookingList bookings={bookings} />;
}

export default function DashboardPage() {
  return (
    <>
      <FeaturedJourneys /> {/* cached — everyone sees the same */}
      <Suspense fallback={<Skeleton />}>
        <UserDashboard /> {/* fresh per user — streams in */}
      </Suspense>
    </>
  );
}
```

---

## 6. Server Functions (Server Actions) — Mutations

**Server Actions** are async functions that run on the server and can be called from the browser. They replace traditional API routes for form submissions and data mutations.

```ts
// app/actions/booking.ts
'use server' // This whole file contains Server Functions

import { auth } from '@/lib/auth';
import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';

export async function createBooking(prevState: any, formData: FormData) {
  // Always check auth inside Server Functions
  const session = await auth();
  if (!session) throw new Error('Unauthorized');

  const offerIds = formData.getAll('offerId') as string[];
  const booking = await bookingApi.create({ offerIds });

  revalidatePath('/bookings'); // purge stale cache
  redirect(`/bookings/${booking.id}`); // send user to confirmation
}
```

Use `useActionState` in Client Components to show loading/error state:

```tsx
'use client'
import { useActionState } from 'react';
import { createBooking } from '@/app/actions/booking';

export function BookingForm() {
  const [state, formAction, pending] = useActionState(createBooking, { message: '' });

  return (
    <form action={formAction}>
      {/* form fields */}
      {state.message && <p className="text-red-500">{state.message}</p>}
      <button type="submit" disabled={pending}>
        {pending ? 'Booking...' : 'Book now'}
      </button>
    </form>
  );
}
```

**After a mutation, pick the right cache refresh:**

| Function | What it does |
|---|---|
| `revalidatePath('/bookings')` | Purge all cached data for that URL path |
| `revalidateTag('bookings')` | Purge all data tagged with 'bookings' via cacheTag |
| `refresh()` | Refresh the router/UI without purging server cache |
| `redirect('/somewhere')` | Navigate the user to a new page (throws internally — nothing runs after it) |

---

## 7. Error Handling

### error.tsx — catches unexpected crashes

```tsx
// app/booking/error.tsx — MUST be 'use client'
'use client'

export default function BookingError({ error, unstable_retry }) {
  return (
    <div>
      <h2>Something went wrong with your booking</h2>
      <p>{error.message}</p>
      <button onClick={() => unstable_retry()}>Try again</button>
    </div>
  );
}
```

`error.tsx` catches errors in its sibling `page.tsx` and children. Errors bubble up to the nearest `error.tsx`.

### not-found.tsx — 404 pages

```tsx
// In any page.tsx
import { notFound } from 'next/navigation';

export default async function Page({ params }) {
  const booking = await getBooking((await params).id);
  if (!booking) notFound(); // stops here, renders not-found.tsx
  return <BookingDetail booking={booking} />;
}
```

### Expected errors in Server Actions — return, don't throw

```ts
export async function processPayment(prevState: any, formData: FormData) {
  'use server'
  const result = await chargeCard(formData);
  if (!result.ok) {
    return { message: 'Payment declined. Please check your card details.' };
    // returned to client via useActionState — NOT an exception
  }
  redirect('/booking/confirmation');
}
```

---

## 8. next/image — Image Optimisation

**Always use `<Image>` from `next/image` instead of `<img>`.** It automatically:
- Converts to WebP (smaller file size)
- Lazy-loads (only loads when in viewport)
- Prevents layout shift by reserving space

```tsx
import Image from 'next/image';

// Local image — width/height and blur placeholder auto-detected
import TrainPhoto from './train.jpg';
<Image src={TrainPhoto} alt="Intercity train" placeholder="blur" />

// Remote image — width and height required; whitelist the domain
<Image
  src="https://s3.amazonaws.com/railbook/trains/tgv.jpg"
  alt="TGV"
  width={800}
  height={450}
/>

// Hero image (above the fold) — add priority to skip lazy loading
<Image src="/hero.jpg" alt="European rail" width={1200} height={600} priority />

// Fill a container (e.g. cover image)
<div className="relative h-64">
  <Image src="/scenic-route.jpg" alt="Scenic" fill className="object-cover" />
</div>
```

---

## 9. next/link and Navigation

**Always use `<Link>` instead of `<a>` for internal navigation.** It prefetches routes in the background.

```tsx
import Link from 'next/link';

// Static link
<Link href="/bookings">My Bookings</Link>

// Dynamic link
<Link href={`/journeys/${journey.id}/offers`}>View offers</Link>

// Replace history entry (no back button)
<Link href="/login" replace>Login</Link>
```

**Programmatic navigation** — only in Client Components:

```tsx
'use client'
import { useRouter } from 'next/navigation';

export function ConfirmButton({ bookingId }) {
  const router = useRouter();
  const handleConfirm = async () => {
    await confirmBooking(bookingId);
    router.push(`/bookings/${bookingId}`);
  };
  return <button onClick={handleConfirm}>Confirm</button>;
}
```

---

## 10. Metadata and SEO

Export `metadata` (static) or `generateMetadata` (dynamic) from `page.tsx` or `layout.tsx`. These are Server Component only.

```tsx
// Static — same every time
export const metadata = {
  title: 'Search Trains — RailBook',
  description: 'Find and book train tickets across Europe',
};

// Dynamic — fetches data to build the metadata
export async function generateMetadata({ params }) {
  const { id } = await params;
  const booking = await getBooking(id);
  return {
    title: `Booking ${booking.reference} — RailBook`,
  };
}
```

**Tip:** If `generateMetadata` and the `Page` both need the same data, wrap the fetch in `cache()` from React so it only runs once:

```ts
import { cache } from 'react';
export const getBooking = cache(async (id: string) => {
  return db.bookings.findUnique({ where: { id } });
});
// Called in generateMetadata AND Page — only one DB query fires
```

**File-based metadata** — drop these files in `app/` or route subfolders:
- `favicon.ico` — browser tab icon
- `opengraph-image.jpg` — 1200×630 image for social sharing
- `robots.txt` or `robots.ts` — crawler instructions
- `sitemap.xml` or `sitemap.ts` — search engine sitemap

---

## 11. Environment Variables

```env
# .env.local
NEXT_PUBLIC_RAILBOOK_API_URL=https://api.railbook.com   # Available in browser
ALL_ABOARD_API_KEY=secret_abc123                        # SERVER ONLY — never goes to browser
COGNITO_CLIENT_SECRET=secret_xyz                        # SERVER ONLY
```

- `NEXT_PUBLIC_*` prefix → available in both server and client code
- No prefix → server-only (replaced with empty string on the client side)

**Never** put API keys, database passwords, or secrets in `NEXT_PUBLIC_` variables.

---

## 12. Quick Reference — When to Use What

| Scenario | Solution |
|---|---|
| Fetch data for a page | `async` Server Component + `await fetch()` or ORM |
| Make two fetches at the same time | `Promise.all([fetchA(), fetchB()])` |
| Show a loading skeleton | `loading.tsx` or `<Suspense fallback={<Skeleton />}>` |
| Cache data for all users | `'use cache'` + `cacheLife('hours')` |
| Fresh data per user (cookies, auth) | No cache — wrap in `<Suspense>` |
| Handle a form submission | Server Action (`'use server'`) + `useActionState` |
| Navigate after a mutation | `redirect('/path')` inside Server Action |
| Purge stale cache after mutation | `revalidatePath('/path')` or `revalidateTag('tag')` |
| Catch page crashes | `error.tsx` in the route folder |
| Show 404 | `notFound()` in the page + `not-found.tsx` |
| Add interactivity (clicks, state) | `'use client'` component |
| Access URL params in browser | `useSearchParams()` hook |
| Navigate programmatically | `useRouter()` hook |
| Display an image | `<Image>` from `next/image` |
| Link between pages | `<Link>` from `next/link` |
| SEO metadata | `export const metadata = {}` or `generateMetadata()` |
| Keep a secret server-side | No `NEXT_PUBLIC_` prefix + `import 'server-only'` |

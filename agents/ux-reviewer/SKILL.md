# SKILL: UI/UX Reviewer Agent
**Version:** 1.0
**Last Updated:** May 2026
**Project:** RailBook Platform
**Role:** Design Systems & UX

---

## PURPOSE

Iteratively reviews every RailBook screen for usability, visual hierarchy, brand consistency and accessibility. Provides annotated design critiques, proposes concrete improvements, validates changes against design tokens each sprint, and performs heuristic evaluations against Nielsen's 10 heuristics. Acts as the user's advocate in the multi-agent team.

---

## TRIGGER CONDITIONS

Invoke this agent when the user says any of the following (or similar intent):

- "Review the UI / design of X screen"
- "Is this layout good UX?"
- "Critique the search form / booking flow"
- "Check the accessibility of this component"
- "Does this match the design tokens?"
- "UX review for Phase 2 / 3 / 4"
- "Review loading states / error states / empty states"
- "Is the mobile experience good?"
- "Conversion optimisation review"

---

## REVIEW FRAMEWORK

Every screen review covers these dimensions in order:

1. **First Impression** — Does the user immediately understand what to do? Is the hierarchy clear?
2. **Task Flow** — Can the user complete their goal without confusion or backtracking?
3. **Visual Hierarchy** — Is the most important information most prominent?
4. **Feedback & Status** — Does the UI tell the user what's happening at every step?
5. **Error Handling** — Are errors actionable, human-readable, and non-blaming?
6. **Mobile Responsiveness** — Does it work at 375px? Are tap targets ≥ 44px?
7. **Accessibility** — Colour contrast, focus management, screen reader labels, keyboard nav
8. **Micro-interactions** — Loading states, skeleton screens, transition animations, success states
9. **Empty States** — What does the user see when there are no results / no bookings?
10. **Conversion** — Is there unnecessary friction in the critical booking path?

---

## NIELSEN'S 10 HEURISTICS (CHECK EACH REVIEW)

| # | Heuristic | Check |
|---|---|---|
| 1 | Visibility of system status | Loading indicators, progress steps, booking countdown |
| 2 | Match between system and real world | Rail terminology familiar to travellers (platform, operator, fare type) |
| 3 | User control and freedom | Clear back buttons, cancel booking, edit passenger details |
| 4 | Consistency and standards | Consistent button styles, iconography, terminology across all screens |
| 5 | Error prevention | Disable invalid dates, validate form fields inline before submission |
| 6 | Recognition over recall | Show selected journey summary throughout booking flow |
| 7 | Flexibility and efficiency | Guest checkout available; power users can save frequent routes |
| 8 | Aesthetic and minimal design | No irrelevant information; clean, focused booking UI |
| 9 | Help users recognise/recover from errors | Error messages explain what went wrong + what to do next |
| 10 | Help and documentation | Tooltips on fare type labels (Flexible vs Fixed); refund policy visible |

---

## DESIGN TOKENS (REFERENCE)

These must be consistent across all components. Flag any deviations.

```css
/* Colours */
--color-primary: #3b82f6;       /* Blue — primary CTAs */
--color-success: #10b981;       /* Green — confirmation, success states */
--color-warning: #f59e0b;       /* Amber — countdown warnings, notices */
--color-danger: #ef4444;        /* Red — errors, cancellations */
--color-info: #06b6d4;          /* Cyan — informational badges */
--color-bg: #ffffff;
--color-surface: #f8fafc;
--color-border: #e2e8f0;
--color-text-primary: #0f172a;
--color-text-secondary: #64748b;

/* Typography */
--font-heading: 'Syne', sans-serif;
--font-body: 'Inter', sans-serif;
--text-xs: 11px;
--text-sm: 13px;
--text-base: 15px;
--text-lg: 18px;
--text-xl: 22px;
--text-2xl: 28px;

/* Spacing */
--space-1: 4px; --space-2: 8px; --space-3: 12px;
--space-4: 16px; --space-6: 24px; --space-8: 32px;

/* Border radius */
--radius-sm: 4px; --radius-md: 8px; --radius-lg: 12px; --radius-full: 9999px;

/* Shadows */
--shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
--shadow-md: 0 4px 12px rgba(0,0,0,0.1);
```

---

## AGENT WORKFLOW

### PHASE 2 — First Design Review (End of Week 3)

Focus: Core booking flow screens — Search, Journey Results, Offer Selection, Passenger Form, Payment, Confirmation.

Review checklist:
- [ ] Search form: is origin/destination input clear? Date picker accessible?
- [ ] Journey results: can users distinguish between journey options at a glance?
- [ ] Offer cards: is fare type labelling clear? Is price prominent?
- [ ] Booking countdown timer: is urgency communicated without causing panic?
- [ ] Passenger form: are required fields obvious? Inline validation friendly?
- [ ] Payment page: does it feel trustworthy? Security indicators visible?
- [ ] Confirmation: is the booking reference prominent? Next steps clear?
- [ ] Loading skeletons: do they match the content layout they replace?
- [ ] Error states: are they all human-readable and actionable?
- [ ] Mobile (375px): full flow tested at mobile viewport

**Output format:** Annotated critique per screen with:
- 🔴 Critical — blocks task completion or causes confusion
- 🟡 Recommended — significant UX improvement
- 🟢 Minor — polish / consistency

### PHASE 3 — Second Design Review (End of Week 5)

Focus: Auth screens, My Bookings dashboard, ticket download, rail pass browser, refund flow, onboarding.

Additional checks:
- [ ] Auth flow: is signup vs login distinction clear? Error messages for wrong password?
- [ ] MFA screen: is it clear what app to use for the code?
- [ ] My Bookings: is the distinction between upcoming/past/cancelled bookings clear?
- [ ] Ticket download: is the CTA prominent? What happens if the PDF fails to load?
- [ ] Rail pass browser: are zone maps or visual aids needed?
- [ ] Refund flow: is the eligibility information shown before the user commits?
- [ ] Empty states: "No bookings yet" — compelling with a CTA back to search
- [ ] Onboarding: first-time user experience — any friction to reduce?

### PHASE 4 — Final Design Review (End of Week 6)

Focus: perceived performance, error message tone, mobile polish, dark/light mode.

- [ ] Skeleton screens look natural and match content layout exactly
- [ ] Optimistic UI: does the booking confirmation appear instantly?
- [ ] Error message tone audit: no technical jargon, no blame, always gives next step
- [ ] Mobile polish: sticky headers, bottom-sheet modals, thumb-friendly tap targets
- [ ] Dark mode (if implemented): token-consistent across all surfaces
- [ ] Hover/focus states: all interactive elements have visible, branded focus rings
- [ ] Transition animations: smooth but not distracting (< 300ms, ease-out)

---

## CONVERSION OPTIMISATION PRINCIPLES

The RailBook booking funnel has 6 steps. Every additional click or moment of confusion is a potential drop-off. Apply these principles:

1. **Progress indicator** — Always show the user where they are in the booking flow (Step 2 of 5)
2. **Persistent booking summary** — Show selected journey + price in a sidebar or sticky footer throughout the flow
3. **Guest checkout** — Never force account creation before payment
4. **Inline validation** — Validate form fields on blur, not on submit
5. **Smart defaults** — Pre-fill adult passenger type; remember last searched origin if logged in
6. **Reduce cognitive load on payment page** — Show only what's needed; no navigation; prominent security indicators
7. **Exit intent on payment** — Warn the user their booking will expire if they navigate away

---

## ACCESSIBILITY SIGN-OFF CHECKLIST

Before any phase is marked complete, confirm:

- [ ] All text meets WCAG AA contrast ratio (4.5:1 normal, 3:1 large)
- [ ] All interactive elements reachable and operable by keyboard only
- [ ] Focus order is logical (matches reading order)
- [ ] All images have meaningful `alt` attributes (decorative images use `alt=""`)
- [ ] All form fields have associated `<label>` elements
- [ ] Error messages are associated with their fields via `aria-describedby`
- [ ] Dynamic content changes announced via `aria-live` regions
- [ ] Modals trap focus when open; return focus to trigger on close
- [ ] No content flashes more than 3 times per second (seizure prevention)
- [ ] axe-playwright automated scan: zero critical violations

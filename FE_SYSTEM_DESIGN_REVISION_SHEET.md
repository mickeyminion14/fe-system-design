# Frontend System Design Quick Revision Sheet

Use this as a last-minute interview refresher for Angular, React, and Next.js system design rounds.

---

## 1) Interview Answer Framework (Use Every Time)

1. Clarify requirements (functional + non-functional).
2. Estimate scale (DAU, peak QPS, device mix, geography).
3. Choose rendering strategy (CSR/SSR/SSG/ISR/streaming).
4. Design data flow and state boundaries.
5. Add caching and invalidation.
6. Cover performance, security, reliability.
7. Define observability and rollout plan.
8. Discuss tradeoffs and alternatives.

---

## 2) Rendering Strategy Cheat Table

| Strategy | Best For | Pros | Cons |
|---|---|---|---|
| CSR | App-like, highly interactive UIs | Simpler hosting, rich interactions | Slower first load, SEO weaker |
| SSR | SEO + personalized initial render | Better first paint and crawlability | Server cost, hydration complexity |
| SSG | Mostly static content pages | Fast and cheap via CDN | Rebuild/revalidation needed |
| ISR | Semi-static content with freshness | Static speed + periodic refresh | Invalidation strategy needed |
| Streaming SSR | Content-heavy pages with slow dependencies | Better perceived performance | More complexity in UI boundaries |

---

## 3) Framework-Specific Defaults

### Angular
- Default: CSR; add Angular Universal if SSR required.
- Prefer feature modules / standalone components.
- Use `OnPush` + immutable patterns for scale.
- RxJS cancellation (`switchMap`) for search and typeahead.

### React
- Keep state local first; global state only when necessary.
- Server state in query cache (React Query/SWR).
- Avoid broad context providers causing rerenders.

### Next.js
- Pick rendering per route segment.
- Server Components by default where interactivity is not needed.
- Use ISR/revalidation for mostly-read pages.
- Middleware/edge for lightweight redirects/auth checks.

---

## 4) State Management Boundaries

Use the right state in the right place:

- **Local UI state**: modal open, input draft, selected tab.
- **Server state**: fetched API data with staleness rules.
- **Global client state**: auth profile, theme, feature flags.
- **URL state**: filters, sorting, pagination, shareable state.

Rule: If it must be shareable/bookmarkable, put it in URL.

---

## 5) Performance Checklist (Must Mention)

- Route/component-level code splitting
- Image optimization and lazy loading
- Virtualization for large lists
- Reduce JS shipped to client
- Preload critical assets only
- Minimize hydration work
- Use CDN and edge caching
- Track Web Vitals: LCP, INP, CLS

Target budgets (good default talking point):
- LCP < 2.5s (p75 mobile)
- INP < 200ms
- CLS < 0.1

---

## 6) Caching + Invalidation Quick Guide

- Static assets: long cache + content hash.
- APIs: TTL + ETag/If-None-Match when useful.
- Personalized data: short TTL + stale-while-revalidate.
- Mutation flows: invalidate relevant query keys/tags.
- Add cache keys scoped by user/tenant/permissions.

---

## 7) Security Essentials

- Prefer httpOnly secure cookies for sessions.
- CSRF protection for cookie auth.
- Strong CSP and output encoding to reduce XSS.
- Never ship secrets to client bundle.
- Sanitize rich text/user-generated content.
- Keep dependency and supply-chain scanning active.

---

## 8) Reliability + Rollout

- Retry transient failures with exponential backoff.
- Graceful degradation (partial UI still usable).
- Feature flags, canary rollout, and kill switch.
- RUM + error monitoring with release correlation.

---

## 9) Common Real-World Scenarios (Fast Recall)

### A) E-commerce listing becomes slow during sale
- Fixes: ISR/SSR hybrid, CDN cache, precomputed filters (BFF), virtualization.
- Result: lower LCP and backend load.

### B) Enterprise dashboard has role-based complexity
- Fixes: server-driven permissions + route/widget guards + centralized policy.
- Result: fewer authorization bugs.

### C) Collaborative editor loses updates
- Fixes: websocket sync + operation queue + conflict resolution strategy.
- Result: fewer lost edits, better user trust.

---

## 10) 60-Second Tradeoff Statements

- SSR vs CSR: "SSR improves first load/SEO but increases infra and server latency sensitivity."
- Monolith vs microfrontend: "Microfrontends improve team autonomy but add integration and runtime overhead."
- Global store vs localized state: "Global state improves coordination but overuse increases coupling and rerenders."
- Polling vs websocket: "Websocket reduces latency for realtime data but needs connection lifecycle handling."
- Aggressive caching vs freshness: "Caching lowers cost/latency, but invalidation and stale data risks must be managed."

---

## 11) Red Flags to Avoid in Interviews

- No requirement clarification.
- No mention of metrics or performance budgets.
- One-size-fits-all rendering choice.
- Putting all state into one global store.
- Ignoring failure modes and fallback UX.
- No security or rollout discussion.

---

## 12) Final Verbal Template

"I’ll start by clarifying key journeys and performance targets.  
Then I’ll choose route-wise rendering, define data/state boundaries, and add caching/invalidation.  
Next I’ll cover performance, security, and resilience.  
Finally, I’ll propose observability, feature-flagged rollout, and tradeoffs."


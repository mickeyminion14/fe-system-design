# Frontend System Design Question Bank (50+)

This bank is organized by topic and optimized for Angular, React, and Next.js interviews.
Each question includes a model solution outline you can expand during mock rounds.

---

## A) Requirement Clarification and Scoping

### 1) How do you start a frontend system design interview?
**Model solution**
- Clarify user journeys first.
- Define scale (DAU, peak concurrency, regions, device mix).
- Confirm non-functionals: latency, SEO, accessibility, uptime, compliance.
- State assumptions explicitly before designing.

### 2) What non-functional requirements matter most for FE design?
**Model solution**
- Performance (LCP/INP/CLS), reliability, maintainability, security, accessibility.
- Tie each to measurable goals (example: LCP < 2.5s p75 mobile).

### 3) How do you estimate frontend scale impact?
**Model solution**
- Estimate requests per screen load and interaction.
- Include static assets, API calls, and websocket/poll overhead.
- Consider cache hit ratio and peak event multipliers.

### 4) What assumptions should always be declared?
**Model solution**
- Browser support baseline, network quality, auth model, SLA.
- Freshness needs and user-perceived latency targets.

### 5) How do you handle ambiguous requirements in interviews?
**Model solution**
- Offer 2-3 likely interpretations.
- Select one path with explicit assumptions.
- Mention how architecture changes if assumptions change.

---

## B) Rendering Strategy

### 6) When do you choose CSR vs SSR?
**Model solution**
- CSR for interaction-heavy apps where SEO is low priority.
- SSR when first load and SEO are critical.
- Often hybrid: SSR initial shell + CSR interactions.

### 7) When is SSG/ISR better than SSR?
**Model solution**
- SSG for mostly static routes.
- ISR when updates are periodic, not real-time.
- Reduces server render cost and improves cacheability.

### 8) How does streaming SSR help?
**Model solution**
- Sends early HTML chunks before all data resolves.
- Improves perceived speed and time-to-first-content.
- Requires careful loading boundaries and fallback UI.

### 9) How do you decide rendering mode per route in Next.js?
**Model solution**
- Public SEO pages: SSG/ISR.
- Personalized dashboards: SSR or client data fetch.
- Highly interactive private flows: mixed server/client components.

### 10) How would you add SSR to an Angular app?
**Model solution**
- Use Angular Universal.
- Render critical routes server-side.
- Ensure browser-only APIs are guarded for server context.

---

## C) Architecture and API Design

### 11) What is a BFF and when do you need it?
**Model solution**
- Backend-for-Frontend shapes data for UI needs.
- Use when frontend orchestration is heavy or APIs are fragmented.
- Reduces round trips and client complexity.

### 12) Monolith FE vs microfrontend: how to choose?
**Model solution**
- Monolith first for simplicity and consistency.
- Move to microfrontends when team autonomy and release independence justify overhead.
- Discuss shared design system and dependency governance.

### 13) How do you structure a large FE codebase?
**Model solution**
- Domain-driven feature folders.
- Shared platform layer (design system, auth, telemetry).
- Strict boundaries and ownership per domain.

### 14) How do you prevent API over-fetching?
**Model solution**
- BFF projection endpoints.
- GraphQL (if org supports it) or shaped REST endpoints.
- Pagination and selective fields.

### 15) How do you support multi-tenant frontend architecture?
**Model solution**
- Tenant-scoped config and theme tokens.
- Permission-aware route/widget composition.
- Cache keys include tenant and role.

---

## D) State Management

### 16) How do you classify frontend state?
**Model solution**
- Local UI, server state, global client state, URL state.
- Choose smallest valid scope to reduce coupling.

### 17) What should go into global store?
**Model solution**
- Only truly shared client state (auth profile, theme, feature flags).
- Avoid storing all fetched API data globally if query cache handles it.

### 18) How do you manage server state efficiently?
**Model solution**
- Use query cache with stale/fresh lifecycles.
- Invalidate by key/tag after mutations.
- Deduplicate and retry intelligently.

### 19) How to avoid state inconsistency across tabs?
**Model solution**
- Use BroadcastChannel (or storage events fallback).
- Keep source-of-truth on server for sensitive state.
- Revalidate on focus/reconnect.

### 20) How do you design URL-driven state?
**Model solution**
- Encode filter/sort/page in query params.
- Keep URL canonical and backward compatible.
- Parse and validate on load.

---

## E) Performance and Web Vitals

### 21) How do you improve LCP on a heavy homepage?
**Model solution**
- Prioritize above-the-fold content and main image.
- Use SSR/SSG for critical shell.
- Defer non-critical JS and third-party scripts.

### 22) How do you reduce INP issues?
**Model solution**
- Split long tasks.
- Debounce heavy handlers.
- Offload expensive work (web workers where useful).
- Reduce rerender scope.

### 23) How do you keep bundle size in check?
**Model solution**
- Code-split by route/feature.
- Remove unused dependencies.
- Track bundle budgets in CI.

### 24) How do you optimize long lists?
**Model solution**
- Virtualization/windowing.
- Incremental fetch with cursors.
- Memoize row rendering and keep keys stable.

### 25) How to measure and monitor FE performance in production?
**Model solution**
- RUM for Web Vitals + custom metrics.
- Segment by page/device/region/release.
- Alert on regressions against SLOs.

---

## F) Caching and Freshness

### 26) Explain CDN caching strategy for frontend assets.
**Model solution**
- Fingerprinted static assets with long max-age immutable.
- HTML with lower TTL and revalidation strategy.

### 27) How do you cache API responses safely?
**Model solution**
- Cache public data at edge.
- Keep personalized data private and short-lived.
- Use ETag and conditional requests where suitable.

### 28) How do you handle cache invalidation after mutations?
**Model solution**
- Invalidate affected query keys/tags.
- Optimistic update then reconcile server response.
- Event-based invalidation for distributed updates.

### 29) Stale-while-revalidate: where is it useful?
**Model solution**
- Feeds, dashboards, catalog listings.
- Fast response with background refresh improves UX.

### 30) How to avoid stale permission data?
**Model solution**
- Short TTL for authz responses.
- Refresh on role change/login switch.
- Include policy version in cache key.

---

## G) Security and Compliance

### 31) LocalStorage vs cookies for tokens?
**Model solution**
- Prefer httpOnly secure cookies for session tokens to reduce XSS exposure.
- If localStorage is used, enforce strict CSP and short token lifetimes.

### 32) How do you defend against XSS in FE?
**Model solution**
- Escape output, sanitize rich HTML, avoid unsafe eval patterns.
- Apply CSP with nonces/hashes.
- Audit third-party scripts.

### 33) How do you handle CSRF?
**Model solution**
- SameSite cookies + CSRF tokens for state-changing requests.
- Verify origin/referer where appropriate.

### 34) What data should never be in client logs?
**Model solution**
- Tokens, PII, payment details, sensitive identifiers.
- Implement log redaction and policy enforcement.

### 35) How do you secure third-party integrations?
**Model solution**
- Subresource integrity where possible.
- Sandbox risky embeds.
- Continuous vulnerability scanning and allowlist controls.

---

## H) Reliability, Resilience, Observability

### 36) How do you design for partial backend outages?
**Model solution**
- Isolate feature failures.
- Fallback cached data and retry later.
- Show useful degraded states instead of blank screens.

### 37) Polling vs websocket for realtime dashboard?
**Model solution**
- Websocket for high-frequency, low-latency updates.
- Polling for low-priority widgets to reduce complexity.
- Hybrid model often best.

### 38) How do you trace FE errors to backend issues?
**Model solution**
- Correlation ID passed from FE to API.
- Log IDs in frontend errors and backend traces.
- Link by release version and request metadata.

### 39) How do you rollout risky FE changes?
**Model solution**
- Feature flags + canary cohorts.
- Monitor business and technical metrics.
- Keep kill switch ready.

### 40) What telemetry is essential for FE systems?
**Model solution**
- JS errors, route timings, Web Vitals, API latency, user drop-off.
- Tag by device, browser, geo, release.

---

## I) Angular-Specific Questions

### 41) How do you scale Angular app architecture?
**Model solution**
- Feature modules/standalone components by domain.
- Shared core module for platform services.
- Route-level lazy loading and strict typing.

### 42) How do you reduce change detection overhead?
**Model solution**
- Use `OnPush`, immutable updates, pure pipes.
- Avoid heavy functions in templates.

### 43) RxJS pattern for search typeahead?
**Model solution**
- `debounceTime` + `distinctUntilChanged` + `switchMap`.
- Cancel outdated requests and handle errors gracefully.

### 44) NgRx when and why?
**Model solution**
- Use when state transitions are complex and cross-feature.
- Keep local/simple state out of global store.

### 45) How to avoid memory leaks in Angular?
**Model solution**
- Use async pipe where possible.
- Ensure subscription cleanup (`takeUntilDestroyed` patterns).

---

## J) React and Next.js Specific Questions

### 46) React: how do you prevent unnecessary rerenders?
**Model solution**
- State colocation, memoization only where needed.
- Split contexts, stable props, avoid broad provider updates.

### 47) React: how do you structure data-fetching architecture?
**Model solution**
- Query cache layer + typed API clients.
- Keep domain-specific hooks and error boundaries.

### 48) Next.js: server components vs client components?
**Model solution**
- Server components for data-heavy/non-interactive parts.
- Client components only for interactive UI and browser APIs.

### 49) Next.js: how do you design ISR invalidation?
**Model solution**
- Tag or path-based revalidation triggers.
- Couple publish/update events to revalidation pipeline.

### 50) Next.js: edge middleware use cases?
**Model solution**
- Lightweight auth checks, redirects, locale routing, AB bucketing.
- Keep logic small to control latency/cost.

---

## K) Scenario-Based Deep Practice

### 51) Design a globally distributed autocomplete.
**Model solution**
- Debounce, cancel in-flight, edge cache popular prefixes.
- Return fast top suggestions first, enrich later.
- Track keypress-to-suggestion latency SLO.

### 52) Design a feed with infinite scroll and ads insertion.
**Model solution**
- Cursor pagination, stable item IDs, ad slots server-aware.
- Prefetch next cursor and virtualize long list.

### 53) Design checkout frontend for reliability.
**Model solution**
- Step persistence, idempotent submission, payment retry guidance.
- Clear state machine and recoverable failure paths.

### 54) Design multi-role admin with 30 widgets.
**Model solution**
- Server-driven widget permissions.
- Isolated widget errors; lazy mount below fold.
- Polling/websocket hybrid refresh strategy.

### 55) Design collaborative editor UI synchronization.
**Model solution**
- Optimistic local ops + server reconciliation.
- Conflict strategy (OT/CRDT style).
- Queue unsent operations during disconnects.

---

## L) How to Present Solutions (Scoring Better)

### 56) How should you communicate tradeoffs?
**Model solution**
- Provide at least two alternatives.
- Explain why one is chosen under current constraints.
- Mention when you would switch approach.

### 57) How to include cost in FE design discussion?
**Model solution**
- SSR infra cost, CDN savings, third-party script impact.
- Tie performance gains to infra and conversion outcomes.

### 58) What metrics prove success after launch?
**Model solution**
- Technical: Web Vitals, error rate, API failure rate.
- Product: conversion, retention, task completion time.

### 59) What if interviewer asks for deeper backend details?
**Model solution**
- Keep FE focus but show API contract assumptions.
- Propose BFF shape and resilience expectations.
- Avoid over-indexing on backend internals.

### 60) How do you close your design answer strongly?
**Model solution**
- Recap architecture decisions.
- Mention rollout strategy and monitoring.
- Call out biggest risk and mitigation.

---

## Bonus: 10 Rapid-Fire Prompts

1. Design feature flag architecture in frontend.
2. Prevent regressions from third-party script bloat.
3. Handle dark launch of major navigation redesign.
4. Support offline mode for field operations app.
5. Build robust file upload UI for unstable networks.
6. Design dashboard export flow without UI blocking.
7. Add localization for 20 regions with fallback handling.
8. Design consent management flow for compliance.
9. Reduce crash rate on low-memory Android browsers.
10. Build frontend observability taxonomy for all teams.

---

## Practice Method

- Pick one question.
- Answer in 8-minute structure:
  - 1 min requirements
  - 2 min architecture
  - 2 min data/state
  - 2 min performance/reliability/security
  - 1 min tradeoffs + rollout
- Record and refine weak sections.


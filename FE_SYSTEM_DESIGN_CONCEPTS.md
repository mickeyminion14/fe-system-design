# Frontend System Design Concepts (Angular, Next.js, React)

This document is a practical frontend system design guide focused on:
- Angular applications (enterprise, modular, opinionated architecture)
- React applications (library-first, composable architecture)
- Next.js applications (React + SSR/SSG/ISR + edge/backend capabilities)

It includes:
- Core concepts by topic
- Real-world scenarios and how teams solved them
- Interview questions with detailed solution approaches
- Diagrams for architecture and decision-making

---

## 1) Frontend System Design Mindset

Frontend system design is about building UI systems that are:
- **Scalable**: handle growth in users, features, and teams
- **Reliable**: resilient to failures, network issues, and browser constraints
- **Performant**: fast initial load and smooth interactions
- **Maintainable**: easy to evolve and debug
- **Secure**: safe handling of tokens, user data, and third-party scripts

### What interviewers evaluate
- Requirement clarification (functional + non-functional)
- Tradeoff analysis (SSR vs CSR, caching vs freshness, microfrontends vs monolith)
- Ability to design end-to-end flow (UI, API, state, observability, deployment)
- Practical handling of edge cases and production issues

---

## 2) Requirements Gathering Framework

Before designing, clarify:

### Functional requirements
- Key user journeys
- Supported devices/browsers
- Core screens and interactions
- Authentication and authorization needs
- Personalization/localization requirements

### Non-functional requirements
- Expected DAU/MAU and peak concurrent users
- Performance targets (LCP, INP, CLS, TTI)
- Availability/SLA expectations
- Security/compliance needs (GDPR, PCI, HIPAA)
- Team structure and release velocity

### Interview prompt template
Use this in interviews:
1. Confirm user journeys.
2. Define scale and traffic pattern.
3. Define latency and freshness requirements.
4. Propose architecture with tradeoffs.
5. Deep dive into bottlenecks and mitigation.
6. Add observability and rollout plan.

---

## 3) Rendering Strategies (CSR, SSR, SSG, ISR, Streaming)

### Quick comparison
- **CSR (Client-Side Rendering)**  
  Good for highly interactive app after initial load. Can hurt first paint on slow networks/devices.
- **SSR (Server-Side Rendering)**  
  Better first load and SEO. Increases server cost and complexity.
- **SSG (Static Site Generation)**  
  Very fast and cheap to serve. Best when content is mostly static.
- **ISR (Incremental Static Regeneration)**  
  Mix of static speed + periodic freshness.
- **Streaming SSR**  
  Faster perceived performance by sending partial HTML progressively.

### Framework mapping
- **Angular**: mostly CSR by default, Angular Universal for SSR.
- **React**: CSR by default; SSR via frameworks or custom server.
- **Next.js**: hybrid by default, supports SSR/SSG/ISR/streaming.

### Rendering decision diagram

```mermaid
flowchart TD
    A[Start: page/use-case] --> B{SEO critical?}
    B -->|No| C{Highly dynamic per user?}
    C -->|Yes| D[CSR or SSR with hydration]
    C -->|No| E[SSG]
    B -->|Yes| F{Content freshness needs}
    F -->|Near real-time| G[SSR or Streaming SSR]
    F -->|Minutes/hours acceptable| H[ISR]
    F -->|Rare updates| E
```

---

## 4) Application Architecture Patterns

### 4.1 Modular monolith (most common)
- Single deployable frontend
- Feature modules/domains (`catalog`, `checkout`, `profile`)
- Shared design system and utilities
- Best for most teams until org scale forces decomposition

### 4.2 Microfrontends
- Independent deploys by team/domain
- Integration via module federation, iframes, or edge composition
- Useful when many teams need independent release cycles
- Tradeoff: operational complexity, consistency, duplicated dependencies

### 4.3 Backend-for-Frontend (BFF)
- Frontend-specific API layer for shaping data
- Reduces over-fetching and client orchestration complexity
- Useful for web/mobile divergence and unstable downstream APIs

### High-level architecture

```mermaid
flowchart LR
    U[User Browser] --> CDN[CDN/Edge Cache]
    CDN --> FE[Frontend App: Angular/React/Next.js]
    FE --> BFF[BFF/API Gateway]
    BFF --> S1[User Service]
    BFF --> S2[Catalog Service]
    BFF --> S3[Payment Service]
    FE --> OBS[Telemetry: logs/metrics/traces]
```

---

## 5) State Management at Scale

### State categories
- **Server state**: API data with cache lifecycle (React Query/SWR, NgRx data)
- **Global client state**: auth/user preferences/theme/feature flags
- **Feature/local state**: component-level interaction state
- **URL state**: filters, pagination, sort order

### Recommended strategy
- Keep local state local.
- Keep server state in dedicated async cache library.
- Use global store only for truly shared client state.
- Keep shareable state in URL for deep-linking and collaboration.

### Tooling examples
- **Angular**: RxJS + NgRx/Akita/Signals depending on complexity
- **React**: Context + reducer for small global state; Zustand/Redux Toolkit for larger
- **Next.js**: server components for data + client state only where interaction needed

---

## 6) Performance Engineering

### Metrics to track
- LCP (Largest Contentful Paint)
- INP (Interaction to Next Paint)
- CLS (Cumulative Layout Shift)
- TTFB and hydration time
- JS bundle size and long tasks

### Core techniques
- Code splitting and route-level lazy loading
- Tree-shaking and dependency audits
- Image optimization (`next/image` or equivalent CDN transforms)
- Server-driven pagination and virtualization for large lists
- Preload critical resources; defer non-critical scripts
- Use edge caching and stale-while-revalidate

### Performance budget example
- Initial JS < 200 KB (gzipped) for landing page
- LCP < 2.5s on p75 mobile
- INP < 200ms at p75
- CLS < 0.1

---

## 7) Caching and Data Freshness

### Layers
- Browser cache
- CDN/edge cache
- App-level in-memory cache
- Query cache (React Query/SWR, custom RxJS cache)

### Cache strategy
- Static assets: long cache + hashed filenames
- API responses: short TTL + conditional requests (ETag/If-None-Match)
- User dashboards: stale-while-revalidate for fast perceived response
- Critical financial data: low TTL + explicit refetch + server validation

### Cache invalidation tactics
- Event-driven revalidation on mutation success
- Tag-based invalidation in Next.js data cache
- Versioned cache keys by tenant/user/permissions

---

## 8) Security in Frontend Systems

### Risks
- XSS via unsafe HTML/script injection
- Token leakage in localStorage
- CSRF for cookie-based sessions
- Dependency supply-chain attacks
- Sensitive data in logs or browser storage

### Practices
- Prefer httpOnly secure cookies for session tokens where possible
- Strict Content Security Policy (CSP)
- Sanitize user-generated HTML
- Use SameSite cookies and CSRF tokens when needed
- Pin and scan dependencies; monitor CVEs
- Never expose secrets in client bundles

---

## 9) Observability, Resilience, and Rollouts

### Observability
- Frontend error tracking (stack traces, source maps, release versions)
- Real user monitoring (Web Vitals + custom journey timings)
- Correlation IDs from frontend to backend

### Resilience patterns
- Retry with backoff for transient failures
- Circuit breaker semantics in data layer for flapping services
- Graceful degradation and fallback UIs
- Offline-friendly UX where meaningful (queues/sync indicators)

### Rollout strategy
- Feature flags with percentage rollout
- Canary releases by region/user cohort
- Kill switches for risky features

---

## 10) Real-World Scenarios and Solutions

## Scenario A: E-commerce Product Listing (High Traffic)
**Problem**
- Catalog pages became slow during sale events.
- API latency spiked; frontend rendered large product grids and filters.

**Symptoms**
- LCP > 4.5s on mobile
- High bounce rate on category pages
- Filter interactions lagged due to heavy client computation

**Solution**
1. Moved listing page to hybrid rendering:
   - Next.js ISR for category shell
   - Client fetch for user-specific personalization
2. Introduced BFF endpoint returning pre-computed filter facets.
3. Added CDN caching for anonymous traffic.
4. Implemented list virtualization and image lazy loading.
5. Added skeleton loaders and optimistic filter UI.

**Outcome**
- LCP improved to ~2.1s p75 mobile
- Conversion improved during peak event traffic
- Backend load reduced due to cache hit increase

---

## Scenario B: SaaS Dashboard (Complex Role-Based Data)
**Problem**
- Different roles needed different widgets/data permissions.
- Frontend had duplicated access checks across components.

**Solution**
1. Introduced centralized authorization schema in BFF response:
   - `allowedWidgets`
   - `allowedActions`
2. Created route and component guards:
   - Angular: route guards + structural directives
   - React/Next.js: guard components + server-side checks for protected pages
3. Standardized error and empty states for denied/limited access.

**Outcome**
- Reduced authorization bugs
- Faster onboarding for new developers
- Easier audits and compliance reviews

---

## Scenario C: Collaborative Editor (Near Real-Time)
**Problem**
- Frequent state conflicts and stale updates in collaborative editing.

**Solution**
1. Added WebSocket channel for real-time updates.
2. Introduced operation-based conflict resolution (OT/CRDT style, depending on doc model).
3. Split state:
   - local optimistic state for immediate interaction
   - authoritative server reconciliation stream
4. Persisted unsent operations with retry queue for flaky networks.

**Outcome**
- Significant drop in lost edits
- Better perceived responsiveness
- Clear sync status reduced user confusion

---

## 11) Interview Questions with Detailed Solutions

## Q1) Design a news feed frontend for 10M daily users.

### What interviewer expects
- Pagination/infinite scroll strategy
- Feed ranking fetch pattern
- Caching and prefetching
- Offline/poor-network behavior

### Solution approach
1. **Requirements**
   - Feed should load in <2s on average networks.
   - Support web + mobile web.
   - Personalized ranking per user.
2. **Architecture**
   - Next.js SSR for first chunk (SEO + fast first paint for public feed variants).
   - Client-side infinite scroll for subsequent pages.
   - BFF endpoint returns ranked cards with cursor.
3. **State**
   - Server state in query cache keyed by cursor.
   - Local state for UI-only interactions (expanded cards, muted items).
4. **Performance**
   - Virtualized list after threshold.
   - Image placeholders, responsive formats.
   - Prefetch next cursor near viewport end.
5. **Resilience**
   - Retry for transient failures.
   - Fallback to cached feed snapshot.
6. **Observability**
   - Track card render time, scroll depth, click-through, error rate.

### Tradeoffs
- SSR first chunk helps initial UX but adds server cost.
- Aggressive prefetch improves smoothness but can increase data usage.

---

## Q2) Design an admin dashboard with 30 widgets and real-time updates.

### Solution approach
1. **Widget architecture**
   - Each widget is an isolated module with:
     - data contract
     - loading/error/empty states
     - refresh policy
2. **Data layer**
   - Query cache per widget key.
   - Shared polling scheduler by priority.
   - WebSocket for high-priority widgets only (alerts/incidents).
3. **Layout**
   - Responsive grid and persisted user layout preferences.
4. **Permissions**
   - Server-driven widget allowlist by role.
5. **Performance**
   - Lazy mount below-the-fold widgets.
   - Batch and debounce refresh triggers.
6. **Resilience**
   - Partial failure tolerated; one widget failure should not crash dashboard.

### Diagram

```mermaid
flowchart TD
    A[Dashboard Shell] --> B[Widget Registry]
    B --> W1[Widget A]
    B --> W2[Widget B]
    B --> W3[Widget C]
    W1 --> DQ[Data Query Layer]
    W2 --> DQ
    W3 --> DQ
    DQ --> API[BFF/API]
    API --> WS[Realtime Gateway]
```

---

## Q3) Angular enterprise app is slowing down. How do you redesign?

### Diagnosis
- Large initial bundles from eager module loading
- Heavy change detection and expensive template computations
- Duplicate API calls from nested subscriptions

### Redesign
1. Introduce route-based lazy-loaded feature modules.
2. Use `OnPush` change detection and immutable update patterns.
3. Move expensive transforms to memoized selectors/pipes.
4. Consolidate API orchestration in facades/effects.
5. Add performance budgets in CI and bundle analyzer checks.

### Expected impact
- Smaller initial JS payload
- Reduced unnecessary rerenders
- Predictable data flow and fewer race conditions

---

## Q4) React app has inconsistent state across tabs and sessions.

### Solution
1. Classify state:
   - URL state for filters
   - server state for fetched data
   - local state for transient UI
2. Add synchronization:
   - `BroadcastChannel` for cross-tab updates
   - storage events fallback
3. Persist selective global state (not sensitive info).
4. Resolve stale cache with versioned query keys and invalidation events.

---

## Q5) Design search autocomplete with low latency globally.

### Solution
1. Debounced input (100-250ms) and cancel in-flight requests.
2. Edge-cached popular prefixes; dynamic user-specific ranking from origin.
3. Return top N fast suggestions first, stream richer metadata later.
4. Use typed fallback suggestions on API errors.
5. Track keystroke-to-suggestion latency and selection rate.

---

## 12) Topic-Wise Cheatsheets

### Angular-specific design tips
- Organize by feature modules, not technical layers only.
- Prefer standalone components where practical to reduce module complexity.
- Use RxJS operators carefully (`switchMap` for cancellation in search flows).
- Standardize state boundaries: component store vs global NgRx.
- Guard routes and preload strategically.

### React-specific design tips
- Co-locate state and logic with components first.
- Move async data to dedicated caching layer.
- Avoid broad context re-renders; split providers by domain.
- Use Suspense/transition patterns where beneficial.

### Next.js-specific design tips
- Pick rendering mode per route segment.
- Keep server components default when no client interactivity needed.
- Use edge middleware for lightweight auth/redirect checks.
- Revalidate strategically instead of full SSR for every request.

---

## 13) End-to-End Design Exercise Template (Interview)

Use this structure when answering:
1. Clarify requirements and scale.
2. Draw high-level architecture.
3. Pick rendering/data strategy.
4. Define state management boundaries.
5. Address performance/security/reliability.
6. Discuss tradeoffs and alternatives.
7. Add rollout + observability plan.

### Mini architecture template

```mermaid
flowchart LR
    Client[Web Client] --> Edge[CDN/Edge]
    Edge --> App[Angular/React/Next.js App]
    App --> BFF[BFF]
    BFF --> Services[Domain Services]
    App --> Obs[Monitoring + Analytics]
```

---

## 14) Common Mistakes to Avoid

- Putting all state into one global store without clear ownership.
- Choosing SSR everywhere without measuring cost and cacheability.
- Ignoring bundle governance and dependency bloat.
- Mixing auth logic deeply into UI components (hard to audit).
- No fallback UX for partial outages.
- Shipping without feature flags and observability.

---

## 15) Practice Set (With Self-Evaluation)

Try designing:
1. Video streaming homepage with personalized rails.
2. Multi-tenant analytics dashboard with role-based access.
3. Checkout flow with high reliability and fraud checks.
4. Social feed with infinite scroll and realtime notifications.
5. Global search with typo tolerance and ranking.

For each, self-check:
- Did I clarify scale and latency targets?
- Did I justify rendering strategy?
- Did I separate server/client/UI state?
- Did I include caching + invalidation?
- Did I handle failures and rollout safely?

---

## 16) Recommended Answer Style in Interviews

- Start broad, then drill down into one bottleneck.
- State assumptions explicitly.
- Use concrete metrics and budgets.
- Mention at least one fallback strategy.
- Always explain tradeoffs, not just the chosen solution.

This creates the impression of a senior engineer who designs for production, not just ideal scenarios.


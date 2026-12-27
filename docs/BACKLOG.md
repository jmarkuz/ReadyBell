# Backlog

Ordered by priority. Sizes: S ≤ ½ day, M ≈ 1–2 days, L > 2 days. IDs are referenced from [REVIEW.md](REVIEW.md).
Done items are kept at the bottom for context.
The ordered plan for what to do next, with specifications and status, is in [IMPROVEMENTS.md](IMPROVEMENTS.md).

## P0: before the first pilot restaurant

| ID | Task | Size | Notes |
|----|------|------|-------|
| P1 | Verify Web Push on real devices (Android Chrome, iOS Safari as Home-Screen PWA) with real VAPID keys over HTTPS | M | Cannot be automated here; checklist: subscribe, ready ping within 2 s, tap opens `/track/…`, expired endpoint is removed |
| P2 | Deploy to a real host with TLS, set a stable VAPID pair, create the platform operator with a bcrypt hash | S | `docs/DEPLOYMENT.md`; run `scripts/smoke.sh` against it |
| P3 | Backups + restore drill for PostgreSQL | S | `scripts/backup.sh`, `restore.sh`, `backup-drill.sh` + compose `backup` profile, see DEPLOYMENT.md (done, M4) |
| P4 | Customer gets the QR at the counter | M | Done (T12, reworked): QR shown by staff or on `/display`, "customer connected" signal; the claim-by-number flow was removed (unsafe) |

## P1: reliability and security

| ID | Task | Size | Notes |
|----|------|------|-------|
| R1 (done, T05) | Transactional outbox for `OrderReady` (and status events) | L | Today: save, then publish in-process; a crash in between loses the notification |
| S1 (done, T06) | Make tenant filtering structural: enable the filter once per request (or Hibernate `@TenantId`) instead of per repository method | M | Add a test that fails when a repository query ignores the tenant |
| S2 (done, T07) | Replace `/api/orders/stream?token=` with a short-lived single-use ticket | S | Avoids long-lived tokens in logs |
| S3 | Move the staff token out of `localStorage` (httpOnly cookie + CSRF) or shorten TTL/refresh | M | Decide with the threat model |
| S4 (done, T08) | Rate-limit public endpoints (`POST /api/sessions`, subscriptions) per IP | S | Redis-backed, like the login throttle |
| R2 (partly done) | Alerting on the Prometheus metrics. Custom meters and alert rules exist ([MONITORING.md](MONITORING.md)); Alertmanager routing is not set up | S | Nobody is notified when a rule fires |
| R3 (done, T19) | Run housekeeping on one node only (PostgreSQL advisory lock) | S | Every replica schedules it; the first to take the lock runs the round |

## P2: architecture follow-ups (from the review)

| ID | Task | Size |
|----|------|------|
| A1 | `OrderQueryUseCase` for list/poll so no controller touches `OrderRepository` | S |
| A2 | One place for exception mapping: move the two `PlatformAdminController` handlers into `GlobalExceptionHandler` (check response shapes first) | S |
| A3 (gone) | The dev test-data tool was removed together with its endpoints and the dashboard buttons | – |
| F1 (done, T11) | Per-restaurant sequential order numbers (`#101`) instead of UUID prefixes | M |
| U1 | Split `api.ts` into HTTP core + endpoint modules | M |
| U2 | Fix the 7 react-refresh warnings by separating context objects/hooks from providers (as done for the restaurant context) | S |

## P3: product and quality

| ID | Task | Size |
|----|------|------|
| Q1 (done, T10) | Browser E2E (Playwright): login, New order, QR link, customer sees READY | M |
| Q2 | i18n for the staff panel (uk/en); the customer page already has both | M | Mostly done (T24): sign-in, navigation, dashboard, orders table, status labels, new order, QR dialog, customer display, staff and settings. Left in English: the header (search, sound, theme), the date-range filter, the operator's restaurants page, error texts that come from the server |
| Q3 | Accessibility gaps from `UI_QUALITY.md` (skip link, status-change announcements, headings) and four colour pairs below 3:1. `aria-sort` and `aria-current` are done | M |
| Q4 | Customer page: "order cancelled" push (done, T23), order history of a session, add-to-home-screen prompt | M |
| Q5 | Decide the fate of `.kiro/specs/*` (historical specs): archive or delete the three UI/integration ones that no longer describe the code | S |
| Q6 (partly done) | Staff UX: status change from the QR dialog, edit order. Sound/vibration on new order (T13) and cancel are done | M |

## Done in the cleanup that produced this list

- Cycle `session` ↔ `ordering` removed; ArchUnit rules added (`ArchitectureTest`).
- Application-layer queries for restaurant profile, staff list and restaurant list.
- Duplicate `RestaurantNotFoundException` merged; Javadoc-only cross-imports removed; FQNs tidied.
- Dead code removed: unused client methods, MSW mock layer, Vite leftovers, H2 on the runtime classpath, stale READMEs.
- IDE and generated files untracked; API and development docs rewritten.

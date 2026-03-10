# Production Readiness Audit Checklist

Detailed criteria for each system area. Use during Step 2: AUDIT.

---

## Authentication

**✅ Done** when all pass. **⚠️ Partial** when some pass. **❌ Missing** when none.

- [ ] Real auth provider connected (Supabase Auth, NextAuth, Clerk, etc.)
- [ ] Auth middleware active and enforcing protection on private routes
- [ ] Login / signup flows functional with real credentials
- [ ] Session persistence (refresh tokens, cookie-based)
- [ ] Sign-out clears session everywhere (server + client)
- [ ] Password reset / forgot password flow
- [ ] Email verification (if required)
- [ ] Auth errors display user-friendly messages (not stack traces)
- [ ] No mock/localStorage-only auth in production paths
- [ ] Social auth providers (if applicable) configured

**Common gaps:**
- Middleware disabled (exports `middleware` but returns early)
- Auth uses localStorage mock instead of real provider
- No session refresh logic
- Protected routes accessible without login when JS disabled

---

## Authorization / Role-Gating

- [ ] Roles defined in database schema (not just frontend)
- [ ] Role stored on user profile server-side
- [ ] Server-side route guards in layout.tsx (not just client-side)
- [ ] API routes check role before responding (not just UI hiding)
- [ ] Unauthorized access returns 401/403, not empty data
- [ ] Role assignment happens during onboarding (not defaulting to one role)
- [ ] Admin/organizer cannot access player-only routes and vice versa
- [ ] RLS policies enforce data access at database level
- [ ] Role changes take effect without requiring re-login

**Common gaps:**
- Role-gating only on frontend (URL path detection, hidden buttons)
- API routes return data to any authenticated user regardless of role
- RLS policies exist but are never exercised (mock mode bypasses DB)
- No UI for role assignment during onboarding

---

## Database & Migrations

- [ ] All required tables created via migrations (not ad-hoc)
- [ ] Migrations are idempotent and run-ordered
- [ ] Foreign key constraints defined
- [ ] Indexes on columns used in WHERE clauses and JOINs
- [ ] RLS enabled on all tables with user data
- [ ] Default values set for required fields
- [ ] ENUM types match what the application sends
- [ ] No orphaned tables or columns from old schemas
- [ ] Seed data or fixtures for development
- [ ] Migration to production is documented

**Common gaps:**
- Tables exist in migration files but foreign keys missing
- No indexes on `organization_id`, `user_id`, `status` filter columns
- RLS policies written but never tested with real auth
- ENUM values in DB don't match TypeScript enum values

---

## API Routes

- [ ] All CRUD operations implemented for every resource
- [ ] Request bodies validated (Zod or equivalent)
- [ ] Validation errors return 400 with field-level messages
- [ ] Auth checked on every protected route (not just some)
- [ ] Role authorization checked where required
- [ ] DB errors handled gracefully (no stack traces to client)
- [ ] 404 returned for missing resources (not 200 with null)
- [ ] Consistent response shape across all routes
- [ ] Pagination implemented for list endpoints (not returning all rows)
- [ ] Rate limiting on sensitive endpoints (auth, invites)

**Common gaps:**
- GET routes exist but POST/PATCH/DELETE missing
- No validation — any payload shape accepted
- Auth check on GET but not on POST for same resource
- Returns 200 with `{ data: null }` instead of 404
- List endpoints return unlimited rows

---

## Frontend Pages

- [ ] Every route in the router renders something (no blank pages)
- [ ] Loading states shown during data fetch (skeleton or spinner)
- [ ] Error states handled (not blank screen on API failure)
- [ ] Empty states shown when no data (not blank)
- [ ] Navigation links all resolve to valid routes
- [ ] No hardcoded mock/demo data visible on production paths
- [ ] Breadcrumbs or back navigation where appropriate
- [ ] Page titles set correctly (browser tab, SEO)
- [ ] No console errors on page load
- [ ] No TypeScript `any` or unhandled promise rejections visible

**Common gaps:**
- Pages that fetch data show blank white screen while loading
- Pages that error out show blank white screen
- Hardcoded demo arrays still in page components
- Clicking nav items causes 404

---

## Mobile Responsiveness

- [ ] Viewport meta tag present
- [ ] No horizontal scroll on any page at 375px width
- [ ] All touch targets ≥ 44px height
- [ ] Navigation works on mobile (hamburger, drawer, or bottom tabs)
- [ ] Tables either scroll horizontally or convert to card layout
- [ ] Modals/dialogs don't overflow viewport
- [ ] Forms are usable with mobile keyboard (no obscured inputs)
- [ ] Images don't overflow containers
- [ ] Font sizes readable without zooming (≥ 14px body)
- [ ] Sidebar hidden on mobile, replaced with mobile nav

**Common gaps:**
- Data tables overflow horizontally with no scroll wrapper
- Sidebar nav visible on mobile (takes up full width)
- Buttons too small for touch (padding < 12px)
- Grid uses fixed column counts without responsive breakpoints
- Modal backdrop doesn't scroll on mobile

---

## Forms

- [ ] All inputs have visible labels
- [ ] Required fields marked
- [ ] Inline validation errors appear on blur or submit
- [ ] Submit button disabled while submitting
- [ ] Submit button shows loading indicator while submitting
- [ ] Success feedback after submit (toast, redirect, or message)
- [ ] Error feedback if API fails (toast with error message)
- [ ] Form resets or clears after successful submit
- [ ] Keyboard navigation works (Tab order logical)
- [ ] File uploads work if applicable

**Common gaps:**
- No validation at all (any value submits)
- Submit button stays enabled during request (double-submit possible)
- No feedback after submit (user doesn't know if it worked)
- Errors from API not displayed (silent failures)

---

## Loading / Empty / Error States

- [ ] Every data-fetching page has a loading skeleton
- [ ] Every data-fetching page has an error state with retry
- [ ] Every list page has an empty state with appropriate CTA
- [ ] Global error boundary catches unexpected crashes
- [ ] 404 pages exist for all route groups
- [ ] Network errors show user-friendly message (not "fetch failed")
- [ ] Toast notifications for async operations

**Common gaps:**
- Pages show blank white screen during load
- No retry button on error state
- Empty state missing — users see nothing and don't know why
- Errors log to console but show nothing to user

---

## Third-party Integrations

### Payment (Stripe)
- [ ] Checkout flow functional end-to-end
- [ ] Webhook handler receiving and processing events
- [ ] Subscription status synced to DB
- [ ] Billing portal accessible
- [ ] Failed payment handling and dunning

### Email
- [ ] Transactional emails send (invites, welcome, reset)
- [ ] Email templates rendered correctly
- [ ] Unsubscribe link present
- [ ] From address configured (not noreply@localhost)

### Analytics
- [ ] Page views tracked
- [ ] Key events tracked (signup, purchase, key actions)
- [ ] No PII in event data

### Storage
- [ ] File uploads go to correct bucket
- [ ] Public/private bucket access configured correctly
- [ ] File size limits enforced
- [ ] Accepted file types validated

---

## Testing

- [ ] E2E tests cover critical user paths (auth, core feature, payment)
- [ ] Tests pass in CI (not just locally)
- [ ] Tests are deterministic (no flaky timing issues)
- [ ] Happy paths tested
- [ ] Error/edge cases tested
- [ ] API security tests (unauthorized access rejected)

---

## Security

- [ ] Security headers set (CSP, X-Frame-Options, HSTS, etc.)
- [ ] No secrets in client-side code or git history
- [ ] User input sanitized before DB queries
- [ ] No SQL injection vectors (using parameterized queries or ORM)
- [ ] File uploads validated (type, size, content)
- [ ] Rate limiting on auth endpoints
- [ ] CORS configured correctly (not `*` in production)
- [ ] Dependency audit clean (no known CVEs in dependencies)

---

## Deployment Readiness

- [ ] All required env vars documented in `.env.example`
- [ ] Build passes without errors (`npm run build` or equivalent)
- [ ] No TypeScript errors in build output
- [ ] No lint errors in build output
- [ ] Production environment variables set in deployment platform
- [ ] Database migration runbook exists
- [ ] Rollback plan documented
- [ ] Health check endpoint exists (`/api/health` or similar)
- [ ] Error monitoring configured (Sentry, Datadog, etc.)
- [ ] Logging configured for production (structured, not console.log)

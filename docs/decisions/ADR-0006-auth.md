---
status: accepted
created: 2026-04-19
updated: 2026-04-19
---

# ADR-0006 — Auth: SSO-only (Google + Apple), via Passport

**Status:** accepted.

## Decision

- **No email/password registration.** SSO only.
- **Providers at launch:** Google and Apple.
- **Implementation:** `@nestjs/passport` with `passport-google-oauth20` and `passport-apple` strategies.
- **Session model:** HttpOnly, Secure, SameSite=Lax cookies on apex domain (`.recis.app`).
- **User identity:** a single `User` row keyed by internal id; one or more `AuthIdentity` rows (provider + provider_user_id + email) link to it, so a user can later link both Google and Apple without duplication.

## Rationale

- **Simplicity for user:** tap "Continue with Google" or "Continue with Apple," done.
- **No password infra:** no reset flows, no password storage liability, no brute-force surface.
- **Covers ~100% of AR mobile users:** Google via Android/Gmail, Apple via iPhone. Both mandatory for App Store compliance if we later ship iOS.
- **Passport:** canonical NestJS integration, battle-tested, no vendor lock-in, zero cost.

## Apple-specific requirements (do NOT skip in planning)

- **Apple Developer account required** ($99/year). Non-optional for Sign in with Apple.
- Apple sends **name and email only on first authentication**. Persist immediately to the User row on first callback.
- Apple supports **private email relay**: we may receive a forwarding address (`something@privaterelay.appleid.com`). Treat email as an opaque identifier; don't rely on its format or deliverability without testing.
- `client_secret` must be a **JWT signed with the Apple private key**, rotating at most every 6 months. `passport-apple` generates this; we need to supply Team ID, Key ID, Service ID, and the `.p8` private key via env vars.
- Apple requires a valid configured **return URL** (must be HTTPS and match the Services ID registration exactly). Staging and prod need separate Services IDs, or both registered on one.

## Google-specific notes

- Straightforward: OAuth 2.0 client in Google Cloud Console, authorized redirect URIs.
- Returns `email`, `email_verified`, `name`, `picture` reliably.
- Set `prompt=select_account` to let users switch accounts easily.

## User data model implications

(See also `../data/domain-model.md`.)

```
User
  id, handle, display_name, email, avatar, language, city, country, created_at, ...

AuthIdentity
  id, user_id (FK), provider ('google' | 'apple'), provider_user_id, email, created_at
  UNIQUE (provider, provider_user_id)
```

- `email` on User is the "display/contact" email; may differ from the provider email (especially Apple relay).
- A user can link multiple providers to the same account (stretch goal; not MVP). At MVP, two SSO sign-ins with different emails = two accounts.

## Onboarding flow

1. User clicks "Continue with Google" (or Apple) on Astro frontend.
2. Redirect to `https://api.recis.app/auth/:provider`.
3. NestJS Passport strategy redirects to provider, user consents.
4. Provider redirects back to `https://api.recis.app/auth/:provider/callback`.
5. Strategy verifies, NestJS finds/creates `AuthIdentity` and `User`.
6. On first-ever login, redirect to `/onboarding` to pick a handle, confirm language, confirm city. Otherwise, redirect to app.
7. Session cookie issued, set on `.recis.app`.

## CSRF

- OAuth uses `state` parameter for CSRF protection on the auth flow itself.
- For authenticated API calls from frontend → backend, use SameSite=Lax cookies + an additional CSRF token for state-changing requests (or use `SameSite=Strict` and forgo CSRF token — TBD during impl).

## Logout

- `POST /auth/logout` → clears session cookie. No provider-side logout (too invasive).

## Alternatives considered

- **Better Auth:** modern, framework-agnostic TS library with Google+Apple providers. Viable; chose Passport for NestJS idiomatic fit and maturity. Revisit if Passport becomes painful.
- **Clerk / Auth0 / WorkOS:** excellent managed DX, but vendor lock-in and cost. Rejected for now.
- **Supabase Auth standalone:** awkward alongside self-managed NestJS + Postgres.
- **Magic links / email codes:** rejected — user explicitly wants no email-based registration.

## Revisit criteria

- Demand for additional providers (Spotify login to seed followed artists is attractive — possible v2).
- If Passport's Apple strategy lags behind Apple's spec changes, consider switching or forking.
- If we ever expose a public API, add OAuth-as-provider or API keys in a new ADR.
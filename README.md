# UPAY Android Starter

This is an installable web-app starter (PWA) for Android. It is **not yet a real-money wallet**. It deliberately has no live payment credentials, no stored customer funds, and no enabled transfer/deposit actions.

## Run on Android
1. Extract this ZIP.
2. Host the folder on an HTTPS static host (or run it from a local development server).
3. Open the hosted URL in Chrome on Android.
4. Use Chrome menu → **Install app** / **Add to Home screen**.

Opening `index.html` directly may show the interface, but service-worker installation requires HTTPS or localhost.

## What is included
- UPAY green/white dashboard
- Home, add-money, transfer, bills, airtime and profile screens
- Explicit disabled states until a regulated payment integration exists
- PWA manifest and offline shell caching

## Required before real money
1. Establish the correct CBN regulatory route: obtain the relevant licence or operate through a properly contracted licensed financial institution/payment provider. Confirm the exact model with Nigerian payments counsel and the CBN.
2. Complete business onboarding with a provider. Provider approval is not automatic.
3. Build a secure backend (for example, a managed server environment) with authentication, KYC workflow, ledger, idempotency, audit logs, limits, reconciliation and fraud monitoring.
4. Keep provider secret keys only in server-side secret storage. Never put them in Android/web client code.
5. Implement signed webhook verification and provider-side status verification. Never credit a wallet based only on a client success screen.
6. Complete security testing, privacy/data-protection review, operational support and incident-response procedures.

## Suggested production architecture
- Android client: native Kotlin or Flutter
- Backend: authenticated API + PostgreSQL ledger
- Payment rails: licensed provider/partner, selected after commercial and regulatory onboarding
- Ledger: immutable double-entry journal; balances derived from posted entries
- Security: TLS, device/session controls, rate limits, transaction PIN with secure hashing, step-up authentication, audit trails

## Important
The interface is a starter, not a certified banking product. Do not collect real BVN, NIN, card PIN, OTP or bank credentials in this starter.

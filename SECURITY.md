# Security policy

Echo Invoice handles tenant billing, payment links, and Stripe webhook processing. The
authoritative production runtime is the FastAPI service on FORGE (`app.py`); `src/index.ts` is
the legacy Cloudflare Worker edge surface, retained as reference. Both enforce the same
fail-closed `X-Echo-API-Key` authentication boundary on non-public routes, and Stripe webhooks
verify HMAC signatures rather than trusting the API key.

## Supported version

Security fixes target the current `main` branch and the currently deployed release of the
Python runtime. Historical commits are retained for evidence and are not patched in place.

## Report a vulnerability

Do not open a public issue for a suspected vulnerability. Send a private report to
`security@echo-op.com` with:

- affected revision, endpoint, and which runtime (Python or Worker);
- reproduction steps and expected impact;
- whether authentication (`X-Echo-API-Key`), Stripe webhook signature verification, payment or
  invoice data handling, or credential/secret loading (`PGPASSWORD`, `STRIPE_SECRET_KEY`,
  `STRIPE_WEBHOOK_SECRET`, `MINIO_*`) may be involved;
- safe contact details for follow-up.

Never include a live secret, customer payment detail, or unredacted invoice/client record in a
report.

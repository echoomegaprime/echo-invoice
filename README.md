# Echo Invoice

Multi-tenant invoice, estimate, expense, recurring-billing, and Stripe payments API for ECHO
OMEGA PRIME. Tenants, clients, invoices, payments, estimates, recurring schedules, expenses,
tax rates, credits, AI risk/optimization scoring, and a public Stripe payment portal, with an
append-only activity log.

## Runtime

The authoritative production runtime is the FastAPI service `app.py`, deployed as
`echo-invoice.service` on FORGE. `src/index.ts` (with `wrangler.toml`) is the original
Cloudflare Worker implementation, kept in the repository as a reference/legacy edge surface; it
is not the production deployment target. See [PYTHON_RUNTIME.md](PYTHON_RUNTIME.md) for Python
installation, required credentials, and the staging-first deployment gate.

## Security

- All routes other than the public Stripe return pages and `/health` require a matching
  `X-Echo-API-Key` header (constant-time compare, fails closed on misconfiguration).
- Stripe webhooks are verified by HMAC signature, never by API key.
- All SQL is parameterized; no string-built queries.

Report vulnerabilities per [SECURITY.md](SECURITY.md), never as a public issue.

## Verify

~~~powershell
python -m pip install -r requirements-dev.txt
python -m pytest -q
npm install
npm exec tsc -- --noEmit
~~~

## License

See [LICENSE](LICENSE). Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md).

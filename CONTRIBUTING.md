# Contributing

Thank you for improving Echo Invoice. This is a public, proprietary billing-infrastructure
project: contributions are welcome for review, but repository visibility does not grant a
general use or redistribution license.

## Development path

1. Open an issue describing the billing/invoicing behavior being changed.
2. Create a focused branch from current `main`.
3. Add a failing test before changing authentication, payment handling, or webhook
   verification.
4. Validate the Python runtime, and typecheck the Worker, before opening a pull request:

   ```powershell
   python -m pip install -r requirements-dev.txt
   python -m pytest -q
   npm install
   npm exec tsc -- --noEmit
   ```

5. Open a pull request using the repository template and include exact command output.

## Pull-request requirements

- No secrets, live Stripe keys, private evidence, customer payment data, or personal
  information are included.
- No stubs, placeholders, skipped security checks, or self-asserted readiness.
- Changes to the `X-Echo-API-Key` authentication boundary or Stripe webhook signature
  verification are called out explicitly in the pull request description.

## Objective

Describe the billing/invoicing behavior this change adds or fixes.

## Evidence

- Exact source revision:
- Python test output:
- Worker typecheck (`tsc --noEmit`) output:
- Negative paths exercised:
- Hosted CI run:

## Security and release impact

- [ ] No secrets, live Stripe keys, private evidence, customer payment data, or personal
      information are included.
- [ ] The `X-Echo-API-Key` authentication boundary and Stripe webhook signature verification are
      unchanged, or the change is called out explicitly.
- [ ] Staging-first deployment and rollback implications are documented.
- [ ] Unrelated repository history and license boundaries are preserved.

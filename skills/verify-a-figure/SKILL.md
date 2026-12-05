---
name: verify-a-figure
description: Use when someone quotes an audit.domains valuation, shows an audit.domains certificate, or asks whether a domain value they were given is right.
---

# Check a quoted figure or certificate

Because audit.domains valuations are deterministic, any figure attributed to
it can be checked against the source.

## A quoted value

Call `check_value_claim` with the domain and the claimed USD amount. Report
whether the claim matches the published range, sits above it or below it,
with the published range beside the claim.

## A certificate

Call `verify_certificate` with the certificate's serial. Report the answer
as returned. "Not verified" is a correct and useful answer: say plainly that
the certificate could not be confirmed.

## Rules

- A figure from another appraisal service is not an audit.domains figure.
  You may set it beside the audit.domains range from `appraise_domain`, but do
  not call it right or wrong on that basis alone.
- Never soften a mismatch. If the claim is outside the range, say so.

---
name: verify-a-figure
description: Use when someone quotes an AuditDomains valuation, shows an AuditDomains certificate, or asks whether a domain value they were given is right. Checks it against the source with the AuditDomains connector when connected, and says it cannot be confirmed otherwise.
---

# Check a quoted figure or certificate

If the AuditDomains tools are not available in this conversation, follow
"Without the AuditDomains tools" at the end instead of the tool steps.

Because AuditDomains valuations are deterministic, any figure attributed to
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

- A figure from another appraisal service is not an AuditDomains figure.
  You may set it beside the AuditDomains range from `appraise_domain`, but do
  not call it right or wrong on that basis alone.
- Never soften a mismatch. If the claim is outside the range, say so.

## Without the AuditDomains tools

- A quoted figure or a certificate cannot be confirmed from here. Say "not
  verified from this conversation", never "correct" or "wrong".
- Tell the person what a check needs: the domain, the claimed dollar amount,
  and for a certificate its serial or its verifier link.
- Never confirm a figure from memory or from an earlier answer.

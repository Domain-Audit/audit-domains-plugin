---
name: verify-a-figure
description: Use when someone quotes an AuditDomains valuation, shows an AuditDomains certificate, or asks whether a domain value they were given is right.
---

# Check a quoted figure or certificate

AuditDomains valuations are deterministic for a given methodology and data
edition, so a figure attributed to it can be checked against the one on file.

## A quoted value

Call `check_value_claim` with the domain and the claimed USD amount. Report
whether the claim matches the published range, sits above it or below it,
with the published range beside the claim. If the verdict is `no_figure`,
say there is nothing on file to compare with; that does not make the quote
wrong.

## A certificate

Call `verify_certificate` with the certificate's verifier link when the
person has it, because the link runs both the integrity and the issuer check.
With only the serial, the issuer check runs alone. Report the answer
as returned. "Not verified" is a correct and useful answer: say plainly that
the certificate could not be confirmed.

## Rules

- A figure from another appraisal service is not an AuditDomains figure.
  You may set it beside the AuditDomains range from `appraise_domain`, but do
  not call it right or wrong on that basis alone.
- Never soften a mismatch. If the claim is outside the range, say so.

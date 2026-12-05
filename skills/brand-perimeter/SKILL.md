---
name: brand-perimeter
description: Use when someone asks about protecting a brand's domains, look-alike or typo domains, DNS email security (SPF, DKIM, DMARC), or which defensive registrations to make.
---

# Audit a brand's domain perimeter

1. Call `audit_namespace_perimeter` with the brand's main domain. It returns
   the DNS control status (for example email authentication records) and the
   look-alike names around it, marking which are registered by someone else
   and which are unclaimed.
2. For the unclaimed look-alikes worth holding, call
   `check_domain_availability` to confirm their status today.
3. For any registered look-alike that matters, call `inspect_domain` to see
   whether it serves a site or receives email.

## Report

- Group the findings: email and DNS controls first, then look-alikes held by
  others, then unclaimed look-alikes.
- State each finding as what the record shows. Do not accuse the holder of a
  look-alike of bad intent; registration alone does not show intent.
- Missing DMARC or SPF is a fact to fix, worded plainly, with the record
  name it belongs at.

---
name: brand-perimeter
description: Use when someone asks about protecting a brand's domains, look-alike or typo domains, DNS email security (SPF, DKIM, DMARC), or which defensive registrations to make. Uses the AuditDomains connector's tools when connected, and the records the person provides otherwise.
---

# Audit a brand's domain perimeter

If the AuditDomains tools are not available in this conversation, follow
"Without the AuditDomains tools" at the end instead of the tool steps.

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

## Without the AuditDomains tools

- Email controls: ask the person to paste the domain's TXT records and the
  TXT record at its `_dmarc` name. An SPF record starts with `v=spf1`; one
  ending in `-all` refuses other senders, `~all` only marks them, and `+all`
  allows anyone. A DMARC record starts with `v=DMARC1` and its `p=` value is
  `none`, `quarantine` or `reject`. Report what the pasted records say.
- Look-alikes: list the kinds worth checking, with examples built from the
  brand's own name: a missing, doubled or swapped letter, a neighbouring-key
  typo, a hyphen added or removed, the same label under other extensions,
  and letters replaced by look-alike characters from another script.
- Say plainly that you have not checked which of these are registered, and
  that a record you were not shown is UNKNOWN.

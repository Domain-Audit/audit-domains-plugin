---
description: Vet a domain before buying it (owner's DNS ask, appraisal range, public record)
argument-hint: <domain> [asking price in USD]
---

Vet the domain listed after ARGUMENTS at the end of this prompt before a buy
decision; an asking price in USD may follow it. If no domain is listed, ask
for one.

Follow the vet-before-buying skill: `check_for_sale_dns`, then
`preflight_vet` (give it the asking price only if one was stated), then
`inspect_domain`. Report the ask, the range, the verdict with its numbers and
the record. Do not recommend buying or not buying.

If the AuditDomains tools are not available in this conversation, follow the
skill's section for working without them.

---
description: Vet a domain before buying it (owner's DNS ask, appraisal range, public record)
argument-hint: <domain> [asking price in USD]
---

Vet this domain before a buy decision: $ARGUMENTS

Follow the vet-before-buying skill: `check_for_sale_dns`, then
`preflight_vet` (pass askUsd only if a price was given above), then
`inspect_domain`. Report the ask, the range, the verdict with its numbers and
the record. Do not recommend buying or not buying.

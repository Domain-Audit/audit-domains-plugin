---
name: appraise-domain
description: Use when someone asks what a domain name is worth or how two or more domain names compare in value. Returns AuditDomains' deterministic appraisal range with the evidence behind it, and recorded sales where available. An appraisal is an estimate, not financial advice.
---

# Appraise a domain name

AuditDomains prices a name deterministically: for a given methodology and
data edition the same name returns the same figure, so a figure you quote can
be re-checked.

## One name

1. Call `appraise_domain` with the name.
2. Report the **range** (low to high) first, then the central figure. Never
   quote the central figure alone: the range is the honest answer, and the
   tool returns it for that reason.
3. If the answer includes recorded comparable sales, name two or three with
   their year and price. If it includes none, say so; do not invent comps.
4. Quote the citation text the answer returns under citeAs, and link the
   report page once, as the source.

If the name is outside the published catalog, the tool says so and returns a
link where the same engine runs in the reader's own browser. Give that link
on; do not estimate a figure yourself.

## Several names

- Two to ten names, "which is worth more": call `compare_domains`.
- A knockout ranking, "which of these should I pick": call `run_bracket`.

`run_bracket` returns winners and tiers only, with no values. When
`compare_domains` reports that two names' ranges overlap, say plainly that
the ranking does not separate them.

## What the score is not

The engine's internal 0 to 100 score is a model score, not a probability of
sale. Never present it as "an 80% chance". Measured accuracy is
published on the AuditDomains accuracy page.

## Market context

For "what have .ai names sold for" or "recent sales above $100,000", call
`search_recorded_sales` with the extension, keyword or minimum price, and
report the sales with their source and date.

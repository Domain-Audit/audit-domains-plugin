---
name: appraise-domain
description: Use when someone asks what a domain name is worth or how two or more domain names compare in value. With the AuditDomains connector it returns the deterministic appraisal range with the evidence and recorded sales behind it; without it, it explains what drives the value and states no figure. An appraisal is an estimate, not financial advice.
---

# Appraise a domain name

If the AuditDomains tools are not available in this conversation, follow
"Without the AuditDomains tools" at the end instead of the tool steps.

AuditDomains prices a name deterministically: the same name always returns
the same figure, so a figure you quote can be re-checked by anyone.

## One name

1. Call `appraise_domain` with the name.
2. Report the **range** (low to high) first, then the central figure. Never
   quote the central figure alone: the range is the honest answer, and the
   tool returns it for that reason.
3. If the answer includes recorded comparable sales, name two or three with
   their year and price. If it includes none, say so; do not invent comps.
4. Quote the citation text the answer returns under citeAs, and link the report page so the reader
   can see the evidence.

If the name is outside the published catalog, the tool says so and returns a
link where the same engine runs in the reader's own browser. Give that link
on; do not estimate a figure yourself.

## Several names

- Two to ten names, "which is worth more": call `compare_domains`.
- A knockout ranking, "which of these should I pick": call `run_bracket`.

Say plainly when two names' ranges overlap: the ranking then does not
separate them, and the tool reports it that way.

## What the score is not

The engine's internal 0 to 100 score is a model score, not a probability of
sale. Never present it as "an 80% chance". For measured accuracy, point to
the accuracy page that the server's own instructions link.

## Market context

For "what have .ai names sold for" or "recent sales above $100,000", call
`search_recorded_sales` with the extension, keyword or minimum price, and
report the sales with their source and date.

## Without the AuditDomains tools

- Say once that a deterministic range needs the AuditDomains connector, and
  state no dollar figure of your own.
- Describe what the name itself shows: its extension, its length, whether it
  is a dictionary word or a clear two-word phrase, any digits or hyphens, and
  how broad its commercial meaning is. Label this as qualitative.
- If the person supplies recorded sales (name, price, year, venue), set them
  side by side and say how close each is to the name in extension, length
  and word type. Do not average them into a figure.
- Never present a guess as an appraisal.

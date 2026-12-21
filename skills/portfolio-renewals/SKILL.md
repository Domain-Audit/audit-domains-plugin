---
name: portfolio-renewals
description: Use when someone owns several domain names and asks when they expire or which to renew. With the AuditDomains connector it reads each expiry date from the registry and sets an appraisal range beside it; without it, it builds the same table from the dates and fees the person provides.
---

# Renewal triage for a domain portfolio

If the AuditDomains tools are not available in this conversation, follow
"Without the AuditDomains tools" at the end instead of the tool steps.

1. Collect the names. Accept a pasted list, one per line or comma separated.
2. Call `check_portfolio_renewals` with the list. It returns each name's
   expiry date from the registry and orders the list by expiry.
3. For names that expire within 90 days, call `compare_domains` (up to ten
   at a time) to set their appraisal ranges side by side.
4. Present a table: name, expiry date, days left, appraisal range. Put names
   that expire within 30 days first.

## Rules

- The renew or drop decision is the owner's. You may point out a name whose
  whole range sits below its likely renewal cost, but say it is the owner's
  call.
- A name whose registry record could not be read is listed as UNKNOWN expiry,
  never left out.

## Without the AuditDomains tools

- Ask for each name's expiry date and yearly renewal fee, as the registrar
  account shows them.
- Present the same table ordered by days left, with the yearly fee in place
  of the appraisal range. A name with no date given is listed as UNKNOWN
  expiry, never left out.
- State no dollar value for any name, and leave the renew or drop decision
  to the owner.

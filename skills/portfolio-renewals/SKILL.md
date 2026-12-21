---
name: portfolio-renewals
description: Use when someone owns several domain names and asks when they expire or which to renew, with each name's appraisal range beside its expiry date.
---

# Renewal triage for a domain portfolio

1. Collect the names. Accept a pasted list, one per line or comma separated.
2. Call `check_portfolio_renewals` with the list. It returns each name's
   expiry date from the registry and orders the list by expiry. Where it also
   returns a renew, drop or unsettled reading, report that as arithmetic with
   the assumption the tool states, not as advice.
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

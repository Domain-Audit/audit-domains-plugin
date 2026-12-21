---
description: Triage a domain portfolio by expiry date and appraisal range
argument-hint: <domain> <domain> ...
---

Triage renewals for the domains listed after ARGUMENTS at the end of this
prompt. If none are listed, ask for them.

Follow the portfolio-renewals skill: `check_portfolio_renewals`, then
`compare_domains` for names that expire within 90 days, then one table
ordered by days left.

If the AuditDomains tools are not available in this conversation, follow the
skill's section for working without them.

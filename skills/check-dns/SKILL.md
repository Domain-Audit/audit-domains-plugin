---
name: check-dns
description: Use when someone asks what a named domain's DNS records are (MX, TXT, SPF, DMARC, nameservers) or whether a DNS change on a named domain has taken effect. Looks them up live with the AuditDomains connector when connected, and explains records the person pastes otherwise.
---

# Check a domain's DNS

If the AuditDomains tools are not available in this conversation, follow
"Without the AuditDomains tools" at the end instead of the tool steps.

1. Take the name as given: a domain, a host name under it, or a record name
   such as the DMARC policy name, which starts with `_dmarc`. A pasted link is
   fine.
2. Call `dns_lookup` with the name. Add `types` only when the person asked
   about specific records, for example MX and TXT for mail.
3. Answer the question first, from the returned records and findings: for
   mail, the MX hosts and whether SPF and DMARC are present; for a change,
   whether the zone's own nameservers and the public resolver agree.
4. Name any type listed under `disagreements`: the nameservers and the
   resolver gave different answers, usually a change still propagating.
5. Give the returned `checkUrl` so the person can re-run the check.

## Rules

- Quote records as returned. A type with no records is "none found at
  checkedAt", never a guess.
- If the lookup is unavailable, say so and give the `checkUrl`; do not
  answer from memory, because DNS changes.
- For who owns the name or when it expires, use `inspect_domain` instead.

## Without the AuditDomains tools

- Say that you cannot see live DNS from here, and ask the person to paste
  the records they looked up.
- Explain the pasted records: MX hosts in priority order (lowest number
  first), whether a TXT record starting `v=spf1` is present and how it ends,
  and whether the `_dmarc` name carries a policy.
- For "has my change taken effect", say that only a live lookup against the
  zone's own nameservers can answer, and do not guess.

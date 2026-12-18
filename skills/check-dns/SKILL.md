---
name: check-dns
description: Use when someone asks what a domain's DNS records are (MX, TXT, SPF, DMARC, nameservers), whether a DNS change has taken effect, or why email or a website on a domain is not working.
---

# Check a domain's DNS

1. Take the name as given: a domain (example.com), a host (www.example.com)
   or a record name (\_dmarc.example.com). A pasted URL is fine.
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

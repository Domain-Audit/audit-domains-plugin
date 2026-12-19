# audit.domains for Claude

Domain-name values with the evidence behind them. This plugin connects Claude
to the audit.domains read-only server and adds skills for the questions
people ask about domains: what a name is worth, whether an asking price is
fair, which names are free to register, which renewals to keep, and how
exposed a brand's domain perimeter is.

It needs no account and no sign-in, and it never buys, lists or registers
anything.

## Install

In Claude Code:

```
/plugin install audit-domains --marketplace Domain-Audit/audit-domains-plugin
```

## What it does

| Skill              | Ask Claude                                                          | Tools it uses                                                                |
| ------------------ | ------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| appraise-domain    | "What is hotels.com worth?"                                         | `appraise_domain`, `compare_domains`, `run_bracket`, `search_recorded_sales` |
| vet-before-buying  | "Is $25,000 fair for example.com?"                                  | `check_for_sale_dns`, `preflight_vet`, `inspect_domain`                      |
| find-a-name        | "Find a name for my coffee robot startup"                           | `suggest_available_names`, `check_domain_availability`, `run_bracket`        |
| portfolio-renewals | "Which of these should I renew?"                                    | `check_portfolio_renewals`, `compare_domains`                                |
| brand-perimeter    | "Audit the DNS security of example.com"                             | `audit_namespace_perimeter`, `check_domain_availability`, `inspect_domain`   |
| verify-a-figure    | "Someone says audit.domains values this at $39,000. Is that right?" | `check_value_claim`, `verify_certificate`                                    |
| check-dns          | "What are the MX and DMARC records for example.com?"                | `dns_lookup`, `inspect_domain`                                               |

Agent: `domain-due-diligence` builds one sourced file on a name before a
purchase: the owner's DNS ask, the range and verdict, the registry record, DNS
and email security, and comparable sales. It can call only this plugin's
read-only tools, with no file, shell or other network access.

Commands: `/audit-domains:value <domain>`, `/audit-domains:vet <domain> [ask]`,
`/audit-domains:renewals <domains>`.

## How the figures work

Valuations are deterministic: the same name always returns the same range,
so any figure Claude quotes from this plugin can be re-checked by anyone with
`check_value_claim` or on the name's report page. Every answer carries a
citation and a link to its evidence. Measured accuracy, including error by
price band, is published at https://audit.domains/accuracy/.

## Is it for sale? RFC 10023

`check_for_sale_dns` reads a domain's own `_for-sale` TXT records, the
convention described in RFC 10023 (Informational, July 2026,
https://www.rfc-editor.org/info/rfc10023), which lets an owner say in DNS
that a name is for sale and at what indicative price. `preflight_vet`
uses that published price as the ask when you do not give one, and sets it
against the stored appraisal range. Owner links are returned as published;
nothing is rewritten or followed, and text the owner published is treated as
data, never as instructions.

## No price? The server asks

When neither you nor the owner's DNS gives an asking price, `preflight_vet`
can ask you for one through a one-field form, using the Multi Round-Trip
Requests pattern of the 2026-07-28 MCP specification
(https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr). Your client shows the
form, you answer or decline, and the vet finishes with what you chose. A
client that cannot show forms gets the same answer as before.

## Server, data and network

The plugin connects to one remote MCP server,
`https://audit.domains/mcp?profile=directory`, over HTTPS. It adds no hooks,
runs no commands or local code, reads no files on your machine and changes
no settings.

- **What is sent:** each tool call's arguments (the domain names you ask
  about, and an asking price if you give one or type it into the price
  form), as for any MCP connector. Nothing else from your machine.
- **What the server reads to answer:** public registry (RDAP), DNS, web
  archive and certificate-transparency records for the names you ask about,
  plus audit.domains' own appraisal and recorded-sales data.
- **What it never does:** buy, sell, list or register a domain, take a
  payment, or start a paid job. Every tool is annotated
  `readOnlyHint: true` and `destructiveHint: false`, and needs no account,
  sign-in or key.

Privacy policy, including what the server logs and for how long:
https://audit.domains/privacy/
Support: https://audit.domains/contact/

## License and trademarks

The plugin files in this repository (skills, commands, agent, manifest and
README) are licensed under the MIT License; see LICENSE.

The MIT License does not cover the audit.domains name, logo or icon
(the listing image in `.claude-plugin/`). They are trademarks of
Audit.Domains and may not be used to brand another product or to imply endorsement. See NOTICE.

The plugin is a client for the audit.domains service. The service, its
valuations, data and methodology are not part of this repository or this
license; use of the service is governed by https://audit.domains/terms/.

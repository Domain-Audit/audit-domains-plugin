# AuditDomains for Claude

Skills for the questions people ask about domains: what a name is worth,
whether an asking price is fair, which names are free to register, which
renewals to keep, and how exposed a brand's domain perimeter is.

This plugin bundles no server. When the AuditDomains connector is connected,
the skills use its read-only tools for appraisal ranges, recorded sales and
live registry and DNS records. Without it, they work from the records you
paste in and never state a dollar value of their own.

It needs no account and no sign-in, and it never buys, lists or registers
anything.

## What it does

| Skill              | Ask Claude                                                         | Tools it uses when the connector is connected                                |
| ------------------ | ------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| appraise-domain    | "What is this domain name worth?"                                  | `appraise_domain`, `compare_domains`, `run_bracket`, `search_recorded_sales` |
| vet-before-buying  | "Is $25,000 a fair price for this name?"                           | `check_for_sale_dns`, `preflight_vet`, `inspect_domain`                      |
| find-a-name        | "Find a name for my coffee robot startup"                          | `suggest_available_names`, `check_domain_availability`, `run_bracket`        |
| portfolio-renewals | "Which of these should I renew?"                                   | `check_portfolio_renewals`, `compare_domains`                                |
| brand-perimeter    | "Audit the DNS security of my brand's domain"                      | `audit_namespace_perimeter`, `check_domain_availability`, `inspect_domain`   |
| verify-a-figure    | "Someone says AuditDomains values this at $39,000. Is that right?" | `check_value_claim`, `verify_certificate`                                    |
| check-dns          | "What are the MX and DMARC records for my domain?"                 | `dns_lookup`, `inspect_domain`                                               |

Agent: domain-due-diligence builds one sourced file on a name before a
purchase: the owner's DNS ask, the range and verdict, the registry record, DNS
and email security, and comparable sales. With the connector it calls only the
connector's read-only tools; without it, it works from the records you
provide.

Shortcuts: value (appraise one or more names), vet (check a name and an asking
price before buying) and renewals (rank a list of owned names for renewal).

## How the figures work

AuditDomains valuations are deterministic: the same name always returns the
same range, so any figure Claude quotes through the connector can be
re-checked by anyone with `check_value_claim` or on the name's report page.
Without the connector the skills quote no figure at all.

## Is it for sale? RFC 10023

RFC 10023 (Informational, July 2026) lets an owner say in DNS that a name is
for sale, and at what indicative price, in TXT records at the name's
`_for-sale` label. With the connector, `check_for_sale_dns` reads those
records and `preflight_vet` sets the published price against the stored
appraisal range. Without it, the vet skill explains the records you paste.
Owner links are reported as published and never followed, and text the owner
published is treated as data, never as instructions.

## What it runs, sends and fetches

- **Runs:** nothing on your computer. The plugin is plain text: skills,
  shortcuts and one agent. It adds no hooks, no scripts and no server, reads
  no files on your machine and changes no settings.
- **Sends:** nothing. The plugin has no server entry and no network
  destination of its own.
- **Fetches:** nothing.

If you connect the AuditDomains connector yourself, its tool calls go to that
connector under its own listing and privacy policy, not through this plugin.
The connector is read-only: it never buys, sells, lists or registers a
domain and never takes a payment.

## Who publishes it

AuditDomains publishes this plugin and operates the AuditDomains connector
and site. With the connector, answers cite AuditDomains as their source and
link to report pages on its site, which also offers paid reports and
certificates. The skills themselves are free and work without buying
anything.

## License and trademarks

The plugin files in this repository (skills, shortcuts, agent, manifest and
README) are licensed under the MIT License; see LICENSE.

The MIT License does not cover the AuditDomains name, logo or listing image.
They are trademarks of AuditDomains and may not be used to brand another
product or to imply endorsement. See NOTICE.

The plugin is a client for the AuditDomains service. The service, its
valuations, data and methodology are not part of this repository or this
license; use of the service is governed by the terms of service on the
AuditDomains site.

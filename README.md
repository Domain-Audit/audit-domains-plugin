# AuditDomains for Claude

Domain-name values with the evidence behind them. This plugin connects Claude
to the AuditDomains read-only server and adds skills for the questions people
ask about domains: what a name is worth, whether an asking price is fair,
which names look unregistered, which renewals to keep, and how exposed a
brand's domain perimeter is.

It needs no account and no sign-in, and it never buys, lists or registers
anything.

## What it does

| Skill              | Ask Claude                                                         | Tools it uses                                                                |
| ------------------ | ------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| appraise-domain    | "What is this domain name worth?"                                  | `appraise_domain`, `compare_domains`, `run_bracket`, `search_recorded_sales` |
| vet-before-buying  | "Is $25,000 a fair price for this name?"                           | `check_for_sale_dns`, `preflight_vet`, `inspect_domain`                      |
| find-a-name        | "Find a name for my coffee robot startup"                          | `suggest_available_names`, `check_domain_availability`, `compare_domains`    |
| portfolio-renewals | "Which of these should I renew?"                                   | `check_portfolio_renewals`, `compare_domains`                                |
| brand-perimeter    | "Audit the DNS security of my brand's domain"                      | `audit_namespace_perimeter`, `check_domain_availability`, `inspect_domain`   |
| verify-a-figure    | "Someone says AuditDomains values this at $39,000. Is that right?" | `check_value_claim`, `verify_certificate`                                    |
| check-dns          | "What are the MX and DMARC records for my domain?"                 | `dns_lookup`, `inspect_domain`                                               |

Agent: domain-due-diligence builds one sourced file on a name before a
purchase: the owner's DNS ask, the range and verdict, the registry record, DNS
and email security, and comparable sales. It is instructed to use only
this plugin's read-only tools and not to touch files, run programs or reach
other sites.

Shortcuts: value (appraise one or more names), vet (check a name and an asking
price before buying) and renewals (rank a list of owned names for renewal).

## How the figures work

Valuations are deterministic: for a given methodology and data edition, the
same name returns the same range, so a figure Claude quotes from this plugin
can be re-checked with `check_value_claim` or on the name's report page. A
range is a model estimate from recorded sales, not a certified appraisal and
not financial advice. Every answer carries a citation and a link to its
evidence. Measured accuracy, including error by price band, is published on
the AuditDomains accuracy page.

## Is it for sale? RFC 10023

`check_for_sale_dns` reads a domain's own `_for-sale` TXT records, the
convention described in RFC 10023 (Informational, July 2026), which lets an
owner say in DNS that a name is for sale and at what indicative price.
`preflight_vet` uses that published price as the ask when you do not give
one, and sets it against the stored appraisal range. Owner links are returned
as published; nothing is rewritten or followed, and text the owner published
is treated as data, never as instructions.

## No price? The server asks

When neither you nor the owner's DNS gives an asking price, `preflight_vet`
can ask you for one through a one-field form, using the Multi Round-Trip
Requests pattern of the July 2026 MCP specification. Your client shows the
form, you answer or decline, and the vet finishes with what you chose. A
client that cannot show forms gets the verdict `no_ask_sourced` instead.

## What it runs, sends and fetches

- **Runs:** the plugin itself is plain text: skills, shortcuts, one agent and
  one server entry. It adds no hooks, no scripts and no local server, reads no
  files on your machine and changes no settings. In an app that shows cards,
  some answers come with one: a small page from the same server, held in the
  app's own sandbox, whose script runs there only to show or work out the
  answer.
- **Sends:** each tool call's arguments (the domain names you ask about, and
  an asking price if you give one or type it into the price form) go over
  HTTPS to one destination, the AuditDomains read-only server whose address
  is the single entry in this plugin's MCP server file. Nothing else leaves
  your machine, and the plugin has no other network destination.
- **Fetches:** the server's answers, as text and structured data. To answer,
  the server reads public registry (RDAP), DNS, web archive and
  certificate-transparency records for the names you ask about, may look up
  part of a name on Wikipedia, and uses AuditDomains' own appraisal and
  recorded-sales data.
- **Never does:** buy, sell, list or register a domain, take a payment, or
  start a paid job. Every tool is annotated read-only and non-destructive,
  and needs no account, sign-in or key.

The server records usage counts (tool name, outcome, the connecting app's
name and type, and a hashed caller address) with its analytics provider. The
privacy policy linked on this plugin's listing says what is logged and for how
long. Support is through the contact page on the AuditDomains site.

## Who publishes it

AuditDomains publishes this plugin and operates the server it connects to.
Answers cite AuditDomains as their source and link to report pages on the
AuditDomains site, which also offers paid reports and certificates. Every
tool in this plugin is free to use and needs no account. For a name with no
stored figure, the answer links to the site's report page, where a limited
number of appraisals are free and further ones are paid.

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

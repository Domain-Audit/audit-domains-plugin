---
name: find-a-name
description: Use when someone needs a domain name for a new project, company or product, or asks whether specific domain names are registered. Asks about the project first, then suggests names that look unregistered and checks them.
---

# Find a domain name

## 1. Ask before suggesting

Ask, in one message, for what the reader has not already said:

- what the project does and who it is for;
- two to five words that describe it;
- preferred extensions (such as com, ai or io) and any length limit.

## 2. Suggest and check

1. Call `suggest_available_names` with the keywords. It returns names that
   look unregistered.
2. Call `check_domain_availability` on the five to ten you would put forward,
   so every name you show has a fresh registration check. A name the check
   could not resolve is shown as unknown, never as available.
3. When the reader names a favourite that is taken, call
   `check_domain_availability` with `alternativesFor` set to its label.

## 3. Rank the shortlist

For two to ten finalists, call `compare_domains` to rank them on their
appraisal ranges, and say where ranges overlap. A name with no stored figure
returns no range: say so, and set those names side by side on length, clarity
and extension instead.

## Rules

- "Looks unregistered" is not a guarantee; registration happens at a
  registrar. Say so once.
- Do not claim a name is trademark-free. Suggest the reader search the
  trademark office for their market before they commit.

---
expect:
  domain: /^brewbot\.com$/
---

Namespace perimeter for brewbot.com (public DNS, read 2026-12-06):

- DNSSEC: not signed.
- Email: no MX, no SPF, no DMARC record. Anyone can send mail that claims to be from brewbot.com.
- CAA: none; any certificate authority may issue for the name.
- Look-alike registrations checked: brewbots.com (registered), brew-bot.com (available).

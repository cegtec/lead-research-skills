---
name: find-contacts
description: Find decision makers (owners, managing directors, heads of) at companies the user already has, and reveal their e-mail or phone on request. Use after a company list, or when the user says "who runs these companies", "with managing director and e-mail", "find contacts at these domains".
---

# Find contacts

Two steps: a free, masked lookup, then a paid reveal for the contacts the user actually wants.

## Steps

1. **Collect the domains** (1-100 per call) from the list, a file or the conversation.
2. **Look up people with `pool_contacts`** — free. Narrow with `roles` (owner, founder, partner, c-level, vp, director, head), `has_personal_email`, `has_phone`, `country`. Page with `cursor` / `limit`. The answer has name, title, seniority, LinkedIn and role address; for e-mail and phone only whether one exists and its status (valid / catch_all / invalid / unknown).
3. **Show the masked table** and let the user pick whom to reveal. Prefer contacts with status `valid`.
4. **Quote the price.** Call `reveal_contacts(ids)` with `confirm_cost=false`: it returns the maximum price and reveals nothing. Tell the user in one sentence: 1 credit per contact that delivers an address; contacts that deliver nothing, role addresses and blocked contacts cost 0; revealing the same contact again is not charged twice.
5. **After a yes**, call `reveal_contacts` again with `confirm_cost=true` and add the addresses to the table or file.

## Errors

- `contacts_unavailable` — the contacts service is down; nothing was charged. Try again later.
- `insufficient_credits` — nothing was revealed; check `check_credits`.
- `rate_limited` — wait and retry once.

For public imprint data (managing director, imprint e-mail) of a new list, `build_list` with `columns` is enough; see `build-list`.

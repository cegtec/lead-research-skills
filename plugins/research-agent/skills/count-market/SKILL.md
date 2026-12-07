---
name: count-market
description: Count how many DACH companies match a profile and show sample rows, for free. Use when the user asks "how many companies...", wants to size a market, or wants to see what a list would look like before paying for it.
---

# Count a market

`pool_count` is free (0 credits). It returns the total, up to 10 sample rows and the price of retrieving them.

## Steps

1. **Translate the request into filters.** `query` = what the companies do, in plain words ("SaaS for logistics"). Optional: `countries` (any of `DE`, `AT`, `CH`), `region` (a German state, city or postcode prefix), `size_min` / `size_max` (employees), `industries` (WZ 2008 codes such as `["62"]`, not words), `like_domain` (look-alikes of one company's website).
2. **Call `pool_count`.** Pass `count` if the user named how many rows they want, so the reply prices exactly that many.
3. **Report the total as returned.** A `+` means "at least"; `≈` means the pool estimated. Show a few sample rows and the price per row.
4. **Stop there.** Counting is not a step before every list. If the user wants the companies themselves, hand off to `build-list`.

Contact counts are not part of this answer; people at given companies come from `find-contacts`.

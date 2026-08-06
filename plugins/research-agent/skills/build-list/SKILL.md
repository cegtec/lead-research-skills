---
name: build-list
description: Build a prospect list from scratch out of an ICP description — find matching companies, enrich them, and write a CSV. Use when the user has no list yet and wants one — "find me 50 companies that...", "build a prospect list", "who should we be selling to".
---

# Build a prospect list

Go from an ICP description to a usable, enriched CSV of prospects.

## Steps

1. **Nail the ICP and the target count.** Ask for whatever is missing: vertical, size band, geography, and any hard disqualifier. Confirm how many companies the user wants — the count drives the cost, and "as many as possible" is not an answer you should act on.

2. **Discover candidates.** Run `research` with a `deep` depth and a `schema` that returns an array of `{company_name, domain, why_it_matches}`. Search in several passes rather than one — a single query returns the same obvious names everyone already knows:
   - by sub-segment ("payroll SaaS", "HR SaaS", "workforce management")
   - by geography, one market at a time
   - by proxy signal (recent funding in the space, conference exhibitor lists, "alternatives to <known competitor>")

   Deduplicate on normalized domain (strip `www.`, lowercase) after each pass. Report how many *new* names each pass added — when a pass adds almost nothing, discovery is exhausted and you should stop rather than burn credits on diminishing returns.

3. **Show the raw list before enriching.** Discovery is cheap relative to enrichment. Let the user strike names — existing customers, competitors, obvious misses — before you spend a credit per row.

4. **Enrich the approved list.** Hand off to the `enrich-leads` skill: `enrich_leads_bulk`, poll, paginate, write CSV.

5. **Qualify if the user wants ranking.** Hand off to the `qualify-leads` skill.

6. **Write the CSV** with at least: `company_name`, `domain`, `why_it_matches`, plus enriched columns. Report the path, the row count, and the credits spent.

## Cost discipline

Discovery costs a handful of credits; enrichment costs 1 per row and dominates the bill. Quote the enrichment cost as a single number before step 4 and get an explicit yes. Run `check_credits` before starting.

Do not silently cap the list. If you return 30 names for a "find me 100" request, say that discovery only surfaced 30 real matches and why — a short honest list beats a padded one.

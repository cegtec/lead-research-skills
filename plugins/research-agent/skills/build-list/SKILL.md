---
name: build-list
description: Build a company list from an ICP description, with signals (funding, hiring, news) and source URLs, and write it to a CSV. Use when the user wants companies they do not have yet — "find me 50 companies that...", "build a prospect list", "SaaS firms in Germany that raised funding".
---

# Build a company list

One tool call does the whole search. Do not assemble a list yourself with `research`, `search_web` or `scrape_page` in a loop: it is slower and costs a credit per call.

## Pick the tool

| Request | Tool | Cost |
|---|---|---|
| Criteria checked on the web: signals (funding since a date, hiring, news), product facts | `build_list` (1-5000 rows) | 1 credit per confirmed row |
| Plain DACH criteria (what they do, region, size, industry), any size | `pool_companies` | 1 credit per delivered row |
| "How many are there?" only | `pool_count` — see `count-market` | free |

## Steps

1. **Pin down the ICP and the count.** Industry or product, size band, region, and any signal. Put all of it into one `icp` string, e.g. `"B2B SaaS, HQ Germany, funding since 2024, 50-100 employees"`. Explicit asks are hard criteria; do not split them into a list plus an enrichment pass.
2. **Price preview.** Call `build_list` (or `pool_companies`) with `confirm_cost=false`. It starts nothing and returns the maximum price. Tell the user the price and the wait ("about N credits, a few minutes, runs in the background") in one sentence and wait for a yes.
3. **Start.** Call again with `confirm_cost=true`. `build_list` returns a `job_id`; `pool_companies` up to 100 rows returns the rows directly.
4. **Wait.** Call `wait_for_list_job(job_id)` (up to 50 s per call, free) until the status is completed, failed, cancelled or paused. Only one list runs per account at a time.
5. **Read the rows once** with `get_list_job_rows(job_id, limit=<count>)`; follow `next_cursor` while `has_more` is true.
6. **Write the CSV** next to the user's files: `company`, `domain`, `verdict`, `reasons`, `sources`, plus any extra `columns`. Never overwrite an input file.
7. **Report honestly.** Confirmed rows are billed; rows marked "to check" (verdict `flagged`, e.g. `size_unknown` or `signal_unverified:<key>`) are shown and cost nothing — say so. If fewer rows came back than asked, say that instead of padding the list.

## Extras

- "With managing director and e-mail" from the imprint: pass `columns=["Managing director (name)", "E-mail from the imprint"]` to `build_list`.
- Verified decision makers with e-mail status: hand off to `find-contacts`.
- Ranking against an ICP: hand off to `qualify-leads`.

---
name: qualify-leads
description: Score companies against an Ideal Customer Profile and rank them, with buying signals. Use when the user wants to know which prospects are worth pursuing — "qualify these leads", "which of these fit our ICP", "score this list", "who should we contact first".
---

# Qualify leads against an ICP

Rank a set of companies by how well they fit the user's ICP, and surface why.

## Steps

1. **Pin down the ICP first.** A vague ICP produces useless scores. You need, at minimum: industry/vertical, company size band, geography, and the problem the user solves. If the user has not given these, ask — one round of questions here saves the whole run from being wasted credits.

   Good: *"B2B SaaS, 50–500 employees, Series A–C, DACH region, running an outbound sales team of 3+ SDRs."*
   Too vague: *"tech companies."*

   Write the agreed ICP down in your reply so the user can correct it before any credits are spent.

2. **Score each company** with `score_icp_fit(company_name, icp_description)` — 1 credit each. Pass the *same* ICP string for every company so the scores are comparable.

   For more than ~20 companies, build a scoring agent with an `output_schema` and run it via `bulk_run_agent` instead — same cost per item, but the results come back as structured columns and the job runs 5-wide. See the `saved-agents` skill.

3. **Add signals for the top tier only.** Run `find_buying_signals` on the companies that scored well, not the whole list — funding rounds, new hires, launches, expansions. Spending a credit on signals for a company that failed the ICP screen is wasted.

4. **Rank and present.** A table sorted by score:

   | Company | Score | Why it fits | Signal | Suggested angle |
   |---|---|---|---|---|

   Keep the reasoning column short and concrete — the specific fact that drove the score, not a restatement of the ICP.

5. **Be honest about the tail.** Call out companies that scored low and say they are not worth pursuing. A qualification pass that grades everything "good fit" has told the user nothing.

## Cost

1 credit per company scored, plus 1 per buying-signal lookup. Quote the total before running and check `check_credits` for anything over ~20 companies.

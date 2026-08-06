---
name: enrich-leads
description: Enrich a list of companies with firmographics and buying signals, then write the results back to a file. Use when the user has a CSV, spreadsheet, list of domains or company names and wants it filled in — "enrich these leads", "add data to this list", "look up these companies".
---

# Enrich leads

Turn a bare list of companies into an enriched dataset.

## Steps

1. **Read the input.** Find the source: a CSV/XLSX path, a pasted list, or a list already in the conversation. Identify which column holds the company name and which holds the domain. If there is no domain column, say so — enrichment is noticeably more accurate with one, and matching on name alone will produce wrong-company hits for generic names.

2. **Count the rows and quote the cost.** One credit per lead. State the total before submitting:
   > 214 leads → 214 credits. Balance is 900. Proceed?

   Run `check_credits` first. Wait for confirmation. Never submit a bulk job unasked.

3. **Submit the batch** with `enrich_leads_bulk`, passing a JSON array of `{company_name, domain}`. It returns an `agent_id` and `job_id`.

   For more than ~500 rows, submit in chunks so a failure does not cost the whole list.

4. **Poll for completion** with `get_bulk_run_status`. Items run 5 at a time, so expect roughly `rows / 5 × per-item time`. Poll on a sane interval — every 30–60 seconds, not in a tight loop. Report progress as it moves.

   If the user wants to stop, `cancel_bulk_run` keeps everything already completed.

5. **Fetch results** with `get_bulk_run_results`, paginating with `offset`/`limit` (default 50 per page). Pull every page — do not report on a partial fetch.

6. **Write the output.** Join the results back onto the original rows and write a new file next to the input (`leads-enriched.csv`), never overwriting the source. Keep every original column, append the enriched ones. Leave failed lookups as empty cells with a `status` column marking them — do not invent values for rows that came back empty.

7. **Report.** Rows enriched, rows that failed and why, credits spent, output path.

## When to use a custom agent instead

`enrich_leads_bulk` returns a fixed company profile. If the user wants specific fields — "does this company use Kubernetes", "who is the head of ops", a scored column — build a reusable agent instead: see the `saved-agents` skill. A custom agent with an `output_schema` gives you clean columns rather than prose to parse.

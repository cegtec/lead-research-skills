---
name: saved-agents
description: Create, run and manage reusable Research Agent configurations — a saved prompt template plus output schema that can be run over one input or thousands. Use when a research task will repeat, when the user wants structured columns rather than prose, or when they ask about their existing agents, past runs or templates.
---

# Saved research agents

A saved agent is a prompt template with `{{variables}}` and an optional JSON output schema. Build one when the same question will be asked about many companies.

## When to build one

Build a saved agent when **any** of these hold:
- The task will run over more than ~20 inputs (bulk runs go 5-wide and return structured rows).
- The user needs specific columns, not a paragraph — an `output_schema` guarantees the shape.
- The same question will come back next week.

Otherwise use the one-shot tools (`research`, `enrich_company`, `score_icp_fit`). A saved agent for a single lookup is overhead.

## Creating one

1. **Check the templates first.** `list_templates` returns pre-built agents (`icp_check`, `company_enrichment`, and others). If one fits, `create_agent_from_template` is faster and already tuned. Adapt it with `update_agent` rather than starting from scratch.

2. **Call `list_models` before writing anything.** It returns both the model-fit guide and the schema-authoring rules — which JSON Schema constructs the models actually satisfy reliably. Writing a schema without reading this produces runs that fail validation and still cost credits.

3. **Write the prompt template** with `{{variable}}` placeholders that exactly match the names in `input_variables`. Be specific about what "not found" looks like — tell the model to return `null` for a field it cannot verify, or it will invent one.

4. **Create it** with `create_agent`. Pick the model on evidence from `list_models`: `openai/gpt-5-nano` (1 credit) for high-volume mechanical extraction, `google/gemini-2.5-flash` (2 credits) where judgment matters.

5. **Test on one input** with `run_agent` before any bulk run. One credit spent validating the schema saves hundreds spent on a batch that returns the wrong shape.

## Running at scale

- `bulk_run_agent(agent_id, items)` — `items` is a JSON array of input-variable objects. 1 credit per item, 5 concurrent.
- `get_bulk_run_status` — poll every 30–60 seconds, not in a tight loop.
- `get_bulk_run_results` — paginate with `offset`/`limit`; fetch every page before reporting.
- `cancel_bulk_run` — stops the job, keeps completed items.
- `list_bulk_runs` / `list_agent_runs` — history, including past results.

Always quote the item count × 1 credit and get a yes before submitting.

## Managing

`list_agents`, `get_agent`, `update_agent`, `delete_agent`. Before creating a new agent, run `list_agents` — the user may already have one that does the job, and duplicates make the list unusable. `delete_agent` is permanent; confirm before calling it.

---
name: deep-research
description: Run a deep-web research query through Research Agent and return a sourced answer. Use when the user asks to research a company, market, person, technology or competitor, or asks a question that needs live web evidence rather than model memory — "research X", "what is X up to", "find out about X", "dig into X".
---

# Deep research

Answer a research question with live web evidence via the Research Agent MCP server.

## Steps

1. **Pick the tool for the shape of the question.** Do not default to `research` for everything:

   | Question shape | Tool | Cost |
   |---|---|---|
   | Open-ended, needs multiple sources synthesized | `research` | 1+ credit (scales with depth) |
   | "What does company X do?" — firmographics | `enrich_company` | 1 credit |
   | "Is X hiring / raising / launching?" | `find_buying_signals` | 1 credit |
   | One specific page's content | `scrape_page` | 1 credit |
   | Just need links | `search_web` | 1 credit |

2. **Choose depth deliberately** — it is the main cost lever on `research`:
   - `quick` — 1–3 tool calls. Single fact, one entity.
   - `standard` (default) — most questions.
   - `deep` — multi-entity comparisons, market landscapes, anything where a thin answer is worthless.

   Say which depth you picked and why before running.

3. **Choose the model.** Call `list_models` if you are unsure — it returns the current model-fit guide and pricing. Defaults worth knowing:
   - `openai/gpt-5-nano` (1 credit) — cheapest, fast, top-tier quality.
   - `google/gemini-3.1-flash-lite` (1 credit) — balanced default.
   - `google/gemini-2.5-flash` (2 credits) — highest measured quality; use when the answer drives a decision.

4. **Pass a `schema`** when the user wants structured output or when the result feeds another step (a table, a CSV, a comparison). Call `list_models` first for schema-authoring rules the models reliably satisfy. Skip the schema for prose answers.

5. **Write the prompt for a researcher, not a chatbot.** State the entity, the specific facts wanted, and the recency bound. `"Acme Corp (acme.com): headcount, funding to date with dates, named exec team, and any product launch in the last 12 months"` beats `"tell me about Acme"`.

6. **Report the answer with its sources.** Surface the URLs the run returned. If the run came back thin or contradictory, say so rather than smoothing it over — offer a `deep` re-run instead of presenting weak findings as solid.

## Cost discipline

Every call costs credits. Before a run that will cost more than a few credits — a `deep` run, a premium model, or several queries in sequence — state the expected cost and get a yes. Run `check_credits` if the balance is unknown or a batch is about to start.

Never loop `research` to "try again with different wording" without asking. A failed run still costs.

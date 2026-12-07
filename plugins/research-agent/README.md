# Research Agent for Claude Code

Company lists, decision makers and deep-web research for B2B sales (DACH first), inside Claude Code.

Backed by [research-agent.net](https://research-agent.net) — a hosted research API. The plugin connects Claude Code to it over MCP and adds skills that know how to use it well.

## Install

```
/plugin marketplace add cegtec/research-agent-plugin
/plugin install research-agent@research-agent-net
```

Claude Code prompts for your API key at install. Get one at [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=research-agent-plugin). The key is stored in your OS keychain, not in any settings file.

## What you get

**Skills** — invoke with `/research-agent:<name>` or just describe the task and Claude picks one:

| Skill | What it does |
|---|---|
| `count-market` | Count matching DACH companies and see samples, free |
| `build-list` | Build a company list from an ICP, with signals and sources |
| `find-contacts` | Find decision makers at listed companies, reveal e-mail/phone on request |
| `deep-research` | Answer a question with live web evidence and sources |
| `enrich-leads` | Fill in a CSV of companies with firmographics and signals |
| `qualify-leads` | Score a list against your ICP and rank it |
| `saved-agents` | Create reusable research agents and run them in bulk |

**MCP tools** covering company counts and lists (`pool_count`, `build_list`, `pool_companies`), list jobs (`wait_for_list_job`, `get_list_job_rows`), contacts (`pool_contacts`, `reveal_contacts`), research, scraping, enrichment, buying signals, ICP scoring, saved agents, bulk runs and billing. Your client lists the current set.

## Examples

```
how many IT service companies with 50-200 employees are there in Austria?

find 20 metal fabrication shops in Bavaria and their managing directors

research what Acme Corp has shipped in the last 12 months

enrich the companies in ./leads.csv

which of these 40 accounts fit "B2B SaaS, 50-500 people, DACH, has an SDR team"

find 50 European payroll SaaS companies and enrich them
```

## Cost

Credits — 1 credit for most operations, more for deep or premium-model research runs. Counts (`pool_count`) and masked contacts (`pool_contacts`) are free; lists bill only confirmed or delivered rows; `reveal_contacts` bills 1 credit per contact that delivers an address. The skills quote the cost before anything expensive and check your balance before batches. `check_credits` shows your balance any time.

## Configuration

| Option | Required | Notes |
|---|---|---|
| `api_key` | yes | From research-agent.net, starts with `ra1_`. Stored in secure storage. |

Change it later via `/plugin` → Research Agent → Configure.

## Troubleshooting

**"No API key provided"** — the key was not saved or is empty. Reconfigure via `/plugin`.

**401 / 403** — the key is invalid or revoked. Generate a new one at research-agent.net.

**"Insufficient credits"** — top up in the dashboard.

**Tools not appearing** — run `/reload-plugins`, or restart Claude Code. Changes to `.mcp.json` need a reload.

## Links

- [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=research-agent-plugin)
- [API docs](https://research-agent.net/api-docs)

MIT licensed.

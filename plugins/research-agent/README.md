# Research Agent for Claude Code

Deep-web company research, lead enrichment and ICP qualification, inside Claude Code.

Backed by [research-agent.net](https://research-agent.net) — a hosted research API. The plugin connects Claude Code to it over MCP and adds skills that know how to use it well.

## Install

```
/plugin marketplace add locagoi/research-agent-plugin
/plugin install research-agent@research-agent-net
```

Claude Code prompts for your API key at install. Get one at [research-agent.net](https://research-agent.net) — new accounts include free credits. The key is stored in your OS keychain, not in any settings file.

## What you get

**Skills** — invoke with `/research-agent:<name>` or just describe the task and Claude picks one:

| Skill | What it does |
|---|---|
| `deep-research` | Answer a question with live web evidence and sources |
| `enrich-leads` | Fill in a CSV of companies with firmographics and signals |
| `qualify-leads` | Score a list against your ICP and rank it |
| `build-list` | Build a prospect list from an ICP description |
| `saved-agents` | Create reusable research agents and run them in bulk |

**26 MCP tools** covering research, scraping, company enrichment, buying signals, ICP scoring, agent CRUD, bulk runs, and billing.

## Examples

```
research what Acme Corp has shipped in the last 12 months

enrich the companies in ./leads.csv

which of these 40 accounts fit "B2B SaaS, 50-500 people, DACH, has an SDR team"

find 50 European payroll SaaS companies and enrich them
```

## Cost

Credits, billed per call — 1 credit for most operations, more for deep or premium-model research runs. The skills quote the cost before anything expensive and check your balance before batches. `check_credits` shows your balance any time.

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

- [research-agent.net](https://research-agent.net)
- [API docs](https://research-agent.net/api-docs)

MIT licensed.

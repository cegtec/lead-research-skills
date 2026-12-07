# Research Agent — give your agents better data

Company lists, decision makers and sourced web research for B2B sales, as an MCP server your agent can call.
Coverage is strongest in Germany, Austria and Switzerland (DACH).

Runs in any MCP client: Claude Code, Claude Desktop, ChatGPT, Cursor and others.
This repo ships a ready-made **Claude Code plugin** (MCP connection + skills); other clients connect to the same endpoint.

## Quickstart (5 minutes)

**1. Get an API key** at [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=research-agent-plugin). Keys start with `ra1_`.

**2a. Claude Code** — install the plugin, paste the key when asked (it goes to your OS keychain):

```
/plugin marketplace add cegtec/research-agent-plugin
/plugin install research-agent@research-agent-net
```

**2b. Any other MCP client** — add a remote HTTP server:

```json
{
  "mcpServers": {
    "research-agent": {
      "type": "http",
      "url": "https://research-agent.net/mcp/",
      "headers": { "X-API-Key": "ra1_your_key" }
    }
  }
}
```

**3. Ask in plain words:**

```
How many metal fabrication companies with 20-200 employees are there in Bavaria?
```

## Example

The flow below is illustrative; company names and numbers are made up.

```
> Find 20 metal fabrication shops in Bavaria, 20-200 employees, and who runs them.

pool_count     → about 640 companies match, 10 sample rows, free
build_list     → price preview: at most 20 credits. Proceed? yes
wait_for_list_job → completed: 18 confirmed, 2 "to check" (free)
pool_contacts  → 31 decision makers at the 18 companies, masked, free
reveal_contacts → price preview: at most 12 credits (only contacts with an address are billed)

| Company                    | Domain               | Verdict   | Managing director | E-mail status |
|----------------------------|----------------------|-----------|-------------------|---------------|
| Alpenblech Metallbau GmbH  | alpenblech.example   | confirmed | Anna Beispiel     | valid         |
| Donautal Stahlform GmbH    | donautal.example     | confirmed | Jonas Muster      | catch_all     |
| Isarwerk Feinblech KG      | isarwerk.example     | flagged   | –                 | –             |
```

Every confirmed row carries its source URLs, so you can check why a company is on the list.

## Tools

| Need | Tool | Cost |
|---|---|---|
| How many companies match? (with samples) | `pool_count` | free |
| A list of companies, with signals (funding, hiring, news) | `build_list` → `wait_for_list_job` → `get_list_job_rows` | 1 credit per confirmed row |
| A plain DACH list, any size | `pool_companies` | 1 credit per delivered row |
| Decision makers at those companies | `pool_contacts` | free, masked |
| Their e-mail / phone | `reveal_contacts` | 1 credit per contact that delivers one |
| One known company | `enrich_company`, `find_buying_signals`, `score_icp_fit` | 1 credit |
| Any research question, with sources | `research`, `search_web`, `scrape_page` | 1+ credit |
| Repeatable research over many rows | `create_agent`, `run_agent`, `bulk_run_agent`, `enrich_leads_bulk` | 1 credit per item |
| Balance and usage | `check_credits`, `get_usage` | free |

Paid tools return a price preview first and start nothing until you confirm.

## Plugin

See [plugins/research-agent](./plugins/research-agent) for the skills, configuration and troubleshooting.

## Hosted service

The tools run on the hosted Research Agent service. Plans and pricing: [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=research-agent-plugin).
Questions and bugs: [open an issue](https://github.com/cegtec/research-agent-plugin/issues).

MIT licensed · maintained by cegtec

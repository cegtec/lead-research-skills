# Lead Research Skills: company lists, decision makers and B2B research for Claude Code, Codex and Cursor

Company lists, decision makers and sourced web research for B2B sales, as an MCP server your agent can call.
Coverage is strongest in Germany, Austria and Switzerland (DACH).

Runs in any MCP client: Claude Code, Claude Desktop, ChatGPT, Cursor and others.
This repo ships a ready-made **Claude Code plugin** (MCP connection + skills); other clients connect to the same endpoint.

## Start here

1. **Sign up for Research Agent** (400 credits on sign-up): [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=lead-research-skills). Copy your API key (starts with `ra1_`).
2. **Connect your agent.**

   **Claude Code** (paste the key when asked; it goes to your OS keychain)
   ```
   /plugin marketplace add cegtec/lead-research-skills
   /plugin install research-agent@research-agent-net
   ```
   **Codex** (`~/.codex/config.toml`, key in the env var `RESEARCH_AGENT_KEY`)
   ```toml
   [mcp_servers.research-agent]
   url = "https://research-agent.net/mcp/"
   env_http_headers = { "X-API-Key" = "RESEARCH_AGENT_KEY" }
   ```
   **Cursor** (`.cursor/mcp.json`)
   ```json
   { "mcpServers": { "research-agent": { "type": "http", "url": "https://research-agent.net/mcp/", "headers": { "X-API-Key": "ra1_your_key" } } } }
   ```
   **Any other MCP client:** add a remote HTTP server.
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
3. **First command:** ask in plain words.
   ```
   How many metal fabrication companies with 20-200 employees are there in Bavaria?
   ```

For outbound on the lists (sequences, sending, replies), connect GTM GOAT: Free plan with 2,000 credits, [app.cegtec.net/register](https://app.cegtec.net/register?utm_source=github&utm_medium=repo&utm_campaign=lead-research-skills).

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
| Isarwerk Feinblech KG      | isarwerk.example     | flagged   | none              | none          |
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

The tools run on the hosted Research Agent service. Plans and pricing: [research-agent.net](https://research-agent.net/?utm_source=github&utm_medium=repo&utm_campaign=lead-research-skills).
Questions and bugs: [open an issue](https://github.com/cegtec/lead-research-skills/issues).

MIT licensed · maintained by cegtec

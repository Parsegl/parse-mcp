# Parse MCP installation for agents

Connect to the hosted Streamable HTTP MCP endpoint at `https://agent.parse.gl/mcp` (no API key or account required for public reads). Prefer the hosted endpoint over running the historical worker source in this repository.

## Zero-install quick check (REST / Markdown)

Before configuring MCP, you can pull a compact Markdown or JSON AI-visibility receipt for any domain directly:

```bash
curl -s https://agent.parse.gl/check/stripe.com
curl -s -H "Accept: application/json" https://agent.parse.gl/check/stripe.com
```

## Verify MCP connection

After connecting to `https://agent.parse.gl/mcp`, verify `tools/list` includes the keyless public tools: `check_brand`, `resolve_ids`, `query_metrics`, `search_answers`, `search_cited_pages`, and `read_item`.

Call `check_brand` with `{"subject":"stripe.com"}`. A successful lookup returns either measured public-index evidence (with measurement dates, 95% confidence intervals, and top rivals) or an explicit `thin` / `unseen` coverage state with a live site-readability probe (`robots.txt`, non-JS visible text, `/llms.txt`, and JSON-LD). Never treat an unmeasured brand as zero visibility.

## Auth and workspace tools

Public reads require no key. Workspace tools (`get_brief`, `list_work`, `log_work`, `track_brand`, `run_questions`, etc.) require OAuth sign-in or a workspace API key (`parse_mcp_*`). See [Parse's MCP docs](https://parse.gl/mcp.md) and [auth reference](https://parse.gl/auth.md).

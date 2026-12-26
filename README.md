# Parse MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-parsegl-parse-mcp-a8fd7098/badge.svg)](https://www.tensorblock.co/mcp/servers/github-parsegl-parse-mcp-a8fd7098)

[Parse](https://parse.gl) lets your AI assistant measure how AI search engines talk about a brand, compare competitors, inspect buyer topics, and pull cited source pages. Public lookups are **free and keyless** (no account and no API key required). Responses include measurement dates, confidence ranges, and explicit coverage states; an unmeasured or unindexed brand is never reported as zero visibility.

## Quickest check (zero install, no key)

Pull a compact Markdown (or JSON) AI-visibility receipt for any domain:

```bash
curl -s https://agent.parse.gl/check/stripe.com
```

Or run the CLI / AI-readability auditor:

```bash
npx -y @parse-gl/cli check stripe.com
npx -y github:Parsegl/parse-audit stripe.com
```

## Connect MCP (keyless public reads)

The canonical hosted Streamable HTTP endpoint is **`https://agent.parse.gl/mcp`**:

- **Claude Code:**
  ```bash
  claude mcp add --transport http parse https://agent.parse.gl/mcp
  ```
- **Codex CLI:**
  ```bash
  codex mcp add parse --url https://agent.parse.gl/mcp
  ```
- **Cursor and Agent Plugins clients:** install this repository as a plugin (`plugin.json` and `mcp.json` follow the Agent Plugins standard).
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/Parsegl/parse-mcp
  ```
- **Claude.ai, ChatGPT, and other remote MCP clients:** add `https://agent.parse.gl/mcp` as a remote Streamable HTTP connector.
- **Clients requiring stdio:** run `npx -y -p @parse-gl/mcp parse-mcp` to bridge to the hosted service.

Full setup, rate limits, and machine-readable reference: [parse.gl/mcp](https://parse.gl/mcp) · [parse.gl/mcp.md](https://parse.gl/mcp.md) · [parse.gl/auth.md](https://parse.gl/auth.md).

## Try it

- “How does AI see stripe.com? Include cited sources and measurement dates.”
- “Compare Stripe and Adyen using matching markets and date windows.”
- “Find third-party pages citing competitors in Stripe's market that omit Stripe.”

Keyless public tools:

- `check_brand` (`{"subject":"stripe.com"}`) — standing, 95% confidence ranges, rivals, and live site-readability checks for unseen/thin domains
- `resolve_ids` — resolve brand, market, and topic identifiers
- `query_metrics` — compare mention and recommendation rates across matching date windows
- `search_answers` — sample cited AI answers for buyer topics
- `search_cited_pages` — find third-party editorial and community pages driving AI answers
- `read_item` — inspect individual answers, cited pages, and sources

## Workspace access

The same endpoint exposes workspace tools (`get_brief`, `list_work`, `log_work`, `track_brand`, `run_questions`, and more) once authenticated via OAuth or a `parse_mcp_*` workspace API key. Writes require write consent and workspace administrator opt-in. Billing, membership, and connection permissions stay in Parse.

## Repository contents

The root manifests (`plugin.json`, `mcp.json`, `gemini-extension.json`) connect clients directly to the hosted service at `https://agent.parse.gl/mcp` without running this repository's historical server code. `mcp-worker/`, `npm/`, and `mcp-bundle/` contain earlier worker, shim, and desktop-bundle sources kept for reference; the published stdio package is `@parse-gl/mcp`.

## Privacy and support

[Privacy policy](https://parse.gl/privacy) · [Terms](https://parse.gl/terms) · [Documentation](https://parse.gl/mcp) · [Support](mailto:dimitry@soar.sh)

Parse records bounded MCP request information for operational diagnostics as described in its privacy policy. Do not put credentials or unrelated private information into tool arguments.

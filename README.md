# AnySearch MCP tools

Connects the [AnySearch](https://www.anysearch.com) remote MCP server to DeepSeek Harness through the shipped `@deepseek-ai/dsh-mcp-client`. The server speaks Streamable HTTP at `https://api.anysearch.com/mcp`, so this bundle is configuration only: it contains a patch, display metadata, and artwork, and adds no JavaScript of its own.

## Tools

Once the bundle is enabled, the agent sees four tools:

| Tool | Purpose |
|---|---|
| `mcp__anysearch__search` | One search query, either general or in a vertical domain. |
| `mcp__anysearch__get_sub_domains` | Lists valid `sub_domain` values and their parameters for up to five domains. Call it before a vertical search; never invent values. |
| `mcp__anysearch__batch_search` | One to five independent queries in parallel; a single failure does not block the others. |
| `mcp__anysearch__extract` | Fetches a page and returns its text as Markdown, truncated at 50,000 characters. HTML only. |

## Credential

The bearer token is read from the `ANYSEARCH_API_KEY` credential at connection time, not stored in this bundle. Save it with **Settings → Credentials**, by exporting `ANYSEARCH_API_KEY` before launch, or by adding it under `refs` in `$DSH_HOME/.credentials.yaml`. The client resolves it through `expandTemplates`, and resolved values are redacted from diagnostics.

Anonymous access works without a key at lower rate limits; keep the `Authorization` header and it falls back when the credential is absent, or remove `expandTemplates` and the `Authorization` entry to use anonymous access deliberately.

## Behaviour and limits

- Requests leave this machine: search queries, vertical-domain parameters, and extracted URLs go to `api.anysearch.com`.
- `failOnStartupError` is on, so an unreachable server or a rejected token marks this plugin row as failed with a diagnostic instead of silently registering nothing. The rest of the harness still starts.
- Disabling the bundle unregisters the four tools; no other capability changes.
- Connection, reconnection, and tool-call timeouts follow the `@deepseek-ai/dsh-mcp-client` defaults written in `cordis.patch.yml`.

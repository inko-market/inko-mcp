# INKO Compatibility — MCP server

Public remote [Model Context Protocol](https://modelcontextprotocol.io) server by [INKO](https://inko.market).
It answers which INKO inks, cartridges and toners fit a given printer, with confidence level, caveats and product links (inko.market, Ozon, Wildberries).

- **Endpoint:** `https://mcp.inko.market/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (public, read-only)
- **Language of answers:** Russian
- **Version:** 1.1.0

## Tools

| Tool | What it does |
|---|---|
| `find_ink_for_printer` | INKO consumables for a printer model (free-form: "Epson L805", "эпсон л805") |
| `check_compatibility` | Does an INKO product (article, Ozon SKU, WB nmId or series) fit a printer |
| `printers_for_series` | Printers a consumables series fits (103, 664, GI-490, PGI-470/CLI-471, HP 655…) |
| `get_product` | Product card with links |
| `find_printers_for_ink` | Compatible printers for an exact INKO article or complete product name (`ink`), from the same confirmed compatibility table |
| `get_offer` | Dated catalogue snapshot for an article (`id`): website price and original catalogue stock flag, not a current offer or guaranteed website availability; absent values remain null |

All tools are read-only. Only confirmed compatibility levels are published; when there is no confirmed data the server says so instead of guessing.

## Attribution and minimal statistics

Product links to inko.market include `utm_source=<client>&utm_medium=mcp&utm_campaign=compat`.
The source is normalized from `clientInfo.name`: Alice/Yandex → `alice`, ChatGPT/OpenAI → `chatgpt`,
Claude → `claude`, Perplexity → `perplexity`, Glama → `glama`, other supplied names → `other`;
without identification it is `mcp`. HTTP clients should preserve the opaque `Mcp-Session-Id` header returned by initialize.
Ozon, Wildberries and Yandex Market links are not modified. No marketplace links or compatibility are invented when data is missing.

The service records timestamp, normalized client/tool, normalized printer-model token (not raw question text),
found flag, result count, elapsed milliseconds and success/error outcome in a separate `calls.db`.
IP addresses, raw session identifiers and raw client names are not stored in that database.
Rows older than 90 days are removed on writes and by scheduled maintenance. A local launchd job creates daily MSK miss summaries;
failed calls are counted separately from successful searches that found nothing.

Price/stock values are **snapshots**, with `source.built_at` and `source.kit_snapshot` in `get_offer` responses.
The deployed data was built 2026-11-17 from a KIT snapshot dated 2026-10-26. Check the linked storefront for current terms.
`in_stock_snapshot` is the source catalogue stock flag, not proof of present stock at inko.market.

## Connect

Claude / any MCP client supporting remote servers — add a custom connector with URL:

```
https://mcp.inko.market/mcp
```

Config-file clients:

```json
{
  "mcpServers": {
    "inko-compatibility": {
      "type": "streamable-http",
      "url": "https://mcp.inko.market/mcp"
    }
  }
}
```

Quick check:

```bash
curl -s -X POST https://mcp.inko.market/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Registry

`server.json` — metadata for the MCP Registry (`market.inko/compatibility`).

## Contact

admin@inko.market · https://inko.market
# INKO Compatibility — MCP server

Public remote [Model Context Protocol](https://modelcontextprotocol.io) server by [INKO](https://inko.market).
It answers which INKO inks, cartridges and toners fit a given printer, with confidence level, caveats and product links (inko.market, Ozon, Wildberries).

- **Endpoint:** `https://mcp.inko.market/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (public, read-only)
- **Language of answers:** Russian

## Tools

| Tool | What it does |
|---|---|
| `find_ink_for_printer` | INKO consumables for a printer model (free-form: "Epson L805", "эпсон л805") |
| `check_compatibility` | Does an INKO product (article, Ozon SKU, WB nmId or series) fit a printer |
| `printers_for_series` | Printers a consumables series fits (103, 664, GI-490, PGI-470/CLI-471, HP 655…) |
| `get_product` | Product card with links |

All tools are read-only. Only confirmed compatibility levels are published; when there is no confirmed data the server says so instead of guessing.

## Connect

Claude / any MCP client supporting remote servers — add a custom connector with URL:

```
https://mcp.inko.market/mcp
```

Config-file clients:

```json
{
  "mcpServers": {
    "inko-compatibility": {
      "type": "streamable-http",
      "url": "https://mcp.inko.market/mcp"
    }
  }
}
```

Quick check:

```bash
curl -s -X POST https://mcp.inko.market/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Registry

`server.json` — metadata for the MCP Registry (`market.inko/compatibility`).

## Contact

admin@inko.market · https://inko.market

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

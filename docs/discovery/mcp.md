# MCP

The root MCP endpoint is `https://chat.sperax.io/webapi/mcp`. Domain-scoped servers are listed in the agent card, for example `https://chat.sperax.io/webapi/mcp/market`.

Scoped servers are `/webapi/mcp/market`, `/onchain`, `/defi`, `/risk`, `/news`, `/predict`, `/dextools` and `/smartmoney` (checked 2026-12-10). They accept MCP JSON-RPC over POST (a plain GET returns 405). Initialize one:

```bash
curl -s -X POST https://chat.sperax.io/webapi/mcp/market \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"docs-check","version":"1"}}}'
```

The root endpoint returns a JSON catalog of the form `{"groups":[{"id","title","description","tools":[...]}]}`. Each group has an `id` such as `market`, a title, and its tools with input schemas.

```bash
curl -s https://chat.sperax.io/webapi/mcp | jq '.groups[] | {id, title, tools: (.tools | length)}'
```

List the scoped endpoints:

```bash
curl -s https://chat.sperax.io/.well-known/agent-card.json | jq -r '.additionalInterfaces[].url'
```

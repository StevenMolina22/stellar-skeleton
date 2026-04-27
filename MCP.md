# Optional Stellar XDR MCP

The Stellar XDR MCP is useful for debugging and explaining Stellar XDR, transactions, and events. It is optional for beginner workshop apps.

Repository: https://github.com/stellar-experimental/mcp-stellar-xdr

## Claude Code Setup

```bash
claude mcp add \
  --transport stdio \
  --scope project \
  mcp-stellar-xdr \
  -- \
  npx deno run --allow-read https://github.com/leighmcculloch/mcp-stellar-xdr/raw/refs/heads/main/mcp-stellar-xdr.ts
```

## Generic MCP Config

```json
{
  "mcpServers": {
    "mcp-stellar-xdr": {
      "command": "npx",
      "args": [
        "deno",
        "run",
        "--allow-read",
        "https://github.com/leighmcculloch/mcp-stellar-xdr/raw/refs/heads/main/mcp-stellar-xdr.ts"
      ]
    }
  }
}
```

## When To Use

- Decoding transaction XDR returned by wallets or RPC.
- Understanding contract event XDR.
- Debugging simulation or submission payloads.
- Explaining low-level Stellar transaction structure.

Do not require this MCP for normal app generation.

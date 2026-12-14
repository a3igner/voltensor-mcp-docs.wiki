# Connecting

One streamable-HTTP endpoint:

```
https://api.voltensor.com/mcp
```

Authenticated with `Authorization: Bearer vt_live_YOUR_KEY`.

Get a key: sign in at https://voltensor.com, open your dashboard, issue a key.
The Free tier is 1,000 calls/month.

## Claude Code

Option A — CLI:

```
claude mcp add voltensor --transport http --url https://api.voltensor.com/mcp --header "Authorization: Bearer ***"
```

Option B — `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "voltensor": {
      "type": "http",
      "url": "https://api.voltensor.com/mcp",
      "headers": { "Authorization": "Bearer vt_live_YOUR_KEY" }
    }
  }
}
```

Restart Claude Code. The tools appear as `voltensor__<tool>`.

## Hermes Agent

Add to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  voltensor:
    url: "https://api.voltensor.com/mcp"
    headers:
      Authorization: "Bearer vt_live_YOUR_KEY"
```

Restart Hermes. The tools appear prefixed `mcp_voltensor_*`.

## Cursor / other MCP clients

Point any streamable-HTTP MCP client at `https://api.voltensor.com/mcp` with
the `Authorization: Bearer <key>` header. The client config the site serves is
`https://voltensor.com/mcp.json`.

## OAuth (directory "Connect" flows)

Claude Desktop and ChatGPT require OAuth rather than an API key. Their Connect
flow uses:

- authorization server: `https://api.voltensor.com/.well-known/oauth-authorization-server`
- protected resource:   `https://api.voltensor.com/.well-known/oauth-protected-resource`

Sign in with Google/Apple/email; a free-tier account is created automatically.
No API key is needed for those clients.

## Verify it's working

Once connected, run `tools/list`. You should see 37 tools across the
catalogue. Each data tool returns an `as_of` field — the snapshot timestamp of
the numbers.

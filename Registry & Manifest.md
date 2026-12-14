# Registry & Manifest

The server is published to MCP directories under the registry name
`com.voltensor/voltensor-mcp`, version `1.0.0`.

## server.json

The canonical MCP server manifest (`server.json` at the repo root) declares the
streamable-HTTP remote and the required Bearer header:

```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "com.voltensor/voltensor-mcp",
  "title": "Voltensor — HK Volatility Surfaces & Audited OTC Pricing",
  "version": "1.0.0",
  "remotes": [
    {
      "type": "streamable-http",
      "url": "https://api.voltensor.com/mcp",
      "headers": [
        {
          "name": "Authorization",
          "description": "Voltensor API key as 'Bearer vt_live_<key>'.",
          "isRequired": true,
          "isSecret": true
        }
      ]
    }
  ],
  "repository": {
    "url": "https://github.com/a3igner/voltensor-mcp-docs",
    "source": "github"
  }
}
```

## smithery.yaml

The Smithery configuration documents the same remote-URL publish path:

```yaml
startCommand:
  type: http
  url: https://api.voltensor.com/mcp
configSchema:
  type: object
  required: [apiKey]
  properties:
    apiKey:
      type: string
      title: Voltensor API Key
      x-from:
        header: Authorization
        value: "Bearer {{apiKey}}"
```

The remote path publishes inline via
`smithery mcp publish "https://api.voltensor.com/mcp" -n a3igner/voltensor`;
`smithery.yaml` documents the schema.

## Domain verification

The registry verifies domain ownership at
`https://voltensor.com/.well-known/mcp-registry-auth` (an Ed25519-signed key
challenge), separate from the OAuth discovery endpoints under
`https://api.voltensor.com/.well-known/...`.

## Where the numbers come from

The server is a thin skin over one calculation kernel. The REST API
(`/v1/...`) and the Python SDK (`pip install voltensor`) reach the same kernel,
so the MCP tools, the REST responses and the SDK calls return identical
numbers.

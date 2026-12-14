# Voltensor MCP Server

Audit-grade HK volatility surfaces and structured-product pricing, delivered
over the **Model Context Protocol**. One streamable-HTTP endpoint, installable
in Claude Code, Hermes, ChatGPT, Cursor and any MCP-capable agent. Every output
carries its snapshot time; every valuation carries a provenance hash.

- **Endpoint:** `https://api.voltensor.com/mcp`
- **Registry name:** `com.voltensor/voltensor-mcp` (v1.0.0)
- **Operator:** AINFER Limited · Hong Kong · Business Registration No. 81518145
- **Repo:** https://github.com/a3igner/voltensor-mcp-docs
- **Site:** https://voltensor.com

## What it does

- Fits an arbitrage-free **SVI volatility surface** to the HKEX stock option
  chain, per expiry, with no-butterfly and calendar-monotonicity constraints
  enforced rather than assumed.
- Prices payoffs under a **GMC + Local Vol** kernel, with BSM shown alongside
  for reference rather than substituted for it.
- Classifies every quote **HIGH / MEDIUM / LOW / DEAD**, so a reader can see
  where the data is solid and where it was reconstructed.
- Returns an **independent fair value** for a quoted OTC structure, the
  volatility regime it was priced in, the delta against the desk's quote, and a
  **provenance hash** binding the certificate to its inputs, model version and
  fitted parameters.

## Three interfaces, one kernel

The MCP server is one of three ways to reach the same calculation kernel —
all sharing one API key, one call quota and one audit log:

| Interface | Endpoint / package |
|---|---|
| MCP server | `https://api.voltensor.com/mcp` |
| REST API | `https://api.voltensor.com/v1/...` |
| Python SDK | `pip install voltensor` |

This wiki documents the **MCP server** itself. For the REST API and the SDK,
see the voltensor-sdk wiki.

## Pages

- [[Connecting]] — install in Claude Code, Hermes, Cursor, and OAuth directories
- [[Tool Catalogue]] — the 37 tools and what each returns
- [[Registry & Manifest]] — server.json, smithery.yaml, the registry name
- [[Coverage]] — covered names, refresh schedule, tiers and keys

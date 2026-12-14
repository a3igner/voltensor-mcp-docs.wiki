# Coverage

## Covered names

- 83 Hong Kong listed names with a live fitted surface.

## Refresh schedule

- Two refreshes per trading day: 12:45 and 18:35 HKT.
- HKEX quotes are delayed by at least 15 minutes.

Every output carries its snapshot time (`as_of`), so a consumer always knows
which refresh a number came from.

## Tiers & keys

- **Free** — 1,000 calls/month, read-only catalogue.
- Higher tiers add quota and features (signed audit letters, on-premise
  deployment).

The same key serves all three interfaces — MCP, REST and SDK — and they share
one call quota.

## Quote quality

Each surface quote is classified HIGH / MEDIUM / LOW / DEAD so a reader can see
where the data is solid and where it was reconstructed rather than observed.

## Not investment advice

Outputs are numerical calculations under stated model assumptions. They are
not offers, not executable prices, and not investment advice. The operator
holds no SFC licence and conducts no regulated activity.

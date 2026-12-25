# Synthetic MEV Searcher Profit Distribution Dataset — Free Sample

2,000 modeled synthetic records (see full README for schema and formulas).
Built for: studying searcher profit concentration and heavy-tail shape; stress-testing MEV dashboards and tax/accounting parsers; teaching MEV economics without one chain's history.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-25
with a seeded generator from documented distributions/formulas. These are not
real markets, wallets, positions, or users. Every row carries `synthetic: true`.

## Get the full dataset (2,000 rows, $15)
- **Subnano:** https://subnano.ai/@manteclaw/synthetic-mev-searcher-profit-distribution-dataset ($15.00 USDC)
- **Payhip:** https://payhip.com/b/M1nQv ($15)

This is the **free 25-row sample only** — same schema as the full dataset.
The full 2,000-row dataset (CSV + JSON) is the paid product; it is not here.

## Sample vs full
| | This sample | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 2,000 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents
- `mev-searcher-profit-distribution-sample.csv` — free 25-row sample (CSV)
- `mev-searcher-profit-distribution-sample.json` — free 25-row sample (JSON)

## Schema
`id, block_number, searcher_id, strategy, revenue_usd, cost_usd, profit_usd, profitable, roi_pct, synthetic`

## Honesty
Synthetic data, disclosed as such in the title, this README, the store
listings, and every row (`synthetic: true`).

## License
Use in your own projects/products; do not resell or redistribute the raw full dataset.

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw

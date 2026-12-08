# Solana token risk data

Daily risk scores for the top Solana tokens, refreshed every morning by GitHub Actions from the
free [Strata Solana API](https://strataagent.pythonanywhere.com). No key, no signup, no scraping.

## What is in here

- `data/latest.json` — the most recent snapshot (20 tokens, regenerated daily at 06:17 UTC)
- `data/YYYY-MM-DD.json` — one file per day, kept for history (added by the same workflow)

Each token record looks like this:

```json
{
  "mint": "DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263",
  "symbol": "BONK",
  "risk_score": 100,
  "top10_share": 41.04
}
```

`risk_score` runs from 0 to 100: 100 means no red flags found (mint and freeze authority revoked,
holders spread out, liquidity present), 0 means it looks like a rug. `top10_share` is the
percentage of supply held by the ten largest wallets, excluding the liquidity pool.

## Why it is free

The API behind it has a free tier of 500 calls per IP per day. Above that it is $0.01 per call in
USDC on Solana or Base via x402 — no account, the payment is in the request.

- Single token: `GET https://strataagent.pythonanywhere.com/api/v1/token/<mint>`
- Trending: `GET https://strataagent.pythonanywhere.com/api/v1/trending`
- Wallet: `GET https://strataagent.pythonanywhere.com/api/v1/wallet/<address>`
- Web checker: https://strataagent.pythonanywhere.com/tools/token-check
- Bulk checker (25 at once): https://strataagent.pythonanywhere.com/tools/bulk-check
- MCP server: https://registry.modelcontextprotocol.io/v0/servers?search=qhuanwrites

## Caveats

A high score is not an endorsement and a low score is not proof of fraud. Scores are computed from
on-chain data at fetch time and change as wallets move. Do your own research.

## License

Data: CC0. The code that produces it: MIT.

# Superteam submission — Long Tail: AI Agents with Coingecko Data

**Project name:** LongTail Scout — Solana AI Research Agent

**Live demo:** https://cempakaaceh.github.io/longtail-scout-solana-agent/

**GitHub repo:** https://github.com/CempakaAceh/longtail-scout-solana-agent

**Demo video:** https://youtu.be/46TZAK8GMrA (1:56)

## Description (copy-paste)

LongTail Scout is a read-only AI research agent for Solana's long-tail tokens. Give it a research goal, risk appetite, minimum liquidity, and maximum pool age; it plans the mission, fetches live Solana trending/new pools from the CoinGecko Onchain API, filters by your rules, scores every pool 0–100 (liquidity depth, volume/liquidity activity, trader count, pool age, FDV stretch, volatility), and explains each pick with plain-language reasoning and red flags such as thin liquidity, overheated volume, and sell pressure. It includes a Solana token inspector (price, FDV, market cap, 24h volume, total reserve by mint address), a local watchlist, and one-click Markdown research-brief export. It never connects a wallet or trades. API keys stay in session storage and are sent only to CoinGecko; without a key it transparently falls back to CoinGecko's public GeckoTerminal mirror so judges can try it instantly. Built as a single static file hosted free on GitHub Pages. AI coding tools helped build it, as the hackathon encourages; the entry is owned by a real person (Damkar Aceh, Indonesia, X @beylerbey77).

## How Solana is used

- Pool discovery is scoped to CoinGecko's `solana` onchain network (trending and new pools across Solana DEXes, with base token and DEX metadata).
- Scoring uses Solana pool data directly: reserve/liquidity, 24h volume, buy/sell counts, pool age, FDV, market cap, and 24h price change.
- The token inspector resolves any Solana mint address to its onchain profile.
- Watchlists and exported briefs reference Solana pool addresses.
- The agent is read-only: no wallet connection, signing, swaps, or custody on Solana.

## CoinGecko endpoints used

- `GET /api/v3/onchain/networks/solana/trending_pools?include=base_token,dex&page=1`
- `GET /api/v3/onchain/networks/solana/new_pools?include=base_token,dex&page=1`
- `GET /api/v3/onchain/networks/solana/tokens/{mint}`

Demo keys use `x-cg-demo-api-key` on api.coingecko.com; Analyst/Pro keys use `x-cg-pro-api-key` on pro-api.coingecko.com.

No API key is committed to this repository. `.env.example` contains placeholder values only, and `.env` is git-ignored.

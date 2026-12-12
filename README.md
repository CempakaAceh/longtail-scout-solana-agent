# 🦎 LongTail Scout — Solana AI Research Agent

**Live demo:** https://cempakaaceh.github.io/longtail-scout-solana-agent/
**Demo video (1:56):** https://youtu.be/46TZAK8GMrA

LongTail Scout is a read-only AI research agent for Solana's long-tail tokens, built for the **Superteam × CoinGecko “Long Tail” hackathon — AI Agents track**.

Most token dashboards dump charts on you. LongTail Scout works like an analyst with a checklist: it takes a research goal, plans the mission, pulls live onchain data, applies your risk rules, scores every pool, and explains — in plain language — why each pool looks interesting or dangerous. It never trades, never connects a wallet, and surfaces red flags before upside.

## How the agent works

1. **Plan** — you set a goal, data source (trending or new pools), risk appetite, minimum liquidity, and maximum pool age.
2. **Fetch** — the agent calls the CoinGecko Onchain API for Solana pools (see endpoints below). Without a key it transparently falls back to CoinGecko's public GeckoTerminal mirror, so anyone can try the live demo instantly.
3. **Filter** — pools below your liquidity floor or older than your age limit are dropped.
4. **Score (0–100)** — a transparent heuristic combining:
   - liquidity depth (log-scaled),
   - trading activity (24h volume ÷ liquidity, with an overheating penalty),
   - trader count (buys + sells in 24h),
   - pool age (brand-new pools are penalised for uncertainty),
   - valuation stretch (FDV ÷ liquidity),
   - 24h volatility and sell-pressure flags.
5. **Explain** — every result gets an “Agent read” plus flags such as `⚠ thin liquidity`, `🔥 overheated volume`, `↘ sell pressure`, `✓ deep liquidity`.
6. **Watch & export** — star pools into a local watchlist and export a Markdown research brief.

There is also a **token inspector**: paste any Solana mint address to fetch its price, FDV, market cap, 24h volume, and total reserve.

## How Solana is used

Solana is the chain being researched — every data path in the agent is Solana-specific:

- **Pool discovery** queries CoinGecko's onchain dataset scoped to the `solana` network: trending pools and newly created pools across Solana DEXes, with each pool's base token and DEX included in the response.
- **Pool scoring** uses Solana pool fields directly: reserve (liquidity) in USD, 24h volume, buy/sell transaction counts, pool creation time, FDV, market cap, and 24h price change.
- **Token inspector** looks up any **Solana mint address** and returns its onchain profile (price, FDV, market cap, 24h volume, total reserve, decimals), with a link out to the token's GeckoTerminal page.
- **Watchlist & briefs** store Solana pool addresses so a research mission can be revisited and shared as a Markdown brief.
- The agent is deliberately **read-only on Solana**: no wallet connection, no signing, no swaps, no custody. It helps a human decide what deserves a closer look; it never acts onchain.

## CoinGecko API integration

With your own key (Demo or Analyst/Pro), the app calls:

- `GET https://api.coingecko.com/api/v3/onchain/networks/solana/trending_pools?include=base_token,dex&page=1` (header `x-cg-demo-api-key`)
- `GET https://pro-api.coingecko.com/api/v3/onchain/networks/solana/new_pools?include=base_token,dex&page=1` (header `x-cg-pro-api-key`)
- `GET …/onchain/networks/solana/tokens/{mint}` for the token inspector

Your key is kept only in `sessionStorage` for the current tab and is sent only to CoinGecko. **No API key is committed to this repository.**

### API key setup (placeholder only)

The live demo needs no key: choose “No key — public GeckoTerminal mirror”, or paste your own Demo/Analyst key into the demo's password field (it stays in that browser tab's session storage).

For local tooling or forks, [`.env.example`](.env.example) documents the expected variable names with **placeholder values only**:

```bash
cp .env.example .env
# then replace the placeholder in your local .env with your own key
```

`.env` is listed in [`.gitignore`](.gitignore). Never commit a real key, and never put one in frontend code, a public repo, a screenshot, or a submission form — a leaked key can be revoked and can disqualify an entry. Note the static demo does not read `.env` files; the example exists so forks and scripts have a documented, safe starting point.

## Run locally

No build step and no dependencies — it is a single static file:

```bash
# any static server works, e.g.
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` in a browser.

## Repository structure

| File | Purpose |
|---|---|
| `index.html` | The whole app: UI, agent logic, scoring, CoinGecko calls (single static file) |
| `README.md` | This document |
| `SUBMISSION.md` | Superteam submission text and endpoint list |
| `DEMO.md` | Demo video script / shot list |
| `.env.example` | Placeholder-only API key configuration for local tooling |
| `.gitignore` | Keeps local `.env` files out of git |

## Tech

- Vanilla HTML/CSS/JavaScript in one file (`index.html`), hosted free on GitHub Pages.
- CoinGecko Onchain API / GeckoTerminal data.
- `localStorage` watchlist, Markdown brief export via Blob download.

## Safety & honesty

- Read-only research tool: no wallet connection, no swaps, no custody.
- Scores are a transparent heuristic, **not financial advice** and not a buy signal.
- Sample-data preview is clearly labelled as illustrative, never presented as live data.
- Always verify contract addresses independently and do your own research.

## Author

Built by [CempakaAceh](https://github.com/CempakaAceh) (X: [@beylerbey77](https://x.com/beylerbey77)), Indonesia. AI coding tools were used to help build this project, as encouraged by the hackathon; the entry is owned by a real person.

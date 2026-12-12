# 🦎 LongTail Scout — Solana AI Research Agent

**Live demo:** https://cempakaaceh.github.io/longtail-scout-solana-agent/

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

## CoinGecko API integration

With your own key (Demo or Analyst/Pro), the app calls:

- `GET https://api.coingecko.com/api/v3/onchain/networks/solana/trending_pools?include=base_token,dex&page=1` (header `x-cg-demo-api-key`)
- `GET https://pro-api.coingecko.com/api/v3/onchain/networks/solana/new_pools?include=base_token,dex&page=1` (header `x-cg-pro-api-key`)
- `GET …/onchain/networks/solana/tokens/{mint}` for the token inspector

Your key is kept only in `sessionStorage` for the current tab and is sent only to CoinGecko. **No API key is committed to this repository.**

## Run locally

No build step and no dependencies — it is a single static file:

```bash
# any static server works, e.g.
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` in a browser.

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

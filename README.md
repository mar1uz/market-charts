# Market Charts

A private market workspace for your team: keep a shared list of symbols and their price history, chart them with indicators and drawings, and track them with watchlists, price alerts, practice trading and a screener.

Inspired by [TradingView](https://tradingview.com).

Built with [oss.new](https://oss.new) for [EveryApp](https://github.com/every-app/every-app).

## What it does

The app is a private web application on the person's Cloudflare account, behind their EveryApp Gateway. The Gateway signs people in — this app has no login of its own. Team members share imported symbols and can keep private watchlists and chart layouts.

## Why it exists

To give a small team charting, screening and paper trading on price history they import (and, optionally, a daily bar fetch), without a licensed real-time data feed or a live broker.

## Features

- Add stocks, crypto, forex, futures, indexes and funds, and load their price history from CSV.
- Chart any symbol as candles, hollow candles, bars, line, area or Heikin Ashi, from intraday to monthly, with indicators and drawings saved as private layouts.
- Keep private watchlists with last price, change and volume, sorted or in your own order.
- Set price alerts that are checked on the server whenever new bars arrive, with a log and optional email.
- Practice with paper trading accounts using market, limit and stop orders.
- Screen every symbol by type, exchange, price, change, volume, RSI and moving averages, and save your screens.

Left out: accounts and sign-in, which your Gateway handles; community ideas and scripts; a scripting language and backtester; live broker trading; licensed real-time data and news; bar replay and multi-chart grids; webhook, SMS and push alerts; heatmaps; native mobile and desktop apps.

## Architecture and stack

EveryApp + Cloudflare Workers and D1 (SQLite via Drizzle). The UI is React, TanStack Router / Start, Tailwind CSS and Base UI. Charting lives under `src/client/chart`.

```mermaid
flowchart LR
  User["Signed-in member"] --> GW["EveryApp Gateway"]
  GW --> App["Market Charts Worker"]
  App --> D1["D1 (symbols, bars, layouts, alerts, paper)"]
  App -.->|"optional weekday job"| AV["Alpha Vantage daily bars"]
  App -.->|"optional alert email"| Mail["Gateway email"]
```

JSON API under `/api` (symbols, bars as CSV, watchlists, alerts, layouts, paper accounts, screener). Scripts can call it with a Gateway personal access token.

Application routes include:

- `/` home, `/chart`, `/layouts`
- `/watchlists`, `/watchlists/$id`
- `/alerts`, `/screener`, `/symbols/$symbolId`
- `/paper`, `/paper/$id`
- `/health`
- `/api/symbols`, `/api/symbols/$ticker`, `/api/symbols/$ticker/bars`
- `/api/watchlists`, `/api/alerts`, `/api/layouts`, `/api/paper`, `/api/screener`, `/api/screens`

## Project structure

```
src/routes/              # Pages and API routes
src/client/chart/        # Charting UI
src/client/components/   # App chrome and shadcn UI
src/server/              # Server logic
src/serverFunctions/     # Server functions
src/db/                  # Drizzle schema
src/lib/                 # Shared helpers
src/tools.ts
drizzle/0000_init.sql
everyapp.config.ts       # Manifest (D1, optional email and MARKET_DATA_API_KEY)
checks/                  # Packaged-release checks
public/icon.svg
```

## Installation

Package manager: **pnpm** `10.34.5`.

Install it on your Gateway from this repository with `pnpm everyapp install <repository url>`, or from a checkout:

```sh
pnpm install
pnpm dev          # local app with a test member
pnpm test         # Vitest unit tests
pnpm run deploy   # deploy to your Cloudflare account behind your Gateway
```

Other scripts: `pnpm run types:check`, `pnpm run format:check`, `pnpm run db:generate`, `pnpm knip`.

## Configuration

There is no `.env.example`. Nothing has to be set before the app opens. Two optional features, set with `pnpm everyapp configure market-charts`:

- **Daily prices:** `MARKET_DATA_API_KEY`, a free [Alpha Vantage](https://www.alphavantage.co/support/#api-key) key. Each weekday at 22:30 UTC the app adds every symbol's new daily bars, then checks alerts and fills paper orders against them.
- **Alert emails:** your Gateway's email service, used when an alert is set to email its owner.

## Usage

After `pnpm dev`, import symbols and CSV bars, open a chart, optionally create a watchlist, alerts, saved screens, and a paper account.

The release checks run against a local Gateway; email delivery and the Alpha Vantage fetch were not exercised there.

## Assets

- `public/icon.svg` — app icon used by the EveryApp manifest.

## Limitations

- Prices come only from your CSV imports and the optional daily fetch; there is no real-time feed.
- Alpha Vantage's free tier allows 25 requests a day, one per symbol, so the daily fetch covers about 25 symbols.
- Paper orders fill against stored bars only: a working order fills when an imported or fetched bar reaches its price.

## Roadmap

No project-level `TODO` or backlog file was found. Capabilities explicitly left out (live broker trading, real-time data, a scripting language, webhooks / SMS / push, multi-chart grids, native apps) should be treated as out of scope unless you later add them.

## License

This project is licensed under the [MIT License](LICENSE).

# cryptool (crypto-thing)

## Goal
cryptool is a self-hosted toolkit for cryptocurrency market data and strategy research.
It downloads historical Coinbase candles into PostgreSQL, stores reusable strategies, runs backtests and signal-combination searches, and presents results in a web dashboard.
It targets traders and developers who want repeatable, local backtesting instead of relying only on hosted chart platforms.
The project aims to make data collection, signal testing, and strategy comparison fast and transparent.

## Existing Features
- `cryptool` command-line tool built with Cobra and Go, with config loading from `~/.config/crypto-thing/config.ini` or a custom path.
- Coinbase Advanced Trade client with JWT, HMAC, and public auth support, configurable rate limiting, retries, and exponential backoff.
- Secure credential option via `--coinbase-creds` JSON file, plus a persistent verbose flag for debugging.
- PostgreSQL integration with embedded Goose migrations: `migrate status`, `up`, `down`, and `reset`.
- Historical candle fetching with batches of up to 350 candles, precise gap detection, parallel gap filling, fake candle tracking with retry limits, and support for multiple granularities.
- `exchange coinbase history` command that backfills all tradable products, plus product sync and wallet balance sync commands.
- Backtest engine with signals: RSI, MACD, Bollinger Bands, SMA cross, EMA cross, volatility filter, and regime detection.
- Signal combinations with voting, consensus, and weighted methods, plus a profitability gate for minimum edge and risk/reward.
- Reporting metrics for total return after fees and slippage, Sharpe ratio, Sortino ratio, max drawdown, Calmar ratio, win rate, and trade count, with an optional trade log.
- `backtest combo` command that tests all non-empty signal subsets and ranks them by Sharpe ratio.
- Results persistence in the `backtest_results` table and a `strategies` table for saved strategies.
- REST API endpoints for health, stats, products, candles, signals, backtests, and strategy CRUD and runs.
- React dashboard with routes for dashboard, market, candles, signals, backtests, backtest detail, and strategy list, editor, and detail pages.
- Systemd and Jenkins deployment files for running the backend service.

## Next Steps
- **Authentication for the web dashboard** — The API routes currently have no auth check. Add login, session or API tokens, and per-user ownership before hosting the tool for more than one local user.
- **Paper trading and alerts** — Run saved strategies on a schedule against fresh candles and send alerts by Telegram or email. Users can track signals without risking funds, then opt into live trading later.
- **Walk-forward validation** — Add in-sample and out-of-sample splits, plus a buy-and-hold benchmark. Signal-combination search can overfit, so this gives users more trustworthy results.
- **Equity curves and trade charts** — Show equity curves, drawdown charts, and buy/sell markers on the candle chart. Visual review is much faster than reading tables, which improves strategy iteration.
- **Strategy comparison and sharing** — Compare several backtests side by side, export and import strategies as JSON, and ship a starter template library. Shareable links and templates help new users get value faster.
- **Risk and portfolio tools** — Add position sizing, stop-loss and take-profit rules, exposure limits, and multi-asset allocation. These features move the tool closer to real trading decisions.
- **More data sources and instruments** — Add support for additional exchanges, funding rates, and broader markets. More coverage makes the tool useful beyond Coinbase spot candles.
- **One-command onboarding** — Provide Docker Compose, a sample config, a seeded demo dataset, and a short quick-start guide. Users can then try a backtest in minutes and adoption improves.
- **Better UI usability** — Add sorting and filtering on result tables, empty states, loading feedback, and a mobile-friendly layout. Small UX fixes make the dashboard feel finished.

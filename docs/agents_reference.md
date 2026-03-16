# Agents Reference

Complete parameter reference for all 13 Heisenberg Market Intelligence agents.

All agents are accessed through `perform_parameterized_retrieval` via the MCP connection.

---

## Market Discovery

### Polymarket Markets (ID: 574)

The starting point for most Polymarket queries. Use it to find `condition_id`, `slug`, and `token_id` values needed by other agents.

**When to use:** Finding markets by topic, checking if a market exists, getting token IDs for price/orderbook data, looking up resolution outcomes.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `condition_id` | No | string | Hex condition ID of a specific market | `'0xeaff...'` |
| `market_slug` | No | string | Market slug or keyword search (partial slugs work) | `'bitcoin'`, `'trump'` |
| `event_slug` | No | string | Event slug or keyword search | `'us-election-2028'` |
| `min_volume` | No | string | Minimum traded volume in USD | `'1000'` |
| `closed` | No | string | `'True'` for resolved, `'False'` for open | `'False'` |
| `end_date_min` | No | string | Unix timestamp in SECONDS | `'1768467703'` |
| `end_date_max` | No | string | Unix timestamp in SECONDS | `'1769213303'` |

**Returns:** question, slug, event_slug, condition_id, side_a_outcome, side_b_outcome, side_a_token_id, side_b_token_id, volume_total (USD), start_date, end_date, closed, closed_date, winning_outcome.

**Important:** `side_a_token_id` and `side_b_token_id` are required inputs for Candlesticks (568) and Orderbook (572).

---

### Kalshi Markets (ID: 565)

The starting point for Kalshi queries. Use it to find tickers needed by Kalshi Trades (573).

**When to use:** Finding Kalshi markets by topic, checking status, getting tickers.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `ticker` | No | string | Exact market ticker | `'KXUFCFIGHT-25OCT25ASPGAN-ASP'` |
| `event_ticker` | No | string | Exact event ticker | `'KXUFCFIGHT-25OCT25ASPGAN'` |
| `title` | No | string | Keyword search over market title | `'MMA'`, `'Bitcoin'`, `'Fed'` |
| `status` | No | string | `'active'` or `'finalized'` | `'active'` |
| `close_time_min` | No | string | Unix timestamp in SECONDS | |
| `close_time_max` | No | string | Unix timestamp in SECONDS | |

**Returns:** ticker, event_ticker, title, status, last_price, volume, volume_24h, open_time, close_time, created_time, expiration_time, result.

**Important:** The `ticker` from this response is required for Kalshi Trades (573).

---

### Polymarket Market Insights (ID: 575)

Structural quality analysis of Polymarket markets. Surfaces liquidity, volume dynamics, whale concentration, and participation metrics.

**When to use:** Evaluating market quality before trading — is it liquid? Whale-dominated? Is volume organic? For basic market search, use Polymarket Markets (574) instead.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `condition_id` | No | string | Hex condition ID or `'ALL'` | `'0x5846...'` |
| `min_volume_24h` | No | string | Minimum 24h volume in USD | `'50000'` |
| `min_liquidity_percentile` | No | string | Minimum liquidity percentile 0–100 | `'70'` |
| `volume_trend` | No | string | Activity momentum filter | `'Spiking'`, `'Normal'`, `'Declining'` |
| `min_top1_wallet_pct` | No | string | Min % held by top wallet (0–100) | `'60'` |
| `max_unique_traders_7d` | No | string | Max unique traders in 7 days | `'10'` |

**Returns:** slug, question, condition_id, end_date, market_active, market_closed, current_volume_24h, current_volume_7d, liquidity_percentile, liquidity_tier, volume_trend, top1_wallet_pct, top3_wallet_pct, whale_control_flag, unique_traders_7d, trades_per_hour_avg, peak_hour_trades, trade_concentration_flag.

---

## Price & Orderbook

### Polymarket Candlesticks (ID: 568)

OHLC candlestick price data for a specific Polymarket outcome token.

**When to use:** Price charting, trend analysis, historical price lookup.

**Prerequisite:** You need a `token_id` from Polymarket Markets (574) — use `side_a_token_id` or `side_b_token_id`.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `token_id` | **Yes** | string | Outcome token ID from Markets agent | `'5863944703308566...'` |
| `interval` | **Yes** | string | Candle interval | `'1m'`, `'5m'`, `'15m'`, `'1h'`, `'4h'`, `'1d'`, `'1w'` |
| `start_time` | **Yes** | string | Unix timestamp in SECONDS | `'1769219100'` |
| `end_time` | **Yes** | string | Unix timestamp in SECONDS | `'1769508420'` |

**Returns:** candle_time, open, high, low, close, mean, volume, trade_count, outcome, condition_id, token_id, bid/ask OHLC (bid_open, bid_high, bid_low, bid_close, ask_open, ask_high, ask_low, ask_close).

---

### Polymarket Orderbook (ID: 572)

Historical order book snapshots for a specific Polymarket outcome token.

**When to use:** Analyzing liquidity depth, spread, and order flow over time.

**Prerequisite:** You need a `token_id` from Polymarket Markets (574).

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `token_id` | **Yes** | string | Outcome token ID from Markets agent | `'6943554531335734...'` |
| `start_time` | **Yes** | string | Unix timestamp in **MILLISECONDS** | `'1769902905868'` |
| `end_time` | **Yes** | string | Unix timestamp in **MILLISECONDS** | `'1770034843377'` |

> **Warning:** This agent uses MILLISECOND timestamps (13 digits), unlike most other agents which use SECONDS (10 digits). Multiply seconds by 1000 to convert.

**Returns:** timestamp, token_id, bids (JSON array of `{price, size}` sorted by price desc), asks (JSON array of `{price, size}` sorted by price asc).

---

## Trade Intelligence

### Polymarket Trades (ID: 556)

Individual trade executions on Polymarket with price, size, outcome, wallet, and transaction hash.

**When to use:** Analyzing trading activity on a specific market, tracking a wallet's trades, investigating trade flow and timing.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `proxy_wallet` | No | string | Wallet address or `'ALL'` | `'0x4bfb...'` |
| `condition_id` | No | string | Hex condition ID or `'ALL'` | `'0x5846...'` |
| `market_slug` | No | string | Market slug | `'bitcoin-up-or-down-january-9-10am-et'` |
| `side` | No | string | `'BUY'` or `'SELL'` | `'BUY'` |
| `start_time` | No | string | Unix timestamp in SECONDS | `'1767973812'` |
| `end_time` | No | string | Unix timestamp in SECONDS | `'1767973860'` |

**Returns:** id, condition_id, slug, outcome, side, price (0–1), size (shares), proxy_wallet, timestamp, transaction_hash.

---

### Kalshi Trades (ID: 573)

Individual trades on Kalshi markets by ticker and time range.

**When to use:** Analyzing trade-level activity on a specific Kalshi market.

**Prerequisite:** You need a `ticker` from Kalshi Markets (565).

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `ticker` | **Yes** | string | Exact market ticker from Kalshi Markets | `'KXBTC15M-26FEB030730-30'` |
| `start_time` | **Yes** | string | Unix timestamp in SECONDS | `'1770121317'` |
| `end_time` | **Yes** | string | Unix timestamp in SECONDS | `'1770121748'` |

**Returns:** trade_id, ticker, taker_side (`'yes'` or `'no'`), yes_price (0–100 cents), no_price (0–100 cents), count (contracts traded), created_time.

---

## Wallet Intelligence

### Heisenberg Leaderboard (ID: 584)

Ranks Polymarket wallets using the proprietary Heisenberg Score (H-Score) — a composite metric to surface consistent, high-quality traders while filtering out bots, lucky streaks, and wash traders. All metrics are computed over a rolling 15-day window.

**When to use:** Finding the best traders by quality (not just raw PnL).

**Parameters (all optional):**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `min_roi_15d` | No | string | Minimum 15-day ROI | `'0.2'` |
| `min_win_rate_15d` | No | string | Minimum win rate 0–1 | `'0.45'` |
| `max_win_rate_15d` | No | string | Maximum win rate 0–1 | `'0.95'` |
| `min_total_trades_15d` | No | string | Minimum trades | `'50'` |
| `max_total_trades_15d` | No | string | Maximum trades | `'20000'` |
| `min_pnl_15d` | No | string | Minimum realized PnL in USD | `'5000'` |
| `sort_by` | No | string | Sort metric | `'h_score'`, `'roi'`, `'pnl'`, `'win_rate'`, `'trades'`, `'sharpe'` |

**Returns:** leaderboard_rank, wallet, tier (Elite/Sharp/Solid/Emerging), h_score, roi_pct_15d, win_rate_pct_15d, sharpe_ratio_15d, total_trades_15d, markets_traded_15d, total_pnl_15d, total_volume_15d, trajectory (improving/stable/declining).

---

### Polymarket Leaderboard (ID: 579)

Ranked wallet performance by raw PnL within a selected time window.

**When to use:** Finding top traders by raw PnL over 1–30 days. For smarter ranking that filters bots, use Heisenberg Leaderboard (584) instead.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `wallet_address` | **Yes** | string | Wallet address or `'ALL'` for full leaderboard | `'ALL'` |
| `leaderboard_period` | **Yes** | string | Time window | `'1d'`, `'3d'`, `'7d'`, `'30d'` |
| `min_total_pnl` | No | string | Minimum PnL in USD | `'100'` |
| `max_total_pnl` | No | string | Maximum PnL in USD | |
| `min_win_rate` | No | string | Minimum win rate 0–1 | `'0.5'` |
| `max_win_rate` | No | string | Maximum win rate 0–1 | |
| `min_sharpe_ratio` | No | string | Minimum Sharpe ratio | `'1.0'` |
| `max_sharpe_ratio` | No | string | Maximum Sharpe ratio | |

**Returns:** rank, address, total_pnl, roi, win_rate, sharpe_ratio, total_volume, markets_traded, total_trades.

---

### Wallet 360 (ID: 581)

Comprehensive 360-degree wallet profile with 60+ metrics covering performance, risk, behavior, and anomaly detection.

**When to use:** Deep-diving into a specific wallet — risk assessment, bot/sybil detection, strategy analysis, behavioral profiling.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `proxy_wallet` | **Yes** | string | Wallet address | `'0xbbaa9...'` |
| `window_days` | **Yes** | string | Calculation window | `'1'`, `'3'`, `'7'`, `'15'` |

**Returns 60+ fields including:**

- **Performance:** total_trades, win_rate, total_pnl, roi, best_trade, worst_trade
- **Risk:** sharpe_ratio, sortino_ratio, calmar_ratio, max_drawdown, profit_factor, ulcer_index
- **Behavior:** markets_traded, avg_position_size, category_diversity_score, performance_trend, equity_curve_pattern
- **Anomaly detection:** sybil_risk_flag, timing_anomaly_flag, suspicious_win_rate_flag, position_size_volatility_flag, risk_level (LOW/MEDIUM/HIGH), combined_risk_score, flagged_metrics

---

### Wallet Stats All Time (ID: 586)

Quick all-time aggregate statistics for a single Polymarket wallet.

**When to use:** Getting a fast snapshot of a wallet's lifetime performance. For time-windowed breakdown, use PnL (569). For detailed metrics, use Wallet 360 (581).

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `wallet_address` | **Yes** | string | Proxy wallet address | `'0x6ac5bb...'` |

**Returns:** proxy_wallet, total_trades, avg_trade_size, avg_pnl_per_trade, total_invested, total_pnl, roi_pct, last_updated.

---

### Polymarket PnL (ID: 569)

Realized PnL for a Polymarket wallet over a time range. Returns realized gains only — does not include unrealized PnL from open positions.

**When to use:** Tracking a wallet's profit/loss over time with daily/weekly/monthly breakdown.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `wallet` | **Yes** | string | Proxy wallet address | `'0x8e433d...'` |
| `granularity` | No | string | Aggregation interval (default: `'1d'`) | `'1d'`, `'3d'`, `'1w'`, `'1m'`, `'all'` |
| `start_time` | No | string | Start date as `YYYY-MM-DD` | `'2026-02-10'` |
| `end_time` | No | string | End date as `YYYY-MM-DD` | `'2026-02-28'` |
| `condition_id` | No | string | Hex condition ID to filter to one market | `'0x3586...'` |

> **Note:** This agent uses DATE STRINGS (`YYYY-MM-DD`), not unix timestamps.

**Returns:** date, proxy_wallet, pnl (USD), invested (USD), trades (count), wins, losses, win_rate (0–1).

---

## Social

### Social Pulse (ID: 585)

Trending social media posts (tweets) matching keywords within a time window.

**When to use:** Gauging social sentiment around prediction market topics, news events, or trending subjects. This is the only agent for social/Twitter data.

**Parameters:**

| Parameter | Required | Type | Description | Example |
|-----------|----------|------|-------------|---------|
| `keywords` | **Yes** | string | Comma-separated keywords in curly braces, NO spaces between keywords | `'{Trump,election,MAGA}'`, `'{Bitcoin,crypto,BTC}'` |
| `hours_back` | **Yes** | string | Hours to look back | `'12'`, `'24'`, `'48'` |

> **Tip:** When analyzing a specific market, extract 2–4 meaningful keywords from the market question or slug.

**Returns:** id, content (full tweet text), username, url, created_on, like_count, retweet_count, reply_count, quote_count, tweet_count, acceleration (activity growth rate), author_diversity_pct, pct_last_1h, pct_last_6h.

---

## Agent Dependency Graph

Some agents require outputs from other agents as inputs:

```
Polymarket Markets (574) ──→ Candlesticks (568)     [needs token_id]
                         ──→ Orderbook (572)         [needs token_id]
                         ──→ Market Insights (575)    [needs condition_id]
                         ──→ Polymarket Trades (556)  [needs condition_id]

Kalshi Markets (565)     ──→ Kalshi Trades (573)      [needs ticker]

Heisenberg Leaderboard (584) ──→ Wallet 360 (581)    [needs wallet address]
                             ──→ Wallet Stats (586)   [needs wallet address]
                             ──→ PnL (569)            [needs wallet address]
                             ──→ Polymarket Trades (556) [needs wallet address]
```

## Timestamp Formats

| Agent | Format | Example |
|-------|--------|---------|
| Most agents | Unix seconds (10 digits) | `'1769219100'` |
| Orderbook (572) | Unix **milliseconds** (13 digits) | `'1769902905868'` |
| PnL (569) | Date string | `'2026-02-10'` |

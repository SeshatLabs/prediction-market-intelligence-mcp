# Copy-Trade Research Workflow

A 3-step Claude prompt sequence to find and evaluate top Polymarket traders.

## Step 1 — Find top wallets

```
Using the Heisenberg Leaderboard (agent 584), show me wallets in the
Elite or Sharp tier with at least 45% win rate, minimum 50 trades in
15 days, and an improving trajectory. Sort by H-Score.
```

## Step 2 — Deep profile a wallet

```
Run a Wallet 360 (agent 581) on [wallet_address] with a 15-day window.
Summarize their risk profile, behavioral patterns, sybil risk flags,
and top market categories.
```

## Step 3 — Review recent trades

```
Show me the last 30 trades for [wallet_address] using Polymarket Trades
(agent 556). Identify patterns in their entry timing, market selection,
and position sizing.
```

## What to look for

- **H-Score consistency**: Elite/Sharp tier wallets with improving trajectory are the strongest signals
- **Sybil risk**: Wallet 360 flags suspicious patterns — skip wallets with HIGH risk level
- **Trade patterns**: Look for consistent position sizing and diverse market selection rather than concentrated bets

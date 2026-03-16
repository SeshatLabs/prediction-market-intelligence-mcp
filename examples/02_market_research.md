# Market Research Workflow

## Discover active markets

```
Using Polymarket Market Insights (agent 575), show me markets with
over $50,000 in 24h volume, high liquidity percentile, and a Spiking
or Normal volume trend. Flag any with whale concentration issues.
```

## Search a specific topic

```
Search Polymarket Markets (agent 574) for markets with slug keyword
'fed' or 'interest-rate' that are still open. Return their condition_ids,
current volume, and end dates.
```

## Price history

```
Get the token_id for the YES outcome of [market_slug] from Polymarket
Markets (574), then pull 1-day candlesticks for the last 30 days from
Candlesticks (568). Describe the price trend.
```

## Combine with orderbook depth

```
Using the same token_id, pull the orderbook (agent 572) for the last
24 hours. How deep is the bid side? Is there support at current prices
or is the book thin?
```

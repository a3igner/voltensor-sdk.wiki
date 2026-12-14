# Quick Start

```python
import voltensor

client = voltensor.Client(api_key="vt_live_YOUR_KEY")
```

## Discover what's available

```python
>>> client.list_tools()
['accumulator__history', 'accumulator__price', 'ads__index', ..., 'universe__list']
```

`list_tools()` returns every tool the server exposes — the SDK builds this from
`GET /v1/tools` at first use, so it always matches the live backend.

## Call any tool

Every tool is a method on the client, taking the same parameters it takes over
MCP:

```python
# the fitted vol surface for Tencent, front expiry
surface = client.vol_surface_hk__surface(hk_ticker="0700", expiry="2026-12")
print(surface["rows"], surface["as_of"])
```

Tool results are a dict with two keys:

- `rows` — a list of dicts, one per returned record
- `as_of` — the ISO timestamp of the market snapshot the numbers came from

## The three named endpoints

Four endpoints have convenience methods (they are aliases for the underlying
tools):

| Method | REST | Tool it aliases |
|---|---|---|
| `client.coverage()` | `GET /v1/coverage` | `universe__list` |
| `client.vol_surface("0700", ...)` | `GET /v1/vol-surface/0700` | `vol_surface_hk__surface` |
| `client.price(...)` | `GET /v1/price` | `otc_pricing__price` |
| `client.verify(...)` | `POST /v1/verify` | `audited_pricing__verify` |

```python
cov = client.coverage()                    # covered tickers / expiries / strikes
audit = client.verify(hk_ticker="0700", strike_pct=0.97)   # audit certificate
```

## pandas

```python
df = client.to_frame(surface)
print(df[["hk_strike", "hk_implied_vol"]].head())
```

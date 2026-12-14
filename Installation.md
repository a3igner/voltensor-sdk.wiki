# Installation

## Requirements

- Python ≥ 3.8
- `requests` (installed automatically)

## Install

```bash
pip install voltensor
```

## Get an API key

1. Sign in at https://voltensor.com and open the account dashboard.
2. Issue a key. Keys are named `vt_live_...` and are per-organisation.
3. The Free tier is 1,000 calls/month; higher tiers add quota and features
   (signed audit letters, on-premise deployment).

The same key serves all three interfaces — MCP, REST and this SDK — and they
share one call quota.

## Configure

Pass the key to the client:

```python
import voltensor

client = voltensor.Client(api_key="vt_live_YOUR_KEY")
```

Or set it in the environment and use the module-level convenience functions
(no client object):

```bash
export VOLTENSOR_API_KEY="vt_live_YOUR_KEY"
```

```python
import voltensor

r = voltensor.universe__list()   # module-level shortcut
```

## Optional: pandas

```bash
pip install "voltensor[pandas]"
```

Adds `client.to_frame(...)` to turn a tool's rows into a `DataFrame`.

## Install from source (development)

```bash
pip install "voltensor @ git+https://github.com/a3igner/voltensor-sdk.git"
```

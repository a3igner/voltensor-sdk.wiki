# Examples

## 1. Which tickers does VOLτENSOR price?

```python
import voltensor

client = voltensor.Client(api_key="vt_live_YOUR_KEY")
cov = client.coverage()
print(len(cov["rows"]), "names covered")
print(cov["rows"][0])   # {'hk_ticker': '0001', 'hk_name_en': 'CK HUTCHISON ...', ...}
```

## 2. A vol surface slice, into pandas

```python
surface = client.vol_surface_hk__surface(hk_ticker="0700", expiry="2026-12")
df = client.to_frame(surface)
df = df.sort_values("hk_strike")
print(df[["hk_strike", "hk_moneyness", "hk_implied_vol"]].head())
```

## 3. Audit a quoted OTC structure

```python
audit = client.verify(hk_ticker="0700", strike_pct=0.97)
# independent fair value, volatility regime, desk delta (bp), provenance hash
print(audit["rows"], audit["as_of"])
```

The provenance hash binds the inputs, model version and fitted parameters, so
the result can be reproduced later without trusting any archive.

## 4. Loop the catalogue safely

```python
for name in client.list_tools():
    doc = client.tools[name]["description"]
    print(f"{name}: {doc[:80]}")
```

## 5. Module-level shortcuts (no client object)

```bash
export VOLTENSOR_API_KEY="vt_live_YOUR_KEY"
```

```python
import voltensor
r = voltensor.universe__list()
```

## 6. Staging / custom endpoint

```python
client = voltensor.Client(api_key="...", base_url="https://staging.voltensor.com")
```

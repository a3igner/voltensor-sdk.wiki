# Tool Discovery

The SDK has **no hardcoded tool list**. On the first call it fetches
`GET /v1/tools`, which returns every tool with its name, description and
parameters, and exposes each one as a method via `__getattr__`.

## Why this matters

- A tool added to the backend is callable from the SDK **immediately** — no
  SDK upgrade, no version bump.
- The client can never drift from the server. `list_tools()` is the truth.
- Tool docstrings come from the server, so `help(client.ads__index)` shows the
  live description.

## Access the catalogue directly

```python
>>> client.tools                # dict: name -> {description, params}
{'accumulator__history': {'description': '...', 'params': {...}}, ...}
```

## Call a tool by name (dynamic)

```python
# equivalent to client.universe__list(), but the name is a runtime string
result = client.tool("universe__list")
```

Useful when the tool name is chosen by user input or configuration.

## Overriding the base URL

```python
client = voltensor.Client(api_key="...", base_url="https://api.voltensor.com")
```

Point `base_url` at any compatible deployment (e.g. a staging server) — the
same client works unchanged.

# Error Handling

All failures raise `voltensor.VoltensorError`, which carries three attributes:

```python
try:
    client.verify(hk_ticker="0700")
except voltensor.VoltensorError as e:
    print(e.status)   # HTTP status (0 for a transport failure)
    print(e.code)     # machine-readable code, when the server provides one
    print(str(e))     # "[status] message (code)"
```

## Common cases

| `e.status` | `e.code` | Meaning |
|---|---|---|
| `0` | *(empty)* | Network/transport failure (DNS, timeout, connection reset) |
| `401` | *(empty)* | Missing or invalid API key |
| `429` | `quota_exceeded` | Monthly call quota exhausted |
| `429` | `rate_limited` | Per-key burst limit (carries `retry-after`) |
| `400` | `invalid_arguments` | A required parameter is missing, or a value is malformed |
| `404` | `not_found` | Unknown tool name |

## Unknown tool

Calling a method that isn't in the catalogue raises `AttributeError` (not
`VoltensorError`), because the SDK can't even form a request:

```python
>>> client.no_such_tool()
AttributeError: unknown tool 'no_such_tool' (call list_tools())
```

## Retrying transport errors

`VoltensorError` with `status == 0` is safe to retry with backoff; server
errors (4xx/5xx) are not — retrying a `429` quota error without waiting just
burns more quota on the counter.

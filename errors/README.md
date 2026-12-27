# Error Catalog — urirun-connector-a2a

Consumer error catalog required by `wellmanifest/logs`, derived from `urirun_api_a2a/server.py`.

## HTTP Error Responses

| Error | HTTP | Source | Summary |
| --- | --- | --- | --- |
| `uri required` | `400` | `urirun_api_a2a/server.py` | Invocation payload omitted required `uri` field. |
| `not found` | `404` | `urirun_api_a2a/server.py` | Requested HTTP route was not found. |

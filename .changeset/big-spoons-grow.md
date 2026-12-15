---
"@prefecthq/fastmcp-ts": patch
---

`MultiServerClient.connect()` now waits for pending connections and closes all clients before reporting a startup failure. This can delay rejection until the slowest attempt settles.

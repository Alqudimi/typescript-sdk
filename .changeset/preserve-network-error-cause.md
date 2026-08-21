---
'@modelcontextprotocol/core-internal': patch
'@modelcontextprotocol/client': patch
---

Preserve the underlying network failure as the standard `Error.cause` when version negotiation fails, so error-chain tooling can expose the original diagnostic instead of requiring SDK-specific access through `SdkError.data`.

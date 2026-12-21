---
'@code.store/arcxp-sdk-ts': patch
---

Update uuid from 9.x to 11.1.1

uuid before 11.1.1 is flagged by GHSA-w5hq-g745-h8pq. The SDK was not exploitable: it always passes a new 16-byte buffer to `v5`. The update removes the finding from security scanners.

Generated Arc IDs do not change.

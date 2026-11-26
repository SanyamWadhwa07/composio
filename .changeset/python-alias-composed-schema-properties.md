---
'@composio/python-sdk': patch
---

Alias property names inside `anyOf`, `oneOf`, and `allOf` branches of Python tool schemas. A nested object or array that a tool declares as optional, such as Pydantic's `Optional[Model]`, now exposes names like `$top` and `@odata.type` through the same safe aliases as directly nested properties, and the original names are restored before execution. This matches the TypeScript Anthropic provider, which already sanitizes keys inside these branches.

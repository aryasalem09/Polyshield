## 2024-05-24 - Fail closed on bounded tree traversal
**Vulnerability:** Sandbox evasion via deep nesting.
**Learning:** Security checks that traverse arbitrary structures (like trees) must explicitly throw an error (fail closed) when constraints like maximum recursion depth are reached, rather than failing silently (e.g., returning without checking).
**Prevention:** Always use explicit error throws when arbitrary bounds limits are reached in critical checks to prevent implicit evasion.

## 2025-02-28 - Sandbox Path Evasion via Recursion Depth Limit
**Vulnerability:** `assertPathArgsInScope` and `remapArgs` functions in `src/sandbox.js` enforce a hardcoded recursion depth limit of 8 (`if (depth > 8) return;`). A nested payload deeper than 8 levels (e.g., `{"a":{"b":{"c":{"d":{"e":{"f":{"g":{"h":{"i":{"path":"/etc/passwd"}}}}}}}}}}}`) bypassed the path validation completely without throwing an error.
**Learning:** Security validation functions that traverse arbitrary nested structures must fail closed (throw an error) when limits are exceeded, rather than silently returning or ignoring deep elements.
**Prevention:** Explicitly throw a recursion depth limit error instead of silently returning when traversing untrusted JSON payloads for security checks.

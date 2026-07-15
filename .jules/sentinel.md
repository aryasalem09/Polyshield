## 2024-07-15 - Sandbox bypass via deeply nested structures
**Vulnerability:** The `assertPathArgsInScope` and `remapArgs` functions traversed arbitrary object trees to validate paths but returned silently when `depth > 8`, bypassing path scope checks for deeply nested arguments.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed (throw errors) rather than returning silently when limits like recursion depth are exceeded.
**Prevention:** Always throw an explicit error or deny access when validation boundaries (like max depth) are hit, rather than degrading to a no-op.

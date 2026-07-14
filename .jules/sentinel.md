## 2024-06-12 - [Sandbox Evasion]
**Vulnerability:** Deeply nested JSON arguments can evade path-scope checking and remapping in `assertPathArgsInScope` and `remapArgs`.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed (e.g., explicitly throw errors when constraints like recursion depth limits are exceeded, rather than returning silently). Returning silently bypasses security checks for deeply nested content.
**Prevention:** Throw explicitly when recursion limits are reached in validation logic.

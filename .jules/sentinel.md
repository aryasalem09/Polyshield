## 2025-07-05 - [Path Traversal] Sandbox argument validation path traversal via depth bypass
**Vulnerability:** The sandbox argument validation algorithm `assertPathArgsInScope` and `remapArgs` stopped checking for paths beyond 8 layers of nesting by failing open (silently returning).
**Learning:** Security checks that traverse arbitrary tree structures must fail closed (explicitly throw errors) when constraints like recursion depth limits are exceeded, rather than returning silently.
**Prevention:** If an input tree is too deep to be fully analyzed, throw an error instead of stopping validation and assuming it is safe.

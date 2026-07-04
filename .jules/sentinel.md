## 2025-07-04 - Recursive Sandbox Evasion Vulnerability
**Vulnerability:** A critical flaw existed in argument traversal code (`assertPathArgsInScope` and `remapArgs`) where exceeding a max recursion depth of 8 would silently return instead of failing. This meant an attacker could bypass scope restrictions simply by nesting payload strings deeper than 8 object layers.
**Learning:** Returning silently or passing values unchanged upon reaching traversal depth limits in security-critical validation creates an immediate bypass. Security boundaries must fail closed.
**Prevention:** Always throw exceptions or explicitly fail when resource or depth limits prevent full validation of arbitrary inputs.

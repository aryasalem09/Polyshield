## 2026-07-22 - Path Traversal bypass via deeply nested argument trees
**Vulnerability:** Polyshield's argument traversal bounded checks silently returned when exceeding the depth limit (depth > 8), bypassing validation for arguments buried deeply in nested structures, which allows escaping path scopes.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed. When hitting a hard depth limit, silently skipping recursion skips the security check entirely, allowing an attacker to hide malicious payload deep inside the tree.
**Prevention:** Always throw an explicit error or fail closed when constraints like recursion depth limits are exceeded during validation.

## 2023-07-23 - Sandbox Depth Limits Failed Open
**Vulnerability:** Sandbox depth limits for arguments parsing silently skipped deep nested structures, which allows attackers to pass path escapes nested deeper than 8 levels.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed (explicitly throw errors when constraints like recursion depth limits are exceeded, rather than returning silently).
**Prevention:** If maximum iteration or depth is reached during validation traversals, explicit throws should happen instead of graceful returns that assume security.

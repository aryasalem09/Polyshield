## 2024-05-24 - Fail Closed on Recursion Limits
**Vulnerability:** Tree traversal in sandbox argument parsing silently stopped at max depth, potentially allowing malicious nested arguments to bypass path scoping.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed (e.g., explicitly throw errors when constraints like recursion depth limits are exceeded) rather than returning silently.
**Prevention:** Always throw exceptions when security validation traversal limits are hit to ensure unvalidated data cannot be processed.
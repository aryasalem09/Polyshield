## 2024-05-18 - Depth Limit Sandbox Escape Bypass
**Vulnerability:** Path traversal checks in `assertPathArgsInScope` iterated over objects and arrays up to depth 8. However, when the limit was hit, it returned silently instead of failing closed, allowing deeper malicious paths to completely bypass sandbox validation.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed (e.g., explicitly throw errors when constraints like recursion depth limits are exceeded) rather than returning silently.
**Prevention:** Always throw exceptions or explicitly reject input when a maximum recursion depth or iteration bound is hit during a security check.

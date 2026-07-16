## 2024-05-24 - Path Traversal via Deeply Nested Arguments
**Vulnerability:** The sandbox argument validation (`assertPathArgsInScope` and `remapArgs`) failed open by returning silently when argument tree traversal exceeded a depth of 8.
**Learning:** Security checks that traverse arbitrary input tree structures must fail securely (e.g., throw an error) when limits (like maximum recursion depth) are reached, instead of silently returning. Attackers can bypass validation by embedding malicious payloads deep enough in nested objects or arrays to exceed the threshold.
**Prevention:** Always enforce constraints strongly by throwing errors on maximum depth, ensuring an explicit "fail closed" behavior for input sanitization and validation.

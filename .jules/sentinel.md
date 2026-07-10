## 2024-07-10 - Path Traversal Depth Limit Bypass
**Vulnerability:** Security checks (`assertPathArgsInScope`, `remapArgs`) silently bypassed evaluation on deep objects (`depth > 8`), allowing malicious path arguments hidden in deeply nested structures to evade the filesystem sandbox and allow arbitrary path traversal or escaping the sandbox root.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed. When hitting limits like recursion depth, they must throw an error or deny the action rather than returning silently and letting the uninspected payload execute.
**Prevention:** Always fail securely by explicitly throwing an error when constraints (like max depth) are exceeded during validation or sanitization, ensuring unvalidated data is never processed.

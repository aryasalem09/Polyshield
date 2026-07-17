## 2024-07-17 - Missing recursion limit error throw, Tree Traversal Sandbox Escape
**Vulnerability:** The sandbox scope checking logic (`assertPathArgsInScope` and `remapArgs`) had a depth limit on traversing tree structures for validation, but simply stopped traversing silently rather than throwing an error when exceeding the maximum depth limit (`> 8`).
**Learning:** Security checks that traverse objects need to fail closed when hitting safety constraints (like recursion limits). By silently returning, the function allowed an attacker to bypass directory constraints by deeply nesting a payload.
**Prevention:** Always explicitly throw errors when exceeding traversal constraints rather than silently aborting, so the system fails securely.

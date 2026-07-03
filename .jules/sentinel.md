## 2024-05-24 - Sandbox Argument Traversal Fail-Open

**Vulnerability:** Sandbox path scope validation (`assertPathArgsInScope`) and argument mapping (`remapArgs`) failed open when argument tree recursion exceeded a depth of 8, silently returning instead of throwing. This allowed bypassing sandbox path validation by providing deeply nested arguments.
**Learning:** Security checks that traverse arbitrary input tree structures must explicitly fail closed (throw errors) when bounding constraints like max recursion depth are exceeded, to prevent silent bypasses.
**Prevention:** Ensure depth checks in recursive validation functions explicitly throw an exception rather than returning silently.

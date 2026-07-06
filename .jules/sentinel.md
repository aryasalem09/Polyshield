
## 2024-07-06 - Path Validation Bypass via Deep Nesting
**Vulnerability:** Sandbox path checking logic (`assertPathArgsInScope`) and dry-run remapping (`remapArgs`) failed to properly handle deeply nested JSON RPC arguments. They truncated traversal after a depth of 8 but silently returned success (fail open).
**Learning:** Returning silently when reaching constraints like recursion limits on arbitrary tree structures allows adversaries to bypass the logic entirely simply by hiding bad inputs deeply within a nested structure.
**Prevention:** Security checks that traverse arbitrary tree structures must explicitly fail closed (throw errors) when they exceed depth limits, refusing the operation rather than proceeding without checking everything.

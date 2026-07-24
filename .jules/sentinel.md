## 2024-07-24 - Sandbox Evasion via Silent Depth Limit
**Vulnerability:** The sandbox scope checking (`assertPathArgsInScope`) and argument remapping (`remapArgs`) failed open when argument structures were too deep, silently returning rather than throwing.
**Learning:** Security checks that traverse arbitrary tree structures must fail closed (throw an error) when constraints like recursion depth limits are exceeded.
**Prevention:** Explicitly throw an error when recursion depth limits are hit in security traversal code, instead of silently returning early.

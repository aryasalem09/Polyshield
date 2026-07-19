## 2024-05-18 - Sandbox Bypass via Deeply Nested Arguments
**Vulnerability:** The sandbox path argument validation (`assertPathArgsInScope`) and transformation (`remapArgs`) functions silently stopped processing nested argument objects if their depth exceeded 8 (`if (depth > 8) return;`). This allowed malicious path traversal inputs to completely bypass validation if nested 9+ layers deep.
**Learning:** Security checks that traverse arbitrary input tree structures must "fail closed" rather than "fail open" or return silently when encountering structural limits (like recursion depth limits).
**Prevention:** Always explicitly throw errors when a security constraint or structural limit is exceeded during input validation (e.g. `if (depth > 8) throw new Error(...)`).

# Simplicity review without Ponytail

Read the entire change against the agreed goal. Look for unnecessary scope,
duplicate helpers, unused options, dead branches and premature abstractions.

Prefer deletion, then an existing repo pattern, the platform or standard
library, then a suitable installed dependency. Trace callers and tests before
proposing removal. Preserve validation, accessibility, access controls,
error handling, auditability and recovery.

Return the exact code to remove, the simpler alternative and the test that
must still pass. If the change is already minimal, say so. Do not edit it.

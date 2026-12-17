# Classify findings

For every claim, identify the revision, file and line, trigger, user impact,
severity and smallest safe correction. Use synthetic data and isolated
environments. Never risk live systems or send real messages to obtain proof.

- **Verified defect**. The reviewer supplies a reproducible command or action,
  expected behaviour and observed failure. The chair independently repeats
  the safe check on the reviewed revision and confirms the failure violates
  the requirement. Distinguish existing failures from regressions.
- **Identified risk**. Trace a credible failure path through the code. If a
  reproduction is unsafe, unavailable or inconsistent, state why and name
  the missing check. A material risk can block readiness even without a run.
- **Simplification**. Describe what can be removed, its replacement and a
  check that protects the required behaviour. Report separately from bugs.

Merge duplicates by cause. Retain independent failures. Reject unsupported
speculation and style preferences. Account for disputed or downgraded material
claims with a short reason. Never treat an absent reviewer as a clean result.

---
name: rstack-council
description: Lead design discovery for changes that span multiple components or convene an independent OpenAI and Claude discussion for a consequential tradeoff. Trace affected paths, compare alternatives and draft an ADR when needed. Stay in design mode.
license: MIT
---

# rstack | Council

Help the human make one product or architecture decision. Start with the
question, the stakes and what the team has already settled.

## Interview the decision owner

Read the proposal, relevant code and prior decisions. Resolve factual questions
through research. Ask only about unsettled choices that change the outcome.
Explain the impact, offer concrete options and recommend one. Send the
question to the orchestrator during a swarm so independent work continues.

For an import performance target, first establish when the clock stops.
A file can finish uploading long before its records are available to query.

## Trace cross-cutting changes

Before builders start, trace the affected behaviour across the affected
components and interfaces. Keep routine, local work to the relevant caller and checks.

1. Start at the shared behaviour. Find every caller and work back to every
   entry point. Follow each execution path forward through downstream services,
   data reads and writes, side effects and external dependencies.
2. Check alternative paths that can bypass the proposed change. Look for
   direct calls, parallel implementations, jobs, imports, legacy paths and
   fallbacks where applicable. Check configuration and feature flags that
   select a different path. Record where each path applies the proposed rule,
   qualifies for an exemption or still bypasses the rule.
3. Record the path, file and symbol evidence, affected contract or control,
   and verification needed. Report each gap with its impact, owner and next
   check. Flag gaps that block a decision or the affected work.

## Compare options

When a consequential tradeoff remains, compare the options with the decision
owner.

1. Derive criteria from the brief, including user impact and reversibility.
   Distinguish mandatory constraints such as data integrity from preferences.
2. Share the path evidence when available. Follow
   [model routing](../rstack/references/model-routing.md) and the
   [deliberation procedure](references/deliberation.md). Obtain independent
   OpenAI and Claude proposals before sharing either conclusion.
3. Compare each design against each criterion. Include retaining the current
   design when viable. Have the seats challenge each other's strongest assumption.
4. For a material disagreement, seek an independent judgement within budget.
   Reserve product priorities and the final choice for the human.

If only one model participates, say so. Never invent another opinion. Stop
when a round adds no evidence or only a human preference remains.

## Return the decision

Lead with the recommendation, its strongest objection and what the human
must decide. Show the alternatives side by side. Explain which ideas you
combined, what you rejected and why. Flag unresolved assumptions.

When the work calls for an architecture decision record, use the
[ADR guide](references/adr.md). Return the draft in chat unless asked
to save it. Pass the decision and outstanding checks to the orchestrator.
Council does not authorise implementation, publication or ticket creation.

For cross-cutting work, pass the path evidence and gap owners to the
orchestrator for handoff.

- **Builders** get affected paths, dependencies and the scope of each fix.
- **QA** gets acceptance checks for changed paths, bypasses and exemptions.
- **Tribunal**, when convened, gets the evidence and gaps to test for missing
  paths or unsupported coverage claims.

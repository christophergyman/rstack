# Model routing

Use these starting preferences for rstack, Council, Tribunal and evaluation.
The user's model choices and budget take precedence. Check the live provider
catalogue, supported effort settings and available seats before dispatch.
An entry in a catalogue does not establish a paid entitlement.
If the host has no catalogue, use only capabilities it exposes. For an
unavailable default, prefer a comparable authorised model within budget.
Disclose substitutions. Preserve explicit model choices and required
reviewer independence.

| Job | Preferred model | When to change |
| --- | --- | --- |
| Orchestrator and OpenAI Council seat | GPT-6.3 Astra High | Reuse the lead for its own seat when it matches. |
| Claude Council seat | Claude Fable 5.2 High when included | Prefer Claude Opus 5.5 High if Fable would incur extra usage charges. |
| File lookup or source extraction | GPT-6 Luna Low or Claude Haiku 5.5 Medium | Use GPT-6.1 Terra Medium to reconcile conflicting sources. |
| Builder, investigation and QA | GPT-6.2 Sol Medium | Use Claude Sonnet 5.5 High for an independent implementation check. |
| Tribunal reviewer | Claude Sonnet 5.5 High or GPT-6.2 Sol Medium | Use both providers for high-risk changes. For routine changes, prefer a different provider from the builder when practical. |
| Tribunal chair | Claude Opus 5.5 High | For Codex-only work, use a fresh GPT-6.3 Astra High reviewer independent of the author. |

Treat the table as a starting point. Lower effort for mechanical tasks with
a deterministic check. Raise it one supported level for subtle correctness
risks or a difficult blocker when the budget permits. Preserve explicit
user settings and fixed evaluation conditions.

Set the model and effort explicitly when supported. For Codex workers,
set `serviceTier` to `default` when supported. Keep paid speed boosts
and overages off unless authorised. Do not silently replace a requested model. If unavailable, name
the gap and offer a supported option. Report the actual model when known.

If the user has only one provider and did not request a specific model,
use that provider's Council seat and disclose the missing perspective.
On Claude alone, use Opus for the lead and Sonnet for building and QA.
The active thread keeps its actual model. Routing preferences do not switch it.

## Delegation

The lead sets concurrency across all roles. Manage cost through model choice,
reasoning effort and service tier. Respect the user's budget and runtime capacity.

The invoking conversation leads standalone skills. Follow the host's
delegation rules and [parallel execution guide](swarm.md). If delegation
is unavailable, do authorised work directly and disclose missing independent
checks. Never simulate a vote.

Resume the original builder for fixes when supported. Otherwise pass the
brief, current revision, constraints and failure evidence to a replacement.
Use fresh participants for independent reviews, rechecks and blind trials.

## Brief each worker

Resolve the [worker instructions](worker.md) relative to this file.
Start each brief with a path the worker can read and ask them to read it
first. If the worker has a separate filesystem, include the contents directly.
Supply only the relevant context.

```text
Goal, role and owner
Starting revision, relevant paths and prior evidence
Allowed actions, owned files, exclusions and dependencies
Acceptance check and required evidence
Budget and stop condition
```

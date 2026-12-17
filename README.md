# rstack

Copy the five folders inside [skills](skills/) into the skills directory your
agent reads. Keep them together so relative links work. If a skill with the
same name already exists, compare the copies before replacing it.

If your agent isolates each imported skill, keep the full folder in a shared
location the agent can read. For direct Markdown use, start with the
[orchestrator](skills/rstack/SKILL.md) and keep the folder structure intact.

| Skill | Use it to |
| --- | --- |
| [rstack](skills/rstack/SKILL.md) | Plan, delegate, integrate and verify work. |
| [rstack-council](skills/rstack-council/SKILL.md) | Compare designs and trace effects across components. |
| [rstack-tribunal](skills/rstack-tribunal/SKILL.md) | Review a change independently and report a verdict. |
| [rstack-eval](skills/rstack-eval/SKILL.md) | Compare agent runs against a baseline. |
| [ponytail](skills/ponytail/SKILL.md) | Find the smallest complete change. |

## Try it

> Use rstack to trace where this project validates file imports. Identify
> every entry point, the checks it runs and any gaps. Report only.

The [model routing table](skills/rstack/references/model-routing.md) lists
preferred models. Your agent controls model access, permissions and delegation.
If delegation is unavailable, the lead can work directly and must disclose
missing independent checks. A complete high-risk Tribunal review requires
both Claude and OpenAI Codex reviewers and an independent chair.

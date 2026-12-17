<div align="center">

```text
██████╗ ███████╗████████╗ █████╗  ██████╗██╗  ██╗
██╔══██╗██╔════╝╚══██╔══╝██╔══██╗██╔════╝██║ ██╔╝
██████╔╝███████╗   ██║   ███████║██║     █████╔╝
██╔══██╗╚════██║   ██║   ██╔══██║██║     ██╔═██╗
██║  ██║███████║   ██║   ██║  ██║╚██████╗██║  ██╗
╚═╝  ╚═╝╚══════╝   ╚═╝   ╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝
```

**Five portable Agent Skills for human-led, multi-agent software work.**

[![License: MIT](https://img.shields.io/github/license/christophergyman/rstack.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-blue)](https://agentskills.io)

</div>

rstack helps a human lead multiple agents through planning, design,
independent review and evaluation. Each skill is a plain Markdown folder using
the open [SKILL.md](https://agentskills.io) format, so it works with any
harness that loads skills. rstack does not install models or grant tool
permissions. If your harness isolates each imported skill, keep all five
folders together in a shared location it can read.

## Quickstart

Install all five skills into the current project (Node.js 22.20+):

```sh
npx skills add christophergyman/rstack
```

Use `--list` to preview, `-g` for global and `-a` to target specific agents:

```sh
npx skills add christophergyman/rstack --list
npx skills add christophergyman/rstack -g
npx skills add christophergyman/rstack -a claude-code
```

### Manual install

Without Node, clone the repo and copy all five folders. Keep them together
so relative links resolve.

```sh
git clone https://github.com/christophergyman/rstack.git /tmp/rstack
mkdir -p .agents/skills
cp -R /tmp/rstack/skills/rstack /tmp/rstack/skills/rstack-council \
  /tmp/rstack/skills/rstack-tribunal /tmp/rstack/skills/rstack-eval \
  /tmp/rstack/skills/ponytail .agents/skills/
```

This path is for Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot and
other cross-agent harnesses. For a global install use `~/.agents/skills/`.
For Claude Code use `.claude/skills/` (project) or `~/.claude/skills/`
(global) instead.

If symlinks cause problems, pass `--copy` to the installer or copy the
folders directly (for example on Windows).

## Skills

| Skill | Use it to | Notes |
| --- | --- | --- |
| [rstack](skills/rstack/SKILL.md) | Plan, delegate, integrate and verify work. | Orchestrator. |
| [rstack-council](skills/rstack-council/SKILL.md) | Compare designs and trace effects across components. | Design mode. |
| [rstack-tribunal](skills/rstack-tribunal/SKILL.md) | Review a change independently and report a verdict. | Read-only review. |
| [rstack-eval](skills/rstack-eval/SKILL.md) | Compare agent runs against a baseline. | Evidence over claims. |
| [ponytail](skills/ponytail/SKILL.md) | Find the smallest complete change. | Bundled. |

## What your harness needs

- Any harness that reads `SKILL.md` works when the five folders stay
  together.
- Best results need subagents or delegation and two independent model
  providers.
- Without delegation, the lead works directly and discloses missing
  independent checks.
- With one provider, missing perspectives are disclosed.
- A complete high-risk Tribunal review requires independent Claude and
  OpenAI Codex reviewers and an independent chair. Otherwise the verdict is
  **Review incomplete**.
- Model routing is a preference, not a requirement. See the
  [model routing table](skills/rstack/references/model-routing.md).

## Try it

> Use rstack to trace where this project validates file imports. Identify
> every entry point, the checks it runs and any gaps. Report only.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for
guidelines, and [SECURITY.md](SECURITY.md) for reporting security issues.

## Credits

Ponytail is bundled and adapted from
[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail). Its
license is in [skills/ponytail/LICENSE](skills/ponytail/LICENSE).

## License

MIT. See [LICENSE](LICENSE).

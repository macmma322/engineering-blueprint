# Engineering blueprint: a portable CLAUDE.md

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**English** · [Български](#на-български)

The working rules I give AI coding agents (Claude Code, Codex and similar) in
every repository: engineering principles, an evidence hierarchy, a workflow
scaled to risk, agent coordination, Git, testing, security, documentation and
closeout rules. Project specifics are `<PLACEHOLDER>`s you fill in.

Shared for learning and development use by
[Nikolay Georgiev](https://nikolay-georgiev.dev/open-source). Read it online
at <https://nikolay-georgiev.dev/open-source/blueprint>.

## Quick start

```bash
# In a new project (does not overwrite an existing CLAUDE.md)
[ -e CLAUDE.md ] || curl -fsSL https://raw.githubusercontent.com/macmma322/engineering-blueprint/main/CLAUDE.md -o CLAUDE.md
```

```powershell
# Windows PowerShell
if (-not (Test-Path CLAUDE.md)) { Invoke-WebRequest https://raw.githubusercontent.com/macmma322/engineering-blueprint/main/CLAUDE.md -OutFile CLAUDE.md }
```

Then fill in section 0 and delete what does not apply. Already have a
`CLAUDE.md`? Import the blueprint next to it instead: see the setup guide.

## Documentation

|                      | English                                                                  | Български                                |
| -------------------- | ------------------------------------------------------------------------ | ---------------------------------------- |
| Setup guide          | [SETUP.md](SETUP.md)                                                     | [SETUP.bg.md](SETUP.bg.md)               |
| The rules            | [CLAUDE.md](CLAUDE.md)                                                   | English only (agents read it as written) |
| Optional profiles    | [PROFILES.md](PROFILES.md)                                               |                                          |
| Lifecycle workflows  | [WORKFLOWS.md](WORKFLOWS.md)                                             |                                          |
| Provider adapters    | [AGENTS.example.md](AGENTS.example.md), [GEMINI.example.md](GEMINI.example.md) |                                    |
| Capability catalogue | [CAPABILITIES.md](CAPABILITIES.md)                                       | [CAPABILITIES.bg.md](CAPABILITIES.bg.md) |
| Skill manager guide  | [MANAGERS.md](MANAGERS.md)                                               |                                          |
| Manifest example     | [MANIFEST.example.json](MANIFEST.example.json)                           |                                          |
| Example project file | [examples/CLAUDE.project-example.md](examples/CLAUDE.project-example.md) |                                          |
| Release history      | [CHANGELOG.md](CHANGELOG.md)                                             |                                          |

The guide covers prerequisites, new and existing projects, personal
(user-level) setup, checking that it loaded, customising, updating and
troubleshooting, on Windows, macOS and Linux.

## Scope and boundaries

This repository keeps five layers deliberately distinct:

- **Public reusable engineering guidance:** `CLAUDE.md`, `PROFILES.md`,
  `WORKFLOWS.md`, `SETUP.md`, and `SETUP.bg.md` are plain Markdown instructions
  for coding agents and engineers.
- **Native provider configuration:** `AGENTS.example.md` and `GEMINI.example.md`
  are thin example entrypoints. Native permissions, sandboxes, model access,
  and agent definitions remain configured in each provider's own CLI.
- **Optional external capabilities:** `CAPABILITIES.md`, `CAPABILITIES.bg.md`,
  `MANAGERS.md`, and `MANIFEST.example.json` document reviewed starting points,
  commit-pinned Vercel Skills (`1.9.1`) and Skillfish (`1.0.39`) workflows, and
  unpinned convenience boundaries. Nothing is installed automatically.
- **Verified automation:** `scripts/validate_blueprint.py` and CI check manifest
  JSON syntax, local Markdown links, license presence, and secret/path hygiene.
  Guidance files themselves do not enforce permissions or verify code.
- **Private workstation recovery:** machine-specific inventories, recovery
  scripts, and private configurations live outside this public repository and
  are never published here.

**What it is not:** it does not install Claude Code, Codex, or Gemini CLI,
grant access to models or subscriptions, enforce permissions, or provide an
automated multi-agent orchestrator.

## Contributing

Issues and pull requests are welcome. Small, focused changes with a reason are
the easiest to accept; open an issue before a large rewrite.

## License

[MIT](LICENSE) © 2026 Nikolay Georgiev. Use, copy, modify and redistribute
it, commercially or not, as long as the copyright and license notice stay
with it.

---

## На български

Правилата, които давам на AI агентите за програмиране (Claude Code, Codex и
подобни) във всяко хранилище: инженерни принципи, йерархия на
доказателствата, работен процес според риска, координация на агентите, Git,
тестване, сигурност, документация и отчет при приключване. Подробностите за
проекта са полета `<PLACEHOLDER>`, които попълвате.

- **Настройка:** [SETUP.bg.md](SETUP.bg.md), с примери за Windows, macOS и
  Linux.
- **Самите правила:** [CLAUDE.md](CLAUDE.md), на английски, защото агентите
  ги четат такива, каквито са написани.
- **Допълнителни профили:** [PROFILES.md](PROFILES.md),
  [WORKFLOWS.md](WORKFLOWS.md), [CAPABILITIES.bg.md](CAPABILITIES.bg.md) и
  [MANAGERS.md](MANAGERS.md). Те са по избор и служат като насоки, без да
  инсталират инструменти или да променят права.
- **Онлайн:** <https://nikolay-georgiev.dev/bg/open-source>
- **Лиценз:** [MIT](LICENSE).

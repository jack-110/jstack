# jstack

Plugin for Cursor and Codex. Cursor reads `.cursor-plugin/`. Codex reads `.codex-plugin/`. Both hosts use the same `skills/` directory: `flow-chart/`, `svg-diagram/`, `technical-writing/`, `scenario-doc/`, `socratic-tutor/`, `fix-merge-conflicts/`, `thermo-nuclear-code-quality-review/`, `thermo-nuclear-review/`, and `thermos/`. Add other component files under the directories below when you are ready. Names are lowercase kebab-case.

## Layout

```text
jstack/
├── .cursor-plugin/
│   └── plugin.json          # Cursor manifest. `name` is required.
├── .codex-plugin/
│   └── plugin.json          # Codex manifest. Points at ./skills/.
├── skills/
│   ├── flow-chart/
│   │   └── SKILL.md         # Flow chart skill
│   ├── svg-diagram/
│   │   ├── SKILL.md         # Hand-placed SVG diagrams
│   │   ├── tools/svg-lint/  # Zero-dependency linter
│   │   ├── assets/          # House-style example
│   │   └── gallery/         # Ten lint-clean examples
│   ├── technical-writing/
│   │   ├── SKILL.md         # Technical writing skill
│   │   └── agents/openai.yaml
│   ├── scenario-doc/
│   │   ├── SKILL.md         # Midend wiki process documentation
│   │   └── agents/openai.yaml
│   ├── socratic-tutor/
│   │   └── SKILL.md         # Socratic tutor skill
│   ├── fix-merge-conflicts/
│   │   └── SKILL.md         # Non-interactive merge conflict resolution
│   ├── thermo-nuclear-review/
│   │   ├── SKILL.md         # Correctness and security review
│   │   └── agents/openai.yaml
│   ├── thermos/
│   │   ├── SKILL.md         # Combined review orchestration
│   │   └── agents/openai.yaml
│   └── thermo-nuclear-code-quality-review/
│       ├── SKILL.md         # Strict maintainability review
│       └── agents/openai.yaml
├── agents/                 # Two Cursor review subagent prompts
└── README.md
```

With no `rules`, `skills`, `agents`, or `commands` paths in the manifest, Cursor discovers components from these default directories. A path you later set in the manifest replaces discovery for that component, so new files belong in the directory the manifest names.

## Manifest

`.cursor-plugin/plugin.json` identifies the plugin. `name` is the only required field. It is lowercase kebab-case, starts and ends with a letter or digit, and is the id used at install time.

| Field | Current value | Role |
| --- | --- | --- |
| `name` | `jstack` | Plugin id |
| `displayName` | `Jstack` | Label in Customize |
| `version` | `0.4.0` | Semantic version |
| `description` | Sequence diagrams, SVG diagrams, technical writing, scenario documentation, Socratic tutoring, merge conflict resolution, and Thermos correctness, security, and code quality reviews. | One-line summary |
| `author.name` | `jack-110` | Author |
| `repository` | this repo | Source URL |
| `keywords` | `cursor`, `plugin` | Discovery tags |

Optional later: `logo` (a relative path such as `assets/logo.svg`), `hooks` (`hooks/hooks.json`), `mcpServers` (`mcp.json` at the plugin root), and `variables` (names only; secret values are set in the dashboard under Plugins → Configure).

## Components

### Rules — `rules/*.mdc`

Always-on or file-scoped guidance. Frontmatter:

| Field | Type | Role |
| --- | --- | --- |
| `description` | string | Shown in the rule picker |
| `alwaysApply` | boolean | `true` injects the rule into every session. `false` keeps it available on request. |
| `globs` | string or array | File patterns. Used when `alwaysApply` is `false`. |

```markdown
---
description: Short description shown in the rule picker
alwaysApply: true
---

Rule body.
```

Rules do not have a `name` field. The filename is the rule id. Set `alwaysApply` to `false` and add `globs` when the rule should apply only to matching files.

### Skills — `skills/<name>/SKILL.md`

A workflow the agent can run. The directory name and the `name` field match. Frontmatter:

| Field | Role |
| --- | --- |
| `name` | Lowercase kebab-case, max 64 characters |
| `description` | What the skill does and when to use it. Written in third person. This is how the agent decides to apply the skill. |

```markdown
---
name: example-skill
description: What this skill does and when the agent should use it.
---

# Example skill

Steps go here.
```

Extra reference belongs in a sibling file such as `reference.md`, linked from `SKILL.md`, one level deep. Add `disable-model-invocation: true` when the skill should run only if named explicitly.

### Agents — `agents/*.md`

A subagent prompt. Frontmatter:

| Field | Role |
| --- | --- |
| `name` | Lowercase kebab-case id a parent agent passes when spawning it |
| `description` | When the parent should spawn this agent |

```markdown
---
name: example-agent
description: What this agent does and when a parent agent should spawn it.
---

# Example agent

Prompt goes here.
```

### Commands — `commands/*.md`

A slash command. The `name` field is the command, so `example-command` is invoked as `/example-command`. Frontmatter:

| Field | Role |
| --- | --- |
| `name` | Lowercase kebab-case command id |
| `description` | Shown when picking the command |

```markdown
---
name: example-command
description: What /example-command does.
---

# Example command

Steps go here.
```

## Add a component

1. Create the file at the path in the layout above.
2. For a skill, name the directory with the kebab-case id.
3. Set `name` (skills, agents, commands) to that same id.
4. Write `description` and the body.

## Load it locally

Cursor reads unpacked plugins from `~/.cursor/plugins/local`. A marketplace plugin with the same `name` takes precedence over this copy.

```bash
mkdir -p ~/.cursor/plugins/local/jstack
rsync -a --delete --exclude .git ./ ~/.cursor/plugins/local/jstack/
```

Reload the window, then open Customize. Components appear there after you add their files. On Enterprise, local imports also require Allow Local Plugin Imports under Dashboard → Settings → Security & Identity → Marketplace and Plugins.

Publish from a public git repository at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish) when the plugin has real behavior. For several plugins in one repo, add `.cursor-plugin/marketplace.json` at the repository root and move this plugin into its own directory.

## Load it in Codex

`.codex-plugin/plugin.json` is the Codex manifest. It points `skills` at `./skills/`, so Codex loads the same nine skills Cursor does. `technical-writing` stays explicit-only: Cursor reads `disable-model-invocation` in `SKILL.md`, and Codex reads `policy.allow_implicit_invocation: false` in `skills/technical-writing/agents/openai.yaml`. Invoke it as `$technical-writing`. Scenario Doc also requires explicit invocation. Use `$scenario-doc` when documenting a process in the midend wiki.

Install it into the user Codex home, not this repo. The copy is what Codex loads when you open another directory. From the repo root:

```bash
mkdir -p ~/.codex/local-marketplaces/personal/plugins
rsync -a --delete --exclude .git ./ ~/.codex/local-marketplaces/personal/plugins/jstack/
codex plugin marketplace add ~/.codex/local-marketplaces/personal
codex plugin add jstack@personal
```

The marketplace catalog for that install lives at `~/.codex/local-marketplaces/personal/.agents/plugins/marketplace.json`. After you change a skill here, run the `rsync` again and restart Codex. In any thread, ask for a sequence diagram, an SVG figure, or a tutoring session, or invoke a skill by name: `$flow-chart`, `$svg-diagram`, `$technical-writing`, `$socratic-tutor`, `$fix-merge-conflicts`.

## Merge conflicts

`$fix-merge-conflicts` resolves unresolved merge conflicts without an interactive mergetool. It keeps the edits small, prefers both sides when that still compiles, regenerates lockfiles with the package manager, runs compile, lint, and the relevant tests, then stages the resolved files. It does not push or tag.

Ask for it when a branch still has conflict markers, or invoke `$fix-merge-conflicts`.

### Upstream attribution

Vendored from [`cursor/plugins` cursor-team-kit](https://github.com/cursor/plugins/tree/ee0b0d82edfc0b352f78943a4703b7866d0f98e6/cursor-team-kit/skills/fix-merge-conflicts) at commit [`ee0b0d82edfc0b352f78943a4703b7866d0f98e6`](https://github.com/cursor/plugins/tree/ee0b0d82edfc0b352f78943a4703b7866d0f98e6/cursor-team-kit/skills/fix-merge-conflicts), copyright (c) 2026 Cursor, under the MIT license. The license notice is the same one recorded under Thermos upstream attribution.

## SVG diagrams

`$svg-diagram` draws architecture, flowchart, sequence, data-flow, and lifecycle figures as hand-placed SVG, in one linted house style. Invoke it by name, or ask for an SVG diagram. Mermaid sequence diagrams stay on `$flow-chart`.

The linter has no dependencies. From the repo root:

```bash
node skills/svg-diagram/tools/svg-lint/bin/svg-lint.mjs diagram.svg
```

`0 errors, 0 warnings` is the only pass. Gallery and house-style examples live under `skills/svg-diagram/`.

### Upstream attribution

Vendored from [`bybit-exchange/svg-diagram`](https://github.com/bybit-exchange/svg-diagram) at commit [`c30c9e3bc9a70f2b77b60c7ea27157de3a88d81a`](https://github.com/bybit-exchange/svg-diagram/tree/c30c9e3bc9a70f2b77b60c7ea27157de3a88d81a), copyright (c) 2026 bybit-exchange, under the MIT license. The license notice ships in `skills/svg-diagram/LICENSE`. The `lint:svg:all` script lists `assets/` and `gallery/` directly so it still checks this copy when the skill is not the git root.

## Strict code quality review

Invoke `$thermo-nuclear-code-quality-review` for a deep maintainability review of abstractions, large files, and complex branching. This skill runs only when explicitly requested in both Cursor and Codex.

## Thermos branch reviews

The [Thermos plugin from Cursor](https://github.com/cursor/plugins/tree/main/thermos) is integrated into jstack; no separate Thermos installation is needed.

| Invocation | Review |
| --- | --- |
| `$thermos` | Combined correctness/security and maintainability review |
| `$thermo-nuclear-review` | Bugs, breaking changes, security, developer experience, and feature-gate leaks |
| `$thermo-nuclear-code-quality-review` | Structure, abstractions, branching complexity, and file growth |

All three preserve upstream's explicit-only invocation in Cursor and Codex. For example: “Use $thermos to review this branch against origin/main” or “Use $thermos to review my uncommitted changes.” The workflow resolves the requested base instead of assuming every repository uses `main`.

Cursor discovers the two review prompts in `agents/`. Codex loads the shared skills and passes the prompts to its available subagent tool. When subagents are unavailable, Thermos performs both reviews sequentially and reports that limitation. Reviews return findings; they do not change code or publish review comments unless requested.

### Upstream attribution

Adapted from `cursor/plugins/thermos` at commit [`b7b93c36be9bcc36a74db438e0fd385d660bc559`](https://github.com/cursor/plugins/tree/b7b93c36be9bcc36a74db438e0fd385d660bc559/thermos), copyright (c) 2026 Cursor, under the MIT license. The existing code-quality rubric is retained; jstack adds host-compatible orchestration, scope handling, and Codex invocation policies. Upstream branding and plugin manifests are not bundled because these components run under jstack.

<details>
<summary>Thermos upstream license notice</summary>

```text
MIT License

Copyright (c) 2026 Cursor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

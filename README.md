# coding-rules

Coding rules for AI coding agents, written once as plain, tool-agnostic Markdown. Your agent installs them by following [`INSTALL.md`](INSTALL.md); this repository contains no tool-specific files.

## Layout

```
rules/              the rules: plain Markdown, no frontmatter, no tool syntax
checklists/
  review.md         the definition of done, checked before work is handed off
procedures/
  pr-review.md      the PR review process: opt-in, and run only when you ask for it by name
docs/
  tooling.md        linters, type checkers, CI and hooks that enforce the checkable rules
INSTALL.md          instructions for the installing agent: scope table, install, tooling setup, update, check, uninstall
CHANGELOG.md        releases, each with the action an update needs
```

## Installing

Ask your coding agent:

> Install the coding rules from https://github.com/erkmene/coding-rules. Follow its INSTALL.md.

The agent asks you a few questions before it changes anything:

- **Mode:**
  - **Personal:** one clone (default `~/coding-rules`), wired into your agent tools' user-level configuration. It serves all your projects on that machine, and updating the clone updates all of them. It does not reach teammates, CI or cloud sessions.
  - **Project:** a copy in `.coding-rules/` inside the project (or a folder you name), committed with it, so the rules work for everyone who clones the project, including cloud sessions. Each project is updated separately.
- **Tools:** which agent tools to wire.
- **i18n:** whether the project translates its user-facing text, which enables the i18n rules.
- **Friction log:** whether agents note, when it happens, where a rule or an install step was wrong, unclear, in conflict with the project or not followed, in `feedback.md` in the rules folder. Check reports the entries and offers to draft a feedback note for the rules' owner, which you review and send yourself.
- **PR review process:** whether to add `/pr-review`, a command that takes pull requests through rounds of review and fixes (see [The PR review process](#the-pr-review-process)). The agent recommends yes.
- **Tooling:** whether to look at the project's linter, formatter, type checker and tests, propose what's missing, and wire agent hooks that format and lint each file the agent edits. The tools belong to the project; only the hooks are tracked by the install.
- **Version:** the latest release or `main`.

The agent wires each rule with its own tool's native mechanism: always-on rules, path-scoped rules, on-demand skills, a reviewer subagent where the tool has one, and for the PR review process a command that only you can start. Where a mechanism is missing, it falls back to instructions in a marked block of the tool's instructions file (such as `AGENTS.md`). Wiring files only reference the rule files and never contain rule text, so they cannot drift from this repository. The agent records what it installed in `manifest.json` in the rules folder.

## Updating and removing

> Update the coding rules. Follow the INSTALL.md in the coding-rules folder.

The agent:
1. reads the manifest;
2. reads every changelog entry since your installed version;
3. fetches the new version and does any manual steps the changelog lists;
4. re-wires whatever changed, asking before it overwrites anything you edited;
5. runs the check below;
6. tells you what changed in how it should work.

> Check the coding rules. Follow the INSTALL.md in the coding-rules folder.

The check looks for install decisions that later changes made wrong: a `CLAUDE.md` that hides `AGENTS.md`, an agent tool that isn't wired yet, a project that started translating, links that don't survive a checkout, hooks that call tools the project no longer uses. It also asks about opt-ins added since the install, and reports the friction log's entries.

> Set up the coding-rules tooling for this project.

Runs the tooling step on its own, for example in a project you started after a personal install. Adding a linter, formatter or test runner in any other way also leads the agent to offer the hooks.

To remove the rules, ask the agent to uninstall them; it removes exactly what the manifest lists.

## The rules

| File | Covers | Loads |
|------|--------|-------|
| `rules/universal.md` | Code as a story, abstraction discipline, naming, function design, errors, logging, docs, scope of work | always |
| `rules/architecture.md` | Dependency direction, feature boundaries, functional core, adapters, configuration | always |
| `rules/security.md` | Secrets, sensitive data, authorization, fail closed, least privilege, password storage | always |
| `rules/git.md` | Commits, branches, pull requests | when doing version-control work |
| `rules/api-design.md` | HTTP APIs: compatibility, versioning, errors, pagination, idempotency | for API work or API files |
| `rules/data.md` | Schema compatibility, migrations, transactions, queries | for schema and query work or data files |
| `rules/i18n.md` | Translated user-facing text | opt-in |
| `rules/friction-log.md` | Noting friction with the rules in a log for their owner | opt-in |
| `procedures/pr-review.md` | Taking pull requests through review rounds, fixes and a verdict | opt-in, and only when asked for by name |
| `rules/javascript.md` | JavaScript (and TypeScript) | JS/TS files |
| `rules/typescript.md` | TypeScript, on top of JavaScript | TS files |
| `rules/python.md` | Python | Python files |
| `rules/new-project-python.md` | Python packaging choices | when setting up a Python project |
| `rules/tooling.md` | Proposing a linter, formatter, type checker and tests; wiring agent hooks | when adding or changing them |
| `rules/react.md` | React components and hooks | React files |
| `rules/svelte.md` | Svelte 5 runes, state and snippets | Svelte files |
| `rules/testing.md` | Testing in any language | test files |
| `rules/testing-js.md` | JS/TS tests | JS/TS test files |
| `rules/testing-python.md` | Python tests | Python test files |
| `checklists/review.md` | Definition of done | before handing work off |

The exact paths and activity descriptions live only in the scope table in `INSTALL.md`.

Precedence: the project's own established conventions win over these rules. Among the rules, the more specific one wins: universal, then language, then framework, then testing.

## The PR review process

The one piece that acts instead of constraining. If you opt in, you get a command:

- `/pr-review` coordinates: it takes through the review every pull request you opened that is open at that moment, lists the other authors', relays each final report and gives its own verdict on whether the pull request is ready to merge. For pull requests opened later, ask again.
- `/pr-review <number>` reviews one pull request. On a pull request someone else opened it stops and tells you so, and reviews it only if you then ask for that.

A review is two rounds of the agent's own reviewers (the coding rules, and correctness), then, on GitHub with Copilot review, one Copilot round and a second only if the first left an inline comment and its fixes were pushed. After each round the agent checks the findings, fixes the ones that hold, runs the project's CI checks and pushes to the pull request's branch, without force-pushing or rebasing. It replies to the comments those rounds leave, listing in its report any it can't reply to, resolves a thread only when it holds nothing but the comment and that reply, leaves every other thread open for you, and never merges unless you say so.

If a `pr-review` command of your own is already there, the agent asks: rename yours, give the new one another name, or go without a command and ask in words.

Because it pushes commits and may start sessions, it runs only when you ask for it by name: with the command, or in words as "run the PR review process", which is also how to ask in a tool that has no command. Asking an agent to "take a look at my PR" still gets the `coding-rules-reviewer` subagent or the checklist. What a tool or host lacks (a session per pull request, Copilot review) the procedure replaces with something simpler, and the report says so. In the Claude Code desktop app, where you allow it, each review session is tied to its pull request, is woken by its CI failures, conflicts and review comments, and archives itself once the pull request merges or closes.

## Models

The rules were written for, and checked against, current frontier coding agents from the **Claude** (Anthropic) and **GPT** (OpenAI) families. They assume an agent that:
- already follows mainstream good practice without being told;
- reads files it is pointed to;
- follows multi-step written procedures such as `INSTALL.md`.

With smaller or older models, the rules listed below may need to be added back as project rules.

## Deliberately omitted

To keep every line in an agent's context worth its cost, two kinds of rules were removed in October 2026.

**Things current Claude and GPT models already do by default**, including:
- naming functions as verbs, values as nouns and booleans as predicates; no Hungarian notation;
- guard clauses and early returns;
- failing fast on programmer errors and handling expected runtime failures;
- choosing log levels;
- keeping comments current;
- storing timestamps in UTC and not doing arithmetic on local wall-clock time;
- not storing money as binary floating point;
- locale-aware formatting;
- performance basics: measure first, avoid N+1 queries, pick the right data structure;
- parameterized queries and safe path handling; no user data in `eval` or shell strings; secure randomness for security;
- taking configuration from the environment;
- HTTP method and status-code semantics; plural resource names;
- wrapping multi-write operations in a transaction;
- imperative commit subjects;
- the Rules of React;
- standard pytest and Testing Library practice.

**Things a tool can enforce**, including:
- formatting and style;
- `===`, `const`, template literals and destructuring;
- floating promises;
- `any` and non-null assertions;
- `import type`;
- unused and commented-out code;
- `console.log` and `print`;
- empty `catch` blocks;
- size and complexity limits;
- most Python idioms;
- accessibility basics;
- lockfiles and dependency audits;
- force-push protection;
- commit message format;
- immutable migrations.

[`docs/tooling.md`](docs/tooling.md) lists the tool and setting for each one.

## Changing the rules

1. Edit or add the file in `rules/` (or `checklists/`, or `procedures/`): plain Markdown, no frontmatter, no tool-specific syntax. The one exception: a procedure keeps what depends on a tool or host, its commands and tool names included, in a section of its own, with what to do without it.
2. For a new rule or a scope change, update the scope table in `INSTALL.md`; nowhere else defines scope. When Install gains a decision, add it to the decisions table under Check, with a Check step if a later change can make it wrong.
3. In `CHANGELOG.md`, add the change under the version the branch will release, `## X.Y.Z (YYYY-MM-DD)`, with its **Action**. Pick the version by the rules at the top of the changelog. If the branch already has that heading, add to it, and raise the version if a later change needs a bigger bump.
4. Before merging, set the heading's date to the merge date. After merging, tag the merge commit `vX.Y.Z` and publish a release whose notes are that changelog entry.

# Installing coding-rules

These instructions are for a coding agent. A person starts an install, update or removal by asking their agent, for example:

> Install the coding rules from https://github.com/erkmene/coding-rules. Follow its INSTALL.md.

Read this whole file before acting, then follow the section that matches the request: [Install](#install), [Set up tooling](#set-up-tooling), [Update](#update), [Check](#check), or [Uninstall](#uninstall). When the manifest's `optIn` has `friction-log`, or the user opts in to it during Install or Check, note friction with this file's own steps in the friction log, as `rules/friction-log.md` says.

## Terms

- **Source**: this repository, at one release tag (`vX.Y.Z`) or at a commit on a branch, usually `main`.
- **Rules folder**: the folder your tools read the rules from. In personal mode it is the user's clone of the source. In project mode it is a folder in the project root that the user confirms at install, `.coding-rules/` by default (installs before 2.1.0 used `coding-rules/`), holding a copy of `rules/`, `checklists/`, `docs/`, `procedures/` (from 2.4.0), `INSTALL.md` and `CHANGELOG.md`. The managed block names it. This file writes it as `<rules folder>`.
- **Wiring**: the files you create in a tool's own configuration so that each rule loads at the right time.
- **Instructions file**: the plain-text instructions file your tool reads at the start of every session, such as `AGENTS.md` or your tool's own equivalent. In personal mode, use the user-level instructions file. In project mode, use the file in the project root. By default, a `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the working directory or above it stops Claude Code from reading any `AGENTS.md` file, and one in a subdirectory stops that subdirectory's `AGENTS.md`. So never create a `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` anywhere in a project that has an `AGENTS.md`; write the block into the instructions file the project already uses, or create a root `AGENTS.md`.
- **Exclude file**: the repository's local ignore file, at the path `git rev-parse --git-path info/exclude` prints in the project root. It is usually `.git/info/exclude`, but not in a linked worktree or a submodule, where `.git` is a file.
- **Settings file**: the file where a tool declares its hooks, such as `.claude/settings.json`. It holds the user's own settings too; only the hook entries you add are yours.
- **Manifest**: `manifest.json` in the rules folder, which the managed block names. It records what was installed.
- **Friction log**: `feedback.md` in the rules folder, starting with the heading `# coding-rules friction log`, where agents note friction with the rules, when the user opted in to `rules/friction-log.md`. A `feedback.md` there without that heading is the user's own file, not the log: never write to it, collect it or delete it, and when the log needs creating, stop and ask the user to move it first. An existing log is not a sign of the opt-in: after the user turns logging off, the log stays to be collected, and nobody adds to it. Agents add entries to it, you among them while following this file. Beyond that, create it, collect it and remove entries only as Install, Check and Uninstall say. The source doesn't ship it, it is not in `files`, and Update never overwrites or deletes it.

## Hard rules

1. A wiring file contains activation metadata and a reference to its rule file, nothing else; a symlink to the rule file counts as a reference, and so, in path-scoped and on-demand wiring, does one sentence telling the agent to read the rule file and follow it (see [The rules and when they load](#the-rules-and-when-they-load)). The `pr-review` wiring takes that sentence too, and after it the placeholder for what the user typed, where the **on request** class calls for one. Never copy, summarise or paraphrase rule text into a wiring file or an instructions file. Copies drift from the source, and preventing that drift is the point of this repository.
2. Name every wiring file `coding-rules-<rule>`, using the extension your tool expects, e.g. `coding-rules-git.md`. When your tool needs one folder per item, name the folder that way. One exception: the wiring of the PR review process is named `pr-review`, or the other name the user chose when that one was taken, since its name is the command the user types.
3. Create, change or delete only:
   - the rules folder;
   - in project mode, a line for the rules folder in a formatter's or linter's ignore file, and that ignore file if it does not exist yet, recorded in the manifest's `toolIgnores`;
   - `coding-rules-*` files and folders, and the wiring of the PR review process under whichever name it has, that the manifest lists or that you are creating now;
   - the text between `<!-- coding-rules:begin -->` and `<!-- coding-rules:end -->` in an instructions file;
   - an instructions file or settings file that does not exist yet, and the parent directories that wiring or hook scripts need. Record them in the manifest;
   - hook entries you add to a settings file, and lines you add to the exclude file, all recorded in the manifest's `hooks`;
   - the friction log, and a feedback note at a path the user names when you draft one ([Check](#check) step 7, [Uninstall](#uninstall) step 5);
   - during [Set up tooling](#set-up-tooling), the project files the user agreed to add or change. They belong to the project from then on: don't list them in the manifest, and Uninstall leaves them.
   
   If anything else is in the way, stop and ask the user.
4. Use only mechanisms your tool documents. If you are not sure your tool supports a mechanism, check its documentation. If you still cannot confirm it, use the fallback for that class. Never guess at a configuration format.
5. Before you replace or delete a file whose hash (for a symlink, whose target) differs from the one in the manifest, the user has edited it. Show them the difference and ask what to do. The same goes for a hook entry that no longer matches the manifest.

## The rules and when they load

This table is the only place where rule scope is defined.

| Rule file | Class | Load when |
|---|---|---|
| `rules/universal.md` | always | every session |
| `rules/architecture.md` | always | every session |
| `rules/security.md` | always | every session |
| `rules/git.md` | activity | committing, writing commit messages, creating branches, opening or updating pull requests |
| `rules/api-design.md` | activity + paths | designing or changing HTTP endpoints, error responses, pagination or an OpenAPI contract; files matching `**/{routes,controllers,handlers}/**`, `**/openapi*.{yaml,yml,json}`, `**/*.{controller,route,router}.{ts,js}` |
| `rules/data.md` | activity + paths | designing a schema, writing a migration, writing queries; files matching `**/migrations/**`, `**/alembic/**`, `**/*.sql`, `**/schema.prisma`, `**/drizzle/**`, `**/{repositories,db}/**` |
| `rules/i18n.md` | opt-in, activity + paths | only if the user opts in; then when writing or changing user-facing text or translations, and for files matching `**/{locales,i18n,messages}/**` |
| `rules/friction-log.md` | opt-in, activity | only if the user opts in; then when a coding rule or an `INSTALL.md` step was wrong, unclear enough that you had to guess, in conflict with the project's conventions, or not followed on purpose |
| `procedures/pr-review.md` | opt-in, on request | only if the user opts in; then only when the user asks for it by name: `/pr-review`, or "run the PR review process". Never for any other mention of reviewing, which the **review** class covers |
| `rules/javascript.md` | paths | `**/*.{js,jsx,mjs,cjs,ts,tsx,mts,cts}`, `**/*.svelte` |
| `rules/typescript.md` | paths | `**/*.{ts,tsx,mts,cts}`, `**/*.svelte` |
| `rules/python.md` | paths | `**/*.py` |
| `rules/new-project-python.md` | activity | creating a Python project, or changing its packaging or dependency setup |
| `rules/tooling.md` | activity | adding or changing a linter, formatter, type checker or test runner, including when creating a project |
| `rules/react.md` | paths | `**/*.{jsx,tsx}`, `**/use[A-Z]*.{ts,js}`, `**/hooks/**/*.{ts,js}` |
| `rules/svelte.md` | paths | `**/*.svelte`, `**/*.svelte.{ts,js}` |
| `rules/testing.md` | activity + paths | writing or changing tests in any language; files matching any of `**/*.{test,spec}.{js,jsx,mjs,cjs,ts,tsx,mts,cts}`, `**/__tests__/**`, `**/test_*.py`, `**/*_test.py`, `**/{test,tests}/**/*.py`, `**/conftest.py`, `**/tests.py` |
| `rules/testing-js.md` | paths | `**/*.{test,spec}.{js,jsx,mjs,cjs,ts,tsx,mts,cts}`, `**/__tests__/**` |
| `rules/testing-python.md` | paths | `**/test_*.py`, `**/*_test.py`, `**/{test,tests}/**/*.py`, `**/conftest.py`, `**/tests.py` |
| `checklists/review.md` | review | before handing work off |

Keep the `testing.md` globs equal to the union of the `testing-js.md` and `testing-python.md` globs.

How to wire each class:

- **always**: use your tool's always-on mechanism. If that mechanism can include a file by reference, reference the rule file; otherwise, add a fallback line to the managed block: "Read `<path>` at the start of every task." A symlink to the rule file is a reference, not a copy, where your tool documents following symlinks. In Claude Code, a rule without `paths` in a rules folder loads at the start of every session:
  - project mode: link `.claude/rules/coding-rules-<rule>.md` to the rule file with a relative path, so the target stays inside the working directory. A link whose target is outside the session's working directory loads only after the user approves external imports.
  - personal mode: link `~/.claude/rules/coding-rules-<rule>.md` to the rule file in the clone. User-level links load without approval, except in Cowork sessions on the desktop, which skip a symlinked user rule that points outside the working directory. If the user works in Cowork, also add the fallback line.

  Where links don't survive a checkout (Git on Windows with `core.symlinks=false` writes them as plain files), use the fallback line.
- **paths**: use your tool's path-scoped rules with the globs above, referencing the rule file. If your tool cannot scope by path, add a fallback line: "When working on files matching `<globs>`, read `<path>`."
- **activity**: use your tool's on-demand mechanism (for example a skill, or a rule the agent pulls in by its description). Use the "Load when" text as the description and reference the rule file. If there is none, add a fallback line: "When `<activity>`, read `<path>`."
- **activity + paths**: wire the activity and the paths as two separate pieces of wiring: the on-demand mechanism without any path restriction, plus a path-scoped rule. Do not combine them into one item when your tool's path field restricts it to matching files only (in Claude Code, a skill with `paths` loads only for matching files and is no longer offered for the activity). Name the two pieces so they don't collide, e.g. `coding-rules-data` for the on-demand item and `coding-rules-data-paths` for the path-scoped rule.
- **opt-in**: wire this rule only if the user said yes, at Install or in Check, then wire it by its other classes.
- **on request**: this piece acts: it pushes commits to pull request branches, asks an outside reviewer for reviews and may start sessions. So it loads only when the user invokes it by name, never because the agent matched a description to the conversation.
  - Use a mechanism your tool documents as run by the user only: a command or workflow that only the user starts, or an on-demand item with a documented setting that turns the agent's own invocation off. Name it `pr-review`, so the command is `/pr-review` (or your tool's form of it), unless that name is taken (below), and let it take a PR number as its argument where the tool passes arguments. Reference the procedure file with the sentence form below. Where a tool hands over what the user typed only through a placeholder in the wiring's body, the placeholder goes in too, after the sentence; hard rule 1 allows that here, since without it `/pr-review 12` would arrive with no number and coordinate every open pull request.
  - In Claude Code, that is a skill of that name whose frontmatter has `name`, a `description` that says in a sentence what the command does, which is what the user sees in the tool's list of commands, `argument-hint: [PR number]` and `disable-model-invocation: true`, then the sentence. With that setting the description stays out of the agent's context, so there is nothing for it to match, and what the user types after the command reaches the agent as the arguments.
  - Never wire it with a mechanism the agent can load by itself, such as a skill without such a setting, or a rule pulled in by its description. If your tool documents no mechanism that can be kept to the user's own invocation, or you can't confirm one (hard rule 4), wire nothing for that tool: the line below is its wiring.
  - In every case, add the on-request line to the managed block (see below). It covers the request made in words, and the tools without a command.
  - **When the name is taken.** A `pr-review` skill, command or workflow that the manifest doesn't list, anywhere the tool would take that name from at the level the wiring goes, is the project's or the user's own. In Claude Code that is both `skills/` and the older `commands/` there, since a skill takes the name over from a command. It is theirs (hard rule 3): never delete, replace or rename it yourself. Show it to the user and let them choose:
    - they delete or rename theirs, and the wiring takes `pr-review` once it is gone;
    - the wiring takes another name, `coding-rules-pr-review` unless they give one, in every tool, so the command is the same wherever they type it. Check that name for a clash the same way;
    - no command in that tool: wire nothing there, and record `pr-review-command:<tool>` in `declined` with the kept command's path as its value. The other tools keep their command, and the on-request line still covers the request made in words.

    None of these is a no to the process: `pr-review` stays in `optIn`, and it goes into `declined` only when the user then says no to the process itself. Record the wiring's name in the manifest's `prReviewCommand`, and use that name wherever this file writes `/pr-review` to the user or into the managed block.
  - **The other level.** A user-level command can hide a project's own of the same name, as it does in Claude Code.
    - Personal mode: look in the project you are working in as well. Its own command of the wiring's name is a clash, with the same choices, since the user-level command would run in its place there. In every personal install, say before wiring that the command then runs this procedure in every project, in place of any project's own command of that name.
    - Project mode: a command of the wiring's name at the user's own level is one person's, and changes nothing in the project's wiring or manifest. Tell the user that it hides the project's command on their machine until they rename it, and that the request made in words still reaches this procedure.
- **review**: if your tool supports subagents, create one named `coding-rules-reviewer` with these instructions: read `<path to checklists/review.md>`, then review the current diff against the checklist and every rule that applies to the change: the **always** rules, rules whose globs match a changed file, and rules whose activity the change involves (opt-in rules only if installed). When `optIn` has `friction-log`, add: read `<path to rules/friction-log.md>`. Rewrite the subagent when that changes. Report findings without editing. In every case, add a review line to the managed block (see below).

In path-scoped and on-demand wiring, where neither a symlink nor an include your tool documents fits, the reference is one sentence telling the agent to read the rule file and follow it, such as "Read `<path>` and follow it." In Claude Code, a path-scoped rule takes the sentence, since a symlink to a rule file would carry no `paths` frontmatter. So `.claude/rules/coding-rules-python.md` holds `paths` frontmatter with the globs, then the sentence; a skill likewise holds `name` and `description` frontmatter, then the sentence.

Write references as paths your tool resolves:
- project mode: paths relative to the project root, e.g. `<rules folder>/rules/git.md`, which is `.coding-rules/rules/git.md` in the default folder;
- personal mode: absolute paths into the clone.

## The managed block

Put this block in each instructions file you wire. Keep only the line for the current mode, without its `<project mode:>` or `<personal mode:>` label. Fill in the remaining angle-bracket parts, and keep everything else exactly as written:

```markdown
<!-- coding-rules:begin -->
## Coding rules

<project mode:> This project follows the coding rules in `<rules folder>` (`<version>`, project install). The project's own established conventions win over these rules.
<personal mode:> Follow the coding rules in `<rules folder>` (`<version>`, personal install) in every project. Each project's own established conventions win over these rules.

<one fallback line per rule that some tool reading this file could not wire natively, or nothing>

<the `fallbackLine` of each entry in `hooks` for this instructions file, or nothing>

<if `optIn` has `pr-review`, the on-request line, or nothing:> Only when the user asks for the PR review process by name (`/<command name>`, or "run the PR review process"), read `<path to procedures/pr-review.md>` and follow it. Any other request to review is not that request.

Before handing work off, run the `coding-rules-reviewer` subagent if your tool has it; otherwise go through `<path to checklists/review.md>`.
<!-- coding-rules:end -->
```

Several tools may read the same instructions file (for example `AGENTS.md`). Include a fallback line if any tool reading the file needs it, and start each fallback line with "Unless your tool already loads it:", so a tool that wired the rule natively doesn't load it twice. The on-request line is not a fallback line: it goes in as written, without its label or that opening, whenever `optIn` has `pr-review`. Its `<command name>` is the manifest's `prReviewCommand`; where a tool reading the file lacks the command, because it has no such mechanism or the user kept a command of their own there, write the parenthesis as `("run the PR review process")`, so the line never points that tool's user at the wrong command.

If the instructions file does not exist, create it with only the block. If it already has a block, replace the block and leave the rest of the file alone.

## The manifest

`manifest.json` in the rules folder, with these fields. Write every path in it as an absolute path in personal mode, and relative to the project root in project mode.

- `source`: the repository URL.
- `version`: the release tag, or the branch: `main`, or a branch the user is trying before its release.
- `commit`: the full commit hash that was installed.
- `installedAt`: the date of the last install or update, as `YYYY-MM-DD`.
- `mode`: `personal` or `project`.
- `optIn`: the opt-in rules that were installed, e.g. `["i18n", "friction-log", "pr-review"]`.
- `declined`: what the user said no to, so Check doesn't ask again: an object with one key per question, and as its value what you knew when they said no. Keys:
  - an opt-in rule (`i18n`, `friction-log`, `pr-review`), and in personal mode `i18n:<project root>` for a no given in one project;
  - `pr-review-command:<tool>` for a tool where the user kept a command of their own under the wiring's name and wanted no other;
  - `tool:<name>` for a tool they chose not to wire;
  - `fallback-lines` and `shadow:<path>` for the offers they turned down;
  - `cowork`, only when the user asks not to be asked about Cowork again;
  - `hooks:<project root>` for agent hooks they turned down in that project;
  - `tool-ignores:<tool>` for a formatter or linter they chose to let check the rules folder;
  - `lint-levels:<project root>` for lint rules they chose to keep as errors in that project.

  For example `{"i18n": "no locale files", "tool:Cursor": ".cursor/ found"}`. When the user later says yes, or asks for the thing themselves, remove the key; for an opt-in rule, remove every key for it.
- `tools`: the agent tools you wired, by the names the user would recognise, e.g. `["Claude Code", "Cursor"]`.
- `alwaysWiring`: an object mapping each tool in `tools` to how its **always** rules are wired: `link` (a symlink to the rule file), `reference` (the tool includes the file by reference) or `fallback` (a line in the managed block).
- `prReviewCommand`: the name the PR review process is wired under: `pr-review`, or the other name the user chose when that one was taken; `null` when `optIn` lacks `pr-review`.
- `cowork`: in personal mode, whether the user said they work in Cowork; `null` in project mode.
- `hooks`: an array with one object per hook entry or tooling fallback line you added (empty if none), each with:
  - `project`: the project root;
  - `tool`: the tool, as named in `tools`;
  - `settingsFile`: the settings file the entry is in, or `null` for a fallback line;
  - `event`: the hook event the entry is under, such as `PostToolUse`, or `null` for a fallback line;
  - `entry`: the entry exactly as you wrote it, or `null` for a fallback line;
  - `instructionsFile` and `fallbackLine`: for a tool without documented hooks, the instructions file and the line you added to its managed block; otherwise `null`;
  - `exclude`: the lines you added to the exclude file for it (empty if none);
  - `createdSettingsFile`: `true` if you created the settings file for this entry.

  Hook scripts go in `files` with their hashes.
- `toolIgnores`: in project mode, one object per line you added to a formatter's or linter's ignore file (empty if none, and in personal mode), each with `file`, the ignore file; `line`, the line exactly as you wrote it; and `createdFile`, `true` if you created the file.
- `directories`: every directory you created, deepest first, e.g. `[".claude/skills/coding-rules-git", ".claude/skills"]` in project mode. Do not list a directory that already existed.
- `files`: an object mapping the path of every file you created or manage to its SHA-256 hash, except settings files, which `hooks` tracks, ignore files, which `toolIgnores` tracks even when you created them, since only your line in them is yours, and the friction log, which agents change. Include:
  - wiring files. For a symlink, record its target exactly as `readlink` prints it, instead of a hash; unlike the keys, a relative target is relative to the link's folder;
  - instructions files you created (record `null` for an instructions file that already existed, or that holds more than the block when you write the manifest, such as content the project's own work added in the same session, since only its block is yours);
  - hook scripts;
  - in project mode, each copied file: rules, checklists, docs, procedures, `INSTALL.md` and `CHANGELOG.md`.

## Install

1. **Ask the user**, in one message:
   - **Mode.** Personal: one clone serves all their projects on this machine, it is wired into their tools' user-level configuration, and updating it updates every project at once. Project: a copy is committed into this project, so it works for everyone who clones the project and in cloud or CI sessions, and each project is updated on its own. Recommend personal for someone working alone on one machine, and project for shared repositories or cloud sessions.
   - **Tools.** Which agent tools to wire. List the ones you detected from configuration folders in the project and in the user's home directory, plus yourself.
   - **i18n.** Whether the project translates, or will translate, its user-facing text.
   - **Friction log.** Whether agents should note where a rule or a step in this file caused friction, when it happens, in `feedback.md` in the rules folder, so the user can later send the rules' owner feedback drawn from what agents actually saw. It costs about one line of context per session. In personal mode it serves every project and stays out of the clone's commits; in project mode it is committed with the rules folder, so everyone working in the project adds to it.
   - **PR review process.** Whether to include the PR review process, and recommend yes. It adds one command, `/pr-review`, that takes pull requests through two rounds of the agent's own reviewers and, on GitHub with Copilot review, up to two Copilot rounds, fixing what the reviews confirm and pushing the fixes to each pull request's branch. It replies to Copilot's comments, and resolves a thread only when it holds nothing but the comment and that reply. With no number, it takes the user's pull requests that are open at that moment; for later ones, the user asks again. On a pull request someone else opened it stops and says so. It never merges unless the user says to. In the Claude Code desktop app, where the user allows it, it also ties each review session to its pull request, lets the app wake the session on that pull request's CI failures, conflicts and review comments, and archives the session once the pull request merges or closes. It runs only when the user asks for it by name, with that command or as "run the PR review process"; asking an agent to look at a pull request still gets the reviewer subagent or the checklist. It costs one line of context per session.
   - **Version.** The latest release tag (the default) or `main`. A user trying unreleased changes can name another branch. If the source has no release tags yet, say so and offer `main`.
   - **Location.** Personal mode: where the clone goes (default `~/coding-rules`), or where their existing clone is. Project mode: the rules folder in the project root, `.coding-rules/` by default; confirm it even when the user doesn't change it. The wiring uses explicit paths, so the rules load from any folder. A hidden folder keeps the project root tidy, but file listings and many search tools, including the ones agents search with, skip it by default, so suggest a visible one, such as `coding-rules/`, when people or agents should find the rules by browsing or searching rather than through the wiring.
   - **Cowork** (personal mode only, when Claude Code is among the tools). Whether they work in Cowork sessions on the desktop.
   - **Tooling** (only when you are working in a project). Whether to look at the project's linter, formatter, type checker and tests, propose what is missing, and wire agent hooks that run them after each edit. See [Set up tooling](#set-up-tooling).
2. **Get the source.**
   - Personal: clone the source into the chosen folder, or use the existing clone, and check out the chosen version. Add nothing to the clone except `manifest.json` and the friction log, which the repository ignores (the friction log only from 2.2.0 on).
   - Project: fetch the chosen version into a temporary folder outside the project. Copy `rules/`, `checklists/`, `docs/`, `procedures/` where the chosen version has it, `INSTALL.md` and `CHANGELOG.md` into `<project root>/<rules folder>/`. If that folder already exists without a manifest, stop and ask the user.

     Then keep the project's tools from rewriting the copy, since a rewritten file reads as a user edit at the next Update (hard rule 5). For each formatter or linter the project has that would check files in the rules folder, such as Prettier, dprint or markdownlint, also through a git hook: if the tool reads an ignore file of its own (`.prettierignore`; `.markdownlintignore` for markdownlint-cli, but not markdownlint-cli2, which reads only its configuration), add a line for the rules folder to it, creating the file if needed, and record it in `toolIgnores`. Tell the user why in the report. If the tool takes its ignores only from its configuration (ESLint 9, markdownlint-cli2), ask the user to add the rules folder there; it then belongs to the project. If they say no, record `tool-ignores:<tool>` in `declined`.

   If the user opted in to the friction log and the chosen version has `rules/friction-log.md`, create the log now, so the rest of this procedure can be logged: unless it exists, write it with only the heading `# coding-rules friction log`, then note in it any friction from step 1. If the chosen version lacks the rule, as versions before 2.2.0 do, tell the user, create and wire nothing for it, and record the answer in neither `optIn` nor `declined`, so Check asks again after an update to a version that has it. Do the same for the PR review process when the chosen version lacks `procedures/pr-review.md`, as versions before 2.4.0 do.
3. **Wire every rule** in the table for each chosen tool: at user level in personal mode, at project level in project mode.
4. **Write the managed block** into each instructions file.
5. **Write the manifest.** Record in `declined` each detected tool the user didn't choose, and a no to i18n with the files matching its globs at the time, or none. In personal mode, when you are working in a project, record that no as `i18n:<project root>` as well. Record a no to the friction log as `friction-log`, and a no to the PR review process as `pr-review`, each with the date as its value.
6. **Verify:**
   - every wiring file contains only metadata and a reference (hard rule 1);
   - every reference points to a file that exists;
   - when `optIn` has `pr-review`: each `pr-review` wiring still carries what keeps it to the user's own invocation (in Claude Code, `disable-model-invocation: true`), the managed block has the on-request line, and nothing that the manifest doesn't list has taken the wiring's name at the level the wiring goes, other than a kept command that `declined` records as `pr-review-command:<tool>`. One at the other level is handled as the **on request** class says: a clash in personal mode, only reported in project mode;
   - where your tool can list the rules or instructions it has loaded, the **always** rules appear. In Claude Code, run `claude -p "/context"` in the project directory, which starts a fresh session, and look for them among the memory files it lists;
   - in project mode, `git check-ignore` reports none of the rules folder, the friction log, the wiring files, the instructions file, the hook scripts or the settings files in `hooks` as ignored;
   - in project mode, every formatter or linter the project has leaves the rules folder alone, through a line in `toolIgnores` or the project's own configuration, unless `declined` has `tool-ignores:<tool>` for it. Each `toolIgnores` line is still in its file.
7. **Set up tooling** if the user agreed, following [Set up tooling](#set-up-tooling).
8. **Report:**
   - the mode and the version;
   - the files you created, replaced or skipped;
   - which rules use a fallback line;
   - the tools added and hooks wired, or that the user declined;
   - when the PR review process was installed, the new command by the name it was wired under: `/pr-review` coordinates every open pull request the user opened, `/pr-review <number>` reviews one, and stops on one that someone else opened, "run the PR review process" asks for the same in words, and nothing else starts it. Name each tool where only the words work, because it has no command;
   - that the user should start a new session before relying on the rules: always rules load only when a session starts, and some tools, Claude Code among them, don't see agent or skill folders created during a session;
   - anything that needs the user's attention.
   
   In project mode, remind the user to commit the changes.

## Set up tooling

Run this during Install when the user agreed, when a changelog Action asks for it, when `rules/tooling.md` sends you here, or when the user asks ("Set up the coding-rules tooling for this project"). It works on one project, in either mode, and `rules/tooling.md` applies throughout.

1. **Look at what the project has:** its linter, formatter, type checker, test runner and git hooks, and the scripts that run them.
2. **Propose**, in one message:
   - each missing kind of tool, with one recommendation from "Choosing tools" in `docs/tooling.md` and the reason it fits. For a formatter, include the size of the reformat it would cause, as `rules/tooling.md` says;
   - the agent hooks below, naming the settings file each one goes in;
   - the plugins that the rule table in `docs/tooling.md` needs and the project lacks, separately from the tools, as `rules/tooling.md` says;
   - a git pre-commit hook, if the project has none.

   Skip the agent hooks when `declined` has `hooks:<project root>`, unless the user asked for this setup. Add only what the user accepts. If they turn down the agent hooks, record `hooks:<project root>`.
3. **Add the tools** the user accepted: dev dependencies, configuration, and the project scripts `rules/tooling.md` asks for. In project mode, keep each new formatter or linter off the rules folder as in Install step 2; when its ignores live in the configuration you are writing, put the rules folder there yourself, since the user accepted that configuration. Run each script once to see that it works.
4. **Wire the agent hooks** for each tool in the manifest's `tools` that documents hooks (hard rule 4):
   - **After each file edit:** run the project's format script, then its lint script with auto-fix, on the edited file only, and skip files those tools don't handle. When lint errors remain, hand them back to the agent as a failure, so it fixes them before going on. When only warnings remain, show them to the agent without failing, so the soft caps reach it.
   - **When the agent finishes** (optional; ask): run the format check script and the lint script without auto-fix on the changed files, then the type checker and the affected tests, and hand failures back the same way. Files the formatter would change fail, as do lint errors; warnings don't. As after each edit, skip files the format and lint tools don't handle. The finish hook checks format and lint because files changed by shell commands never pass the after-edit hook. It changes no file, since the changed files include the user's own uncommitted work. When it hands failures back, it tells the agent to run the format and lint scripts on the failing files it changed in this session, and to leave alone the others, such as the user's own uncommitted work, and only report their failures. Find the changed files with `git status --porcelain -z --untracked-files=all`, which lists new files one by one; a diff against `HEAD`, such as pnpm's `...[HEAD]` filter, misses new files. With `-z`, paths are unquoted and a rename is followed by its old path as a separate entry: take the new path, and skip deleted files, which the tools can't run on. Make sure the hook cannot loop forever when a failure can't be fixed.

   In a repository with several packages, each hook script sends each file to the scripts of the package it belongs to: the nearest `package.json`, `pyproject.toml` or similar above the file that defines the script. Stop the search below the repository root when the root's scripts run every package's scripts (such as `pnpm -r format`), alone or after the root's own, since those can't take a file path. Then adding a package needs no change to the hook. A file the search finds no package for, such as configuration the packages share, goes to the root's scripts for its own files, such as `format:root`, `format:check:root`, `lint:root` and `typecheck:root` (`rules/tooling.md`), never to the root's `format` or `lint`, and is skipped if the root has none.

   Put each hook's logic in a script named by hard rule 2, such as `.claude/hooks/coding-rules-post-edit.sh`, and keep the entry in the settings file to a single call of that script. The settings file:
   - project mode: the tool's project settings file that is committed, so the hooks run for everyone;
   - personal mode: the tool's project settings file that is not committed (in Claude Code, `.claude/settings.local.json`). Add each script, and the settings file if Git doesn't already ignore it, to the exclude file. Never use user-level settings: the commands differ per project.

   In Claude Code, the after-edit hook is a `PostToolUse` hook matching the file-editing tools, the finish hook is a `Stop` hook, the hook reads the edited file's path from the JSON on its standard input, and exit code 2 hands its standard error back to Claude. To show warnings without failing, exit 0 and print JSON whose `hookSpecificOutput` has `hookEventName` set to `PostToolUse` and `additionalContext` holding them. Check the hooks documentation for the current tool names and input fields.

   For a tool without documented hooks, add a fallback line to the managed block, and record it in `hooks`:
   - project mode: "Unless your tool already runs it: after editing a file, run `<command>` on it and fix what it reports."
   - personal mode, where the block applies to every project: "Unless your tool already runs it: after editing a file in `<project root>`, run `<command>` on it and fix what it reports."
5. **Add the git pre-commit hook** if the user accepted it, using the project's hook manager. Write the manager's configuration before running its install command: some managers, lefthook among them, write a sample configuration and install no git hook when there is none. Like the tools, it belongs to the project.
6. **Verify** each hook script by running it with the input its tool would send:
   - after-edit hook: on a temporary file that breaks a format rule and a lint rule. Check that it fixes the formatting and hands back the lint error. If the lint configuration has warnings, run it again on a file with only a warning, and check that the agent sees the warning and the edit doesn't fail. Then delete the files;
   - finish hook: with a temporary file that breaks a format rule and a lint rule, a type error and a failing test. Check that it hands all four back without changing any file, that a changed file the linter doesn't handle causes no failure, and that a second run with the failure still there stops instead of looping. Then remove them.

   If the tool loads hooks only when a session starts, tell the user that the hooks run from their next session.

   For the git pre-commit hook, never make a real commit to test it. Start from an index with nothing else staged. For each job in turn, one per package and the root's where its own files have one, stage a file with a lint error in that job's scope alone, run the hook through its manager (`lefthook run pre-commit`, `pre-commit run`, `npx lint-staged`) to check that it fails, then unstage and delete the file. One run with every scope staged at once fails if any job works, so it can't show that each one does; a hook that passes clean files may still be checking nothing. Then check that the git hook is installed at the path `git rev-parse --git-path hooks/pre-commit` prints.
7. **Record** each hook entry in the manifest's `hooks`, each script in `files`, and each directory you created in `directories`. Then verify the ignore rules as in Install step 6.
8. **Report** the tools you added, the scripts and hooks you wired, any fallback lines, and the files the user should commit.

## Update

1. Read the manifest, in the rules folder that the managed block names. If there is none, do an Install instead.
2. Fetch the source, without changing any installed file yet:
   - Personal: run `git fetch --tags` in the clone. If the clone has local changes, stop and ask. An untracked friction log, which versions before 2.2.0 don't ignore, is not a local change.
   - Project: clone the source into a temporary folder outside the project, with enough history to include the manifest's `commit` (a full clone is simplest).
   
   This checkout is the source repository for steps 3 to 5. Run every git command in those steps there, never in the project.
3. Pick the target version: the latest release tag, unless the user names one. If the install tracks a branch, the target is the newest commit on the fetched remote branch (`origin/<branch>`), not a local branch, which a fetch does not move. If the tracked branch is gone from the remote, or its commit is already in a release, offer to switch `version` to that release tag or to `main`. Compare the manifest's `commit` with the target's commit; if they are the same, say so, run [Check](#check), report what it found, and stop.
4. Read the changelog entries the update brings in, and note each entry's **Action**. For a release target, read every entry newer than the installed version. When either version is a branch, read every line added to `CHANGELOG.md` between the installed commit and the target (`git diff <installed commit> <target commit> -- CHANGELOG.md`).
5. Get the target version.
   - Personal: check out the target commit in the clone. If the clone has a friction log and the target's `.gitignore` doesn't cover it, as in versions before 2.2.0, first tell the user that Git will show the log as untracked there and that the older procedure doesn't know it, and ask whether to move it out of the clone.
   - Project: check out the target in the temporary clone, then copy fresh files from it as in Install step 2. First compare the current files with the manifest hashes, and ask before overwriting any file the user changed. Leave the friction log as it is.
   
   Then read the target version's `INSTALL.md`, and follow its Update section from step 6 on, so the update uses the procedure it installs.
6. Carry out every **manual** action. Ask when an action needs a decision.
7. Reconcile the wiring with the table in the target version's `INSTALL.md`. Wiring that already matches the table stays as it is, even when the manifest's version predates it; if the manifest doesn't list it, add it in step 8:
   - create wiring that is missing, including wiring for a rule that used a fallback line and that your tool can now wire natively. The PR review command of a tool that `declined` records as `pr-review-command:<tool>` isn't missing: the user chose to go without it there;
   - replace wiring that changed (hard rule 5 applies);
   - delete manifest-listed wiring that the target table no longer calls for, whether its rule was removed or its class changed;
   - in project mode, copy from the source each file of `rules/`, `checklists/`, `docs/` and `procedures/` that the rules folder lacks, since the Update that copied the files may have followed a version that didn't know a folder, as versions before 2.4.0 don't know `procedures/`. A file that is already at one of those paths, that the manifest doesn't list and that this Update didn't copy there, is the user's own: stop and ask them, as Install step 2 does for a rules folder without a manifest, and copy nothing over it, and wire nothing to it, until they have moved it;
   - in project mode, delete manifest-listed copied files that the target version no longer ships, such as a removed or renamed rule (hard rule 5 applies);
   - delete any directory in `directories` that this leaves empty.
8. Rewrite the managed block and the manifest, then verify as in Install step 6. If the manifest lacks a field that the [manifest](#the-manifest) section defines, fill it in from the existing wiring, and ask the user what the wiring can't tell you.
9. Run [Check](#check) as the target version's `INSTALL.md` describes it, like the rest of the Update from step 6 on.
10. Report:
   - the old and new versions;
   - a short summary of the changelog entries that change how the agent should work;
   - the files you changed;
   - what Check found and what you changed because of it;
   - when the update changes rule files, that changed rules may make existing code non-compliant. The rules apply to code as it is touched, so name any spot you noticed as a possible follow-up, and don't change it as part of the update;
   - that the user should start a new session, as in Install step 8, so the updated rules and wiring load.
   
   In project mode, remind the user to commit the changes.

## Check

Install makes decisions from the project and the user's setup as they are that day, and later changes can make them wrong. Check finds those cases. Update runs it every time, and the user can run it alone ("Check the coding rules"). Ask before changing anything, and don't ask again about anything in `declined` unless what you knew then has changed.

1. **Verify** as in Install step 6.
2. **Shadowed instructions files.** For each `AGENTS.md` that holds the managed block, look for a `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in that folder or above it, and in the working directory or above it (see [Terms](#terms)). For a file outside the project root, such as one in a parent folder that holds several projects, only report it: never edit it, since it applies to every project below it. In personal mode, only report it too, since the block names the user's own clone and doesn't belong in a project file. When one stops Claude Code from reading the block and the user uses Claude Code, show the user and offer to add the managed block to that file as well, as for any instructions file that already exists. The rest of the file is theirs, so add the block only with their agreement, and record the file in `files` with `null`, so Uninstall removes only the block. If they decline, record `shadow:<path>`.
3. **New tools.** Detect agent tools as in Install step 1. For each one that isn't in `tools`, and has no `tool:<name>` key in `declined` whose recorded evidence still holds, ask whether to wire it, and if so, wire it as in Install steps 3 to 5.
4. **Opt-ins.** For each opt-in rule in `declined`, look for signs the project needs it, and ask again only if they weren't there when the user said no. For i18n, the signs are files matching its globs.
   - Project mode: compare with the `declined` value, and update it with what you found.
   - Personal mode: look only in the project you are working in, if any. Ask when it has such files and they weren't in the value of `i18n:<project root>` (or that key is missing), and say that a yes wires the rule for every project. If the user says no, record `i18n:<project root>` with the files you found.

   The friction log and the PR review process have no signs to look for, so a no to either stands. Separately, when `declined` has `pr-review-command:<tool>` and nothing is at the recorded path any more, offer that tool its command again. For each opt-in rule in the table that is in neither `optIn` nor `declined`, such as one a release added after the install, ask as Install step 1 does. Wire each one the user accepts as in Install steps 3 to 5, and for the friction log, create the log as in Install step 2. For the PR review process, the **on request** wiring says what to do when the command's name is taken, and the report names the new command as Install step 8 does. Verify what you wired as in Install step 6, since step 1 ran before it existed. If the user asks at any time to remove the PR review process, delete its wiring and the on-request line, take `pr-review` out of `optIn`, set `prReviewCommand` to `null`, drop every `pr-review-command:<tool>` key and record `pr-review` in `declined`.
5. **Always wiring.**
   - Project mode, for each tool whose `alwaysWiring` is `link`: links arrive as plain files in checkouts without symlink support (Git on Windows with `core.symlinks=false`). If the managed block lacks fallback lines for the **always** rules, tell the user and offer to add them, unless `declined` has `fallback-lines` and its recorded evidence still holds. Record with a no what you found about symlink support, such as `core.symlinks` and whether this checkout's links are links. If this checkout's links have arrived as plain files, the **always** rules don't load here: say so and offer the fallback lines whatever `declined` says.
   - Personal mode, when `cowork` is `false`, Claude Code is in `tools` and `declined` has no `cowork`: ask whether the user works in Cowork now, since nothing in the project shows it. If so, set `cowork` to `true` and add the fallback lines; if they ask not to be asked again, record `cowork`.
6. **Hooks.** For each entry in `hooks`: it is still in its settings file, or its `fallbackLine` still in its managed block, and still matches the manifest (hard rule 5); its script exists and matches its hash; the project scripts it calls still exist and still run the project's current tools; and the script does what step 4 of [Set up tooling](#set-up-tooling) in this file describes. Offer to fix what doesn't hold, following [Set up tooling](#set-up-tooling).

   Separately, whether or not `hooks` has entries, check the project's linter configuration (in personal mode, only in the project you are working in, if any): the lint rules that `rules/tooling.md` makes warnings are warnings. Offer to change them, unless `declined` has `lint-levels:<project root>` and the configuration hasn't changed since. They belong to the project, so if the user says no, record `lint-levels:<project root>` with what you found.
7. **Friction log.** If the rules folder has a friction log, whether or not `optIn` has `friction-log`, report how many entries it has, by rule file or `INSTALL.md` section. Then, when Check runs as part of an Update, compare each entry with what Update step 4 read: the changelog entries the update brought in, or for a branch the lines it added. List the entries those appear to settle, each with the change that settles it and what the rule or step says now in the target version, or that it is gone, and ask once whether to remove them; the user may name any to keep. A yes counts as saying those entries have been handled. If nothing was brought in, or nothing appears to settle an entry, say so and go on. Record nothing in `declined` for this: the next Update compares only what it brings in. If the log still has entries, offer to draft a feedback note for the rules' owner from them:
   - group the entries by rule file and section or `INSTALL.md` step, merge entries about the same friction, and give each what happened, what the agent did instead, the cause it named, and its evidence (commits, files);
   - leave out secrets, credentials, personal data, and project details the friction doesn't need. In personal mode, ask before naming projects;
   - show the draft, or write it to a file the user names outside the rules folder. The note is the user's to review and send: never send it, post it or open an issue yourself.

   Remove entries only after the user says they have been handled, and only those.

   If `optIn` has `friction-log` and the log is missing, say so and offer to create it again as in Install step 2. If the user says no, or asks at any time to stop logging, turn it off: if the log has entries, first offer the feedback note as above; then remove its wiring, take `friction-log` out of `optIn` and record it in `declined`. Leave the log in place unless the user asks to delete it, so its entries can still be collected here and in Uninstall.
8. **Record** what changed in the manifest, including each offer the user turned down in `declined` (Cowork only as step 5 says), and **report** what you found and what you changed.

Every install decision, and what can make it wrong later:

| Decision | Can become wrong when | Caught by |
|---|---|---|
| Version | a new release comes out | Update |
| Mode, location | the user moves the clone or the rules folder, which breaks every reference | Check step 1 |
| Instructions file | someone adds a `CLAUDE.md` next to an `AGENTS.md` | Check step 2 |
| Tools | the user starts using another agent tool | Check step 3 |
| i18n | the project starts translating | Check step 4 |
| Friction log | a release adds the opt-in after the install; entries wait to be collected; the log is deleted | Check steps 4 and 7 |
| PR review process | a release adds the opt-in after the install; someone edits its wiring so the agent can load it by itself; a command of the same name appears, or a kept one goes | Check steps 1 and 4 |
| Links or fallback lines | someone checks the project out without symlink support | Check step 5 |
| Cowork | the user starts working in Cowork | Check step 5 |
| Ignore rules | someone ignores the rules folder, wiring, instructions file, hook scripts or settings file | Check step 1 |
| Tool ignores | the project adds a formatter or linter that would rewrite the rules folder | Check step 1 |
| Hooks | the project changes its tools or scripts, or someone edits the settings file | Check step 6 |
| Lint levels | the project's lint configuration makes a soft cap an error | Check step 6 |

## Uninstall

1. Remove each entry in `hooks` from its settings file (hard rule 5 applies); a `fallbackLine` goes with the managed block in step 4. If the user keeps an edited entry, keep the script it calls as well. Once every entry in a settings file is handled, delete the file if you created it and nothing else is left in it; otherwise keep it. Leave the project's tools, scripts and git hooks: they belong to the project. In personal mode, the entries can be in several projects.
2. Delete every file in `files`, except instructions files recorded with `null` (only their block is yours) and scripts kept in step 1 (hard rule 5 applies). Settings files are handled only in step 1. For a symlink, delete the link, never its target. Then delete each directory in `directories` that is now empty, in the order listed.
3. Once every file is either deleted or kept, remove each entry's `exclude` lines from the exclude file, except those covering a script or settings file you kept, so kept files stay out of commits.
4. Remove the managed block from each instructions file.
5. If the rules folder has a friction log, whether or not `optIn` has `friction-log`: when it has only its heading, delete it. When it has entries, show how many, offer the feedback note as in Check step 7, and ask whether to delete the log.
6. Project mode: delete `manifest.json` from the rules folder, then delete the rules folder only if it is now empty. If anything is left in it (files the user added, or edited files they chose to keep), list it and ask before deleting it; a friction log the user chose to keep in step 5 stays without asking again. Once you know whether the rules folder stays: if it is gone, remove each `toolIgnores` line from its file, and delete the file if you created it and nothing else is left in it; if it stays, keep the lines, so the tools still leave the kept files alone, and tell the user. Personal mode: delete `manifest.json` from the clone, then ask whether to delete the clone itself. If the user kept the friction log in step 5, say that deleting the clone deletes the log too.
7. Report what was removed. In project mode, remind the user to commit the changes.

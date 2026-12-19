# Changelog

Each release is a git tag `vX.Y.Z`. Every entry starts with an **Action** that tells an updating agent what the update needs:

- **none**: no wiring changes or manual steps. Updating the files is enough.
- **re-wire**: the scope table in `INSTALL.md` changed. The Update procedure handles it.
- **manual**: a step the agent must take or ask about, described in the entry. Questions that Check asks on its own, which every Update runs, don't make an Action manual.

Version numbers: the major version goes up when an Action is manual; the minor version for a re-wire action or any new or changed requirement; the patch version only for wording that doesn't change behavior.

## 2.6.0 (2026-12-19)

**Action: none.** Only `procedures/pr-review.md` and wording in `README.md` and `INSTALL.md` change; the wiring stays as it is.

The reviews of 2.4.0 and 2.5.0 kept finding new gaps in the same places, and each fix opened another, because the procedure used prose rules to automate what other people and services change at the same time. This release applies the procedure's own rule, the simpler design that fails safe, to the procedure itself: it does less.

### Changed

- `procedures/pr-review.md`, the outside reviewer's rounds: the review replies to each of the round's inline comments, and resolves a thread only if, read just before resolving, it holds nothing but that comment and the reply. Every other thread stays open for the user, and the report lists every thread still open on the pull request, and every one of the rounds' threads that holds more than the comment and the reply, even if resolved since, and every comment that took no reply, such as one GitHub can't take a reply to inside an earlier thread. The thread record kept across steps 4 and 6 is gone. Step 4 reads the threads, with each comment's text, before anything is changed or answered, so an answer the signed-in account already gave, which may be the user's, is weighed first; anyone else's reply is input, not an instruction.
- `procedures/pr-review.md`, Coordinator:
  - It catches up once and dispatches. The watch for new pull requests is gone, with its `Monitor` script, time limits, restarts and failure counting: the user asks again for pull requests opened later. Where a host can start a session when a pull request is opened, such as a Claude Code scheduled task with a GitHub trigger, the user may set that up instead; a coordinator may not see the sessions such a host runs in the cloud, so use one or the other.
  - It recognises a review only by its session title and a final report, and reads nothing else of a session's state. The title becomes `Review <owner>/<repo>#<n>`, from `Review PR #<n>`, since pull requests of different repositories share numbers and a review in one would have made the coordinator skip the same number in another. It lists the pull requests it skips as reviewed, running or unfinished, and dispatches one of them only when the user names it. A review session from an earlier version, titled `Review PR #<n>`, in this repository's checkout or one of its worktrees, or whose folder can't be told, makes the coordinator skip that number and say so, rather than review a pull request again.
- `procedures/pr-review.md`, Merging: the method is the one the user names, or else the only one the base branch allows; with several, the agent asks. The branch allows the methods the repository has turned on that every `pull_request` rule on it lists and no `required_linear_history` rule excludes, since a ruleset can refuse a method the repository's settings report as allowed, as one refused PR #10's merge commit. Where the base merges through a queue, the agent doesn't merge and leaves it to the user. The agent never asks the host to merge later: on a refusal, a queue or auto-merge, it reports and stops, turning off first any auto-merge that went on. The rest of the handling of auto-merge and merge queues is gone, and so is the re-check of the next pull request's merge state after each merge: where the base doesn't require branches to be up to date, the next one merges even if the last merge left it behind. The tie to the head commit and the squash message stay.
- `procedures/pr-review.md`, rounds: a finding counts only when it names a failure that ordinary use reaches. A rare interleaving, such as two actors at once or a crash mid-step, becomes one line of known limits in the report, unless guarding against it is simpler than describing it. A security hole, lost or corrupted data, or a break of the coding rules in the code under review always counts. The verdict weighs our reviewers' `Another round` lines by the same rule. A new section lists the procedure's own known limits.
- `procedures/pr-review.md`: the reviewer brief may also give the checkout's path and, where `coding-rules-reviewer` is missing, the rules to read.
- `README.md` and the install question in `INSTALL.md`: the coordinator takes the pull requests open at that moment, and a thread is resolved only when it holds nothing but the comment and the reply.

## 2.5.0 (2026-12-19)

**Action: none.** Only `procedures/pr-review.md` and wording in `README.md` and `INSTALL.md` change; the wiring stays as it is.

These fixes come from an audit of 2.4.0 and a dry run of its Install, Update and Check.

### Changed

- `procedures/pr-review.md`, Review:
  - Setup reads the pull request and runs every stop check before it creates a worktree, so a stop in a review the user started leaves nothing behind, and the coordinator dispatches only pull requests those checks pass, leaving out one from a fork. A review titles its own session `Review PR #<n>` where the host can and the session holds that review alone, so a coordinator recognises a review the user started by hand; where the host can title sessions and the session doesn't end up with that title, it says so.
  - Before every push and before merging `origin/<head>` in, the review fetches the branch, checks that the last branch commit it checked out or merged in, or last pushed, is still in its history, and stops if the author rewrote it: merging a rebased branch back in, or pushing onto one the author rewound, would undo the rewrite without any force-push.
  - The outside reviewer's second round runs only if the first left an inline comment and its fixes were pushed; when every comment was declined, a second review would read the same commit.
  - Step 4 lists the round's threads and records them, and stops if the listing misses one of the review's comments. Reply and resolve answers only the threads step 4 kept, lists each thread's comments again before resolving it, and resolves it only when that listing returned all its comments and every comment the signed-in account made on it is the round's own reply, so a thread the user answered, before the round or during it, gets the reply but stays open and is listed in the report. A thread someone resolved before the round is left alone.
  - Thread replies go to the host from a file written with the agent's file-writing tool, not through a heredoc, which a reply quoting a line `EOF` would end. The file, like the thread record and a merge's subject and body, goes in a folder of the review's own outside the checkout, where no commit picks it up and no other review writes.
  - A third round runs only when the user asks for it in the pull request's review session. The coordinator points the user there instead of relaying the request, and runs it itself only where that session is gone or the reviews ran in its own session.
- `procedures/pr-review.md`, Coordinator:
  - The coordinator starts review sessions so that they run at once (in the desktop app, `initiation: "user_asked"`), each in a worktree of its own, and asks for the process in words, which reaches it whatever name the command has.
  - A review whose session isn't archived and has no final report counts as running, whatever state the host shows: a review waiting in the background for the outside reviewer showed as `unread`, not `working`, in the desktop app. The coordinator tells the user which reviews it takes as running, so they can name a stuck one, which it then takes as unfinished. One archived without a final report is unfinished. A failed listing of open pull requests is reported, never taken as none open.
  - When the watch can't list pull requests ten times before it starts, the coordinator tells the user and catches up once without it.
  - A pull request that no CI runs on can get *ready to merge*. CI runs on it where the repository's CI configuration says so or a check is listed on its head commit, such as one an outside service posts; where neither shows, the coordinator looks again five minutes after the last push.
  - A relay and a verdict leave out follow-ups on topics the user has closed.
  - One way around the previous round's fix is enough to recommend the simpler design that fails safe.
- `procedures/pr-review.md`, Report: the commits no reviewer has read include any the author pushed to the branch, fetched before the report.
- `procedures/pr-review.md`, Merging, after a single review as after a coordinator's verdict:
  - It merges with a method the repository allows: the only one, or the one the user picks.
  - It ties the merge to the head commit the final report names.
  - It writes a squash commit's message from the pull request's title and description, never the host's default, which can join every commit message.
  - It reports a refused or queued merge, turning off any auto-merge the host turned on instead and saying that a queued pull request stays queued, with the queue's settings, and merges none of the others until the user says how to go on, and reports a next pull request left behind or in conflict instead of merging it.
- `procedures/pr-review.md`: lines that repeated another step, and reasons given twice, are gone, so the file has fewer lines than before the fixes.
- `README.md`: the coordinator takes new pull requests while it watches; the desktop app binds sessions where the user allows it; the outside reviewer's second round follows pushed fixes, and a thread you had already answered stays open. `INSTALL.md`: the install question says the same about the desktop app, and the on-request line for a tool without the command is written out.

## 2.4.0 (2026-12-19)

**Action: re-wire.** The scope table gained `procedures/pr-review.md`, an opt-in piece in a new folder, so existing installs wire nothing new unless the user opts in. In project mode, Update step 7 copies `procedures/` into the rules folder, since an Update started from an older `INSTALL.md` copies only the folders that version knew. Check, which every Update runs, asks whether to include the PR review process, since the install never asked, and recommends yes. On a yes it wires the `/pr-review` command and tells the user about it by name. A project that has a `pr-review` skill, command or workflow of its own, such as the skill this procedure grew from, chooses when it opts in: Check shows the copy to the user, who deletes or renames it, has the new command wired under another name, or keeps theirs and asks for the process in words.

### Added

- `procedures/pr-review.md` (opt-in, on request): the PR review process, brought over from a project where it ran as a skill. It takes each pull request through a fixed order: two rounds of the agent's own reviewers (`coding-rules-reviewer` and a correctness reviewer), then an outside reviewer's round, and a second only if the first left an inline comment. Where the host already reviews every push automatically, it takes that review as the round's, and gives a fresh push ten minutes to be reviewed before requesting one of its own. In each round the agent checks every finding against the code, fixes the confirmed ones, runs the checks read from the project's CI configuration, and pushes from a detached checkout with `HEAD:<head>`, never force-pushing and merging the base instead of rebasing. It answers and resolves every review thread, applied or declined, and ends with a report whose first line marks it as final. On a pull request someone else opened it stops and reports, since the review runs the pull request's code and pushes to its branch, and goes on only when the user then asks for it. With no PR number it coordinates: it dispatches every open and new pull request the signed-in account opened, relays only final reports, waits for CI on the head commit and gives its own verdict. It also holds what using the skill taught since: a paused review is not narrated; the watch stops once no pull request is left to review; a fix that keeps being got around is replaced with a simpler design that fails safe; a third round runs only on the user's yes, with our reviewers only; merging happens only when the user says so, in the repository's usual style, tied to the head commit the verdict was given on, one pull request at a time, followed by the CI and deploy of the branch it merged into; and findings outside a pull request's scope become separate follow-ups.
- `procedures/pr-review.md`, "What depends on the host": what an agent does without subagents, a correctness review skill, a session per pull request, PR binding with Auto-fix and auto-archive, a background watch, GitHub or Copilot review, such as running the reviews one after another in a single session and skipping the outside reviewer's rounds. The `gh` commands and the Copilot rounds live there.
- `INSTALL.md`: a new class, **on request**. The piece acts, so it is wired only with a mechanism the tool documents as run by the user alone, named `pr-review`, the one exception to hard rule 2; in Claude Code, a skill with `disable-model-invocation: true`. A tool with no such mechanism gets no wiring. Whenever `optIn` has `pr-review`, the managed block carries one on-request line that names the explicit request, which covers the request made in words and the tools without a command. Hard rule 3 covers the `pr-review` wiring, and a `pr-review` command the manifest doesn't list is the project's or the user's own: the agent never replaces it. The user deletes or renames theirs, picks another name for the wiring (`coding-rules-pr-review` by default, recorded in the manifest's new `prReviewCommand`), or goes without a command in that tool (`pr-review-command:<tool>` in `declined`). None of these is a no to the process. In personal mode a command of that name in the project the agent is working in is a clash too, and the agent says that the user-level command replaces any project's own of that name; in project mode a user-level command of that name is only reported.
- `INSTALL.md`: Install asks about the PR review process and recommends yes; `optIn` records a yes and `declined` a no as `pr-review`. The report names the new command. Verify checks that the wiring is still kept to the user's own invocation, and the decisions table under Check has a row for it. When the chosen version lacks the procedure, Install records neither answer, so Check asks after an update. A request to remove it later takes out the wiring and the line and records `pr-review` in `declined`. The install question and the README say what the Claude Code desktop app does with a review session: binding, Auto-fix and archiving on close.

### Changed

- `INSTALL.md`: project installs copy `procedures/` with the other folders, and Update step 7 copies shipped files the rules folder lacks. Check step 4 treats a no to the PR review process as it does one to the friction log: it stands.
- `README.md`: the layout, the install questions and the rules table cover the PR review process, with a section on what the command does. "Changing the rules" covers `procedures/`, where a procedure keeps what depends on a tool or host in a section of its own.

## 2.3.0 (2026-12-17)

**Action: none.** Expect Check, which every Update runs, to offer two hook changes, since step 6 compares each hook script with Set up tooling step 4: checking the changed files' formatting and lint in an existing finish hook, and, in a repository with several packages, sending files in no package to the root's own scripts. Existing wiring stays valid: this release only spells out a reference form for path-scoped and on-demand wiring, which installs already use. If the rules folder has a friction log with entries, Check also lists those this release appears to settle and asks once whether to remove them.

These changes come from the first friction log collected from a project, on 2.2.0.

### Changed

- `INSTALL.md`: in path-scoped and on-demand wiring, where neither a symlink nor a documented include fits, a reference is one sentence telling the agent to read the rule file and follow it. In Claude Code a path-scoped rule takes this form, since a symlink to a rule file would carry no `paths` frontmatter; a skill takes it as well. Hard rule 1 and Verify say the same.
- `INSTALL.md`: the finish hook also checks the changed files' formatting and lint, as `docs/tooling.md` already said for lint, since files changed by shell commands never pass the after-edit hook. It skips files the tools don't handle, fails on files the formatter would change and on lint errors, and changes no file, since the changed files include the user's own uncommitted work. It tells the agent to fix the failing files it changed in the session and only report the others. Its check adds a format and a lint error. In a repository with several packages, the package search also stops below the root when the root's `format` and `lint` run the root's own scripts before every package's, and both hooks send a file in no package to the root's scripts for its own files, never to the root's `format` or `lint`, and skip it if there are none; the git hook's check tries each package's job and the root's on its own, since one run with every scope staged fails if any job works.
- `INSTALL.md`: an instructions file that holds more than the block when the manifest is written, such as content the project's own work added in the same session, is recorded with `null`, like one that already existed, so Uninstall removes only the block.
- `INSTALL.md`: when Check runs as part of an Update, step 7 compares the friction log's entries with the changelog entries the update brought in. It lists those a changelog entry appears to settle, with what the rule or step says now, and asks once whether to remove them; the user may name any to keep, and a yes counts as saying they have been handled. The feedback note covers only the entries that remain. Update step 9 says Check follows the target version's `INSTALL.md`, like the rest of the Update from step 6 on.
- `rules/testing.md`: internal modules behind one public entry point, whose behavior its tests already cover, are tested through it and get no test file of their own, settling the conflict between "one test file per source file" and testing private helpers through the public surface. Large entry-point tests split into files named after the entry point and what they cover.
- `rules/data.md`: a migration runner that only moves forward doesn't excuse a migration from a down-path: write the way back in a form a test can run, keep it where the runner never picks it up, and test it on a migrated database.
- `rules/tooling.md`: a `format:check` script reports the files `format` would change without writing them; the finish hook runs it.
- `rules/tooling.md`: in a repository with several packages, configuration the packages share lives in a package of its own or at the root. At the root, its files get their own scripts, such as `format:root` and `lint:root`, and a hook manager job; TypeScript files there also get a root `tsconfig.json`, which packages never extend, and a `typecheck:root` script. A base `tsconfig` the packages share goes in a file of its own, such as `tsconfig.base.json`.
- `checklists/review.md`: a formatter directive such as `// prettier-ignore` may keep each row of a table of test cases on one line with its columns aligned; it doesn't count as a new suppression.
- `docs/tooling.md`: TypeScript files use the type-aware `@typescript-eslint/prefer-destructuring`, with the core rule off. The finish hook checks formatting and lint on the changed files only, without changing them.

## 2.2.0 (2026-11-17)

**Action: re-wire.** The scope table gained `rules/friction-log.md`, an opt-in rule, so existing installs wire nothing new unless the user opts in. Check, which every Update runs, asks whether to turn on the friction log, since the install never asked; that question doesn't make the Action manual, which the Action list now says.

### Added

- `rules/friction-log.md` (opt-in): when a rule or an `INSTALL.md` step was wrong, unclear enough to guess, in conflict with the project's conventions, or not followed on purpose, the agent notes it at once in `feedback.md` in the rules folder: one entry per event, with the date, the rule and section or step, what happened, what it did instead, the cause it believes in (the rules, the project or a tool) and what it checked. A rule simply applied is never logged. Entries are only appended, so a merge conflict between branches resolves by keeping every entry either side added, without bringing back entries Check removed, and keep out secrets and personal data. A working agent never creates a missing log: the entry goes in its handoff, and Check asks whether to recreate the log. A reviewer subagent marks rule-side findings instead of editing the log.
- `INSTALL.md`: Install asks about the friction log alongside i18n and creates the log in step 2, right after getting the source, so friction with the rest of the install is logged too; `optIn` records a yes and `declined` a no as `friction-log`. In personal mode the clone's `.gitignore` covers it, and Update doesn't count an untracked log as a local change in a clone on an older version. In project mode it is committed with the rules folder. A `feedback.md` without the log's heading is the user's own file and is left alone. Install creates the log only when the chosen version has the rule, and Update asks before checking out a version that doesn't ignore an existing log.
- `INSTALL.md`: Check step 7 reports the entries of any log in the rules folder by rule file and offers to draft a feedback note for the rules' owner, grouped by rule and merging repeats, with evidence and without secrets, personal data or unneeded project details. The user reviews and sends it; entries are removed only once the user says they have been handled. A no to recreating a missing log, or a request to stop, turns the friction log off, after offering the note for any entries; the log stays unless the user asks to delete it.
- `docs/tooling.md`: line width is 80 columns, set explicitly as `printWidth` in Prettier and `line-length` in Ruff or Black, since the tools' defaults differ and the page named no width. A width the project has already set wins, so existing setups keep theirs.

### Changed

- `INSTALL.md`: Check step 4, now "Opt-ins", asks about each opt-in rule that is in neither `optIn` nor `declined`, such as one a release added after the install, and an opt-in rule can be wired after a yes in Check.
- `INSTALL.md`: the `coding-rules-reviewer` subagent also reads `rules/friction-log.md` when `optIn` has it, and is rewritten when that changes. Hard rule 3 covers the log and the feedback note, in Check and in Uninstall. Update leaves the log alone, Verify checks Git doesn't ignore it in project mode, and Uninstall asks before deleting any log in the rules folder that still has entries, offering the feedback note first, and in personal mode says that deleting the clone deletes a kept log.

## 2.1.0 (2026-11-16)

**Action: none.** Expect Check, which every Update runs, to report findings on installs from 2.0.0; each is an offer, not a failure of the update. It compares each hook script with Set up tooling step 4 and the lint levels with `rules/tooling.md`, and offers to make the after-edit hook show lint warnings, since hooks from 2.0.0 pass on only errors, and to make the size and magic-value rules warnings. In project mode, Verify reports each formatter or linter that doesn't skip the rules folder, and Check offers to keep it off. Update step 8 adds the new `toolIgnores` field to the manifest. Existing project installs stay in `coding-rules/`; only new ones default to `.coding-rules/`.

### Added

- `rules/universal.md`: long prose and large data that interrupt the story get their own file. Prose goes in a text file unless code assembles it. Data goes in a data file when it is generated, read outside the language or edited outside code, and otherwise in a typed module. Files a tool generates keep its format.
- `rules/universal.md`: input over a limit is rejected with an error naming the limit, never quietly shortened.
- `rules/security.md`: an id that grants access by itself, such as a share link's, is a secret, so request logs record the route pattern rather than the path.
- `checklists/review.md`: lint warnings on code the change added or grew are fixed, or the handoff says why they stay.
- `docs/tooling.md`: the size rules skip comments, and they and `no-magic-numbers` are warnings; holding comments to the print width with `@stylistic/max-len`, since Prettier leaves comments unwrapped; test-file overrides for the function cap and magic numbers in ESLint, and `S101` and `PLR2004` in Ruff; Ruff's function-size and magic-value rules in a script of their own with `--exit-zero`, since Ruff has no warnings. The Agent hooks section shows warnings after an edit.

### Changed

- `rules/tooling.md`: a project script given no file paths covers its whole package, supplying a default path only then, through a shell wrapper or script file since package managers append arguments; `typecheck` takes no file paths, and `test` takes them only where the runner maps them to tests. The size and magic-value rules are lint warnings, and the after-edit hook shows them to the agent without failing.
- `checklists/review.md`: the review runs before each pull request or other handoff, not once per batch, as a separate pass with fresh context.
- `INSTALL.md`: in project mode, the rules folder defaults to `.coding-rules/`, and Install has the user confirm it or name another. The procedure writes it as `<rules folder>`, the managed block names it, and the manifest is found there.
- `INSTALL.md`: in project mode, Install and Set up tooling add the rules folder to the ignore file of each formatter or linter that would rewrite the copy, recorded in the new manifest field `toolIgnores`, or asks the user to add it where the tool reads ignores only from its configuration. Uninstall removes those lines once the rules folder is gone. Verify, and so Check, looks for a formatter or linter that doesn't skip the folder; a no is recorded as `tool-ignores:<tool>` in `declined`.
- `INSTALL.md`: Set up tooling proposes the plugins the rule table needs. In a repository with several packages, the after-edit hook stops looking for a package below the repository root when the root's scripts only fan out to the packages. The after-edit hook shows warnings without failing, and its check covers that. The finish hook finds changed files with `git status -z`, listing untracked files one by one, taking a rename's new path and skipping deletions. A git hook manager's configuration is written before its install command runs.
- `INSTALL.md`: Check step 6 also checks that each hook script does what Set up tooling step 4 describes, and, whether or not the project has agent hooks, that the size and magic-value rules are warnings in its linter configuration; a no is recorded as `lint-levels:<project root>` in `declined`. Ignore files are tracked only by `toolIgnores`, never in `files`, so Uninstall removes only the line it added.

## 2.0.0 (2026-11-01)

**Action: manual.** The installed `INSTALL.md` predates this release's Update steps. In Update step 6:
1. In project mode, copy `docs/` into the rules folder as well, since the installed Install step 2 doesn't list it.
2. Read the target version's `INSTALL.md` and continue with its Update section from step 7. It re-wires (the scope table gained `rules/tooling.md`, and `rules/new-project-python.md` no longer covers tooling), fills in the new manifest fields in step 8, and runs Check in step 9. When filling in `declined`, record `"i18n": "declined before 2.0.0; at the 2.0.0 update: <the files matching its globs, or none>"` if i18n isn't in `optIn`, and in personal mode, when the update runs in a project, the same value as `i18n:<project root>`. Between Check and the report, when working in a project, offer Set up tooling; the user may decline.

### Added

- `rules/tooling.md`: propose missing linters, formatters, type checkers and test runners for the owner to accept, run them through project scripts, and wire agent hooks that run them. A formatter adopted in existing code reformats in a commit of its own, listed in `.git-blame-ignore-revs`; repositories with several packages keep tools per package; plugins beyond the chosen tools are proposed separately.
- `INSTALL.md`: a Set up tooling section. It proposes tools, wires an after-edit hook that formats and lints the edited file and hands remaining errors back to the agent, an optional finish hook for types and tests, and a git pre-commit hook. Install offers it; it can also be run alone.
- `INSTALL.md`: a Check section, run by every Update and on request, that catches install decisions later changes made wrong: a `CLAUDE.md` shadowing `AGENTS.md`, unwired agent tools, a declined i18n the project now needs, links in checkouts without symlink support, Cowork, and stale hooks. A table lists every install decision and what catches it.
- `INSTALL.md`: manifest fields `declined`, `tools`, `alwaysWiring`, `cowork` and `hooks`. `declined` records the questions the user said no to, so Check asks again only when something new turns up, and a later yes clears the key. Check keeps asking about Cowork until the user says yes or asks it to stop, since nothing in a project shows it. Install asks about Cowork instead of assuming.
- `docs/tooling.md`: a Choosing tools section with the default tools per stack, including notes on typescript-eslint's strict presets in Svelte. Coverage thresholds wait until the suite covers the main modules.

### Changed

- `INSTALL.md`: hard rule 3 allows creating a settings file, hook entries in settings files and lines in the repository's exclude file (found with `git rev-parse --git-path`, so worktrees and submodules work), all tracked in the manifest, and the project files the user agreed to during Set up tooling, which belong to the project. Hard rule 5 covers edited hook entries. In project mode, the ignore check covers hook scripts and settings files.
- `INSTALL.md`: project mode copies `docs/` too, since `rules/tooling.md` refers to it.
- `INSTALL.md`: Update follows the target version's procedure from step 6 on, fills in manifest fields the installed version lacked, and runs Check. Uninstall removes hook entries before deleting files, deletes a settings file it created only once every entry in it is handled and nothing else is left, and leaves the project's tools. Tooling fallback lines are recorded in `hooks`, so rewriting the managed block keeps them, and in personal mode they name their project.
- `INSTALL.md`: Update runs Check even when the install is already up to date.
- `INSTALL.md`: Set up tooling shows a formatter's reformat size before the user accepts it, routes the after-edit hook to each package's scripts in a repository with several packages, verifies each agent hook against what it runs (format and lint after edits, types and tests at the finish), and verifies the git pre-commit hook by running it through its manager on a staged lint error in each package, never by committing. Hook entries record their `event`. An install can track a branch other than `main`, to try changes before their release; when that branch is gone or released, Update offers to switch to the release. Check also looks for a shadowing `CLAUDE.md` from the working directory up, and only reports one outside the project root or in personal mode. It offers fallback lines again when symlink support changes. Uninstall never deletes an instructions file recorded with `null`, and removes exclude lines only after deciding which files stay.
- `INSTALL.md`: when a `CLAUDE.md` shadows the block, Check offers to add the block to it, recorded so Uninstall removes only the block, instead of an import that Uninstall couldn't track. Uninstall keeps exclude lines for the files it keeps.
- `rules/new-project-python.md`: tooling moved to `rules/tooling.md`; the Ruff starting selection moved to `docs/tooling.md`.

## 1.2.0 (2026-11-01)

**Action: none.** Clarifications from the first update to 1.1.0.

### Changed

- `INSTALL.md`: `installedAt` is the date of the last install or update.
- `INSTALL.md`: in Claude Code, the verify step checks the always rules with `claude -p "/context"`.
- `INSTALL.md`: Update step 7 leaves wiring that already matches the target table as it is, even when the manifest's version predates it, and adds it to the manifest if it isn't listed.
- `INSTALL.md`: when an update changes rule files, the report notes that changed rules may make existing code non-compliant, as follow-ups rather than part of the update.
- `CHANGELOG.md`: the 1.1.0 entry for duplicates now also mentions the comment on the original, as `rules/universal.md` says.
- `CHANGELOG.md`: the **none** Action means no wiring changes or manual steps, not only rule text changes.

## 1.1.0 (2026-11-01)

**Action: re-wire.** The scope table gained `rules/svelte.md`, and the JavaScript and TypeScript rules now also match `**/*.svelte`. Claude Code installs that used fallback lines for the always rules link them from the tool's rules folder instead, and those fallback lines leave the managed block, except where `INSTALL.md` still calls for them (personal mode with Cowork, or checkouts without symlink support).

### Added

- `rules/svelte.md`: Svelte 5 runes, `$derived` over `$effect`, mutating `$state`, snippets versus components.

### Changed

- `rules/javascript.md`: the no-mutation rule covers inputs and shared data; state owned by a framework's reactivity system follows that framework's idiom.
- `rules/universal.md`: the size caps are a signal; split only along a seam where each part stands alone.
- `rules/universal.md`: a duplicate whose extraction falls outside the task stays, with a comment naming the original, and the extraction is reported as a follow-up. The original gets a matching comment when it is in the same repository and that comment is the only change there.
- `rules/typescript.md`: strictness options apply to code the project owns; code under another config is matched or isolated, and the gap noted.
- `INSTALL.md`: an always rule can be wired as a symlink to the rule file (with Claude Code's details); the manifest records a symlink's target path instead of a hash; uninstall removes links, not targets.
- `INSTALL.md`: never create a `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` anywhere in a project that has an `AGENTS.md`, since by default Claude Code then stops reading `AGENTS.md`.
- `INSTALL.md`: the install and update reports tell the user to start a new session.
- `checklists/review.md`: an area with no test setup is reported in the handoff; adding a test framework is the owner's decision.
- `rules/universal.md`: new code avoids deprecated APIs and options unless the replacement needs out-of-scope work, which the handoff notes.
- `docs/tooling.md`: a minimum release age for new dependency versions.

## 1.0.0 (2026-10-30)

**Action: none.** This is the first release; install it by following `INSTALL.md`.

### Added

- Rules in `rules/`: universal, architecture, security, git, API design, data, i18n (opt-in), JavaScript, TypeScript, Python, new Python projects, React, and testing (general, JS/TS, Python).
- `checklists/review.md`: the definition of done, checked before work is handed off.
- `INSTALL.md`: the scope table, plus the install, update and uninstall procedures for personal and project mode.
- `docs/tooling.md`: the tools and settings that enforce the rules left out because a tool can check them.

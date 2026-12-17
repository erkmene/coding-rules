# Enforcing rules with tools

Rules that a tool can check were removed from `rules/`. A linter, type checker or CI job enforces them every time and for every author, whereas prose in an agent's context only asks. This page lists the tools and settings that take over from the removed rules. Configure the ones that fit each project. An existing project's tool choices win.

## Choosing tools

The defaults an agent proposes for a project that lacks a kind of tool. A tool the project already uses wins.

- **JS/TS lint and format:** ESLint with typescript-eslint, plus Prettier. The rule table below is written for them.
  - Biome is the faster, single-tool option, but it doesn't cover every rule in the table. Before recommending it, tell the user which of those rules they would lose.
  - Oxlint can run before ESLint as a fast first pass, with `eslint-plugin-oxlint` turning off the rules it already checks.
  - Svelte: add `eslint-plugin-svelte` and `prettier-plugin-svelte`, and type-check with `svelte-check`. With typescript-eslint's strict presets:
    - turn off core `prefer-const` for `.svelte` files and use `svelte/prefer-const`, since the core rule flags `let { … } = $props()`;
    - `@typescript-eslint/no-useless-default-assignment` flags `value = $bindable()`; turn it off for `.svelte` files;
    - `@typescript-eslint/no-unnecessary-condition` calls index guards always truthy unless `noUncheckedIndexedAccess` is on;
    - imported `.svelte` components type as `any` to typescript-eslint, so the `no-unsafe-*` rules fire on their callback props unless the parameters are typed.
- **JS/TS types:** `tsc --noEmit` with the strict options in the table below.
- **Python lint and format:** Ruff, configured under `[tool.ruff]` in `pyproject.toml`. A good starting rule selection: `E`, `F`, `I`, `B`, `UP`, `SIM`, `RUF`.
- **Python types:** pyright, or mypy with `disallow_untyped_defs`.
- **JS/TS tests:** Vitest; keep Jest where the project uses it. Testing Library for UI. Playwright only for the few end-to-end journeys.
- **Python tests:** pytest, with `pytest-randomly` and `pytest-cov`.
- **Test runner settings:** the ones under [Repository and CI](#repository-and-ci).
- **Git hooks:** lefthook for any language, pre-commit where the project is Python, or husky with lint-staged where a JS project already has them.

## Formatting

- JS/TS: Prettier. Python: Ruff's formatter (or Black).
- Line width is 80 columns. Set it explicitly rather than relying on a tool's default, since the defaults differ (Prettier 80, Ruff and Black 88): `printWidth: 80` in the Prettier configuration, `line-length = 80` under `[tool.ruff]` or `[tool.black]`. A width the project has already set wins.
- Run the formatter on save, in a pre-commit hook, and after every agent edit (see [Agent hooks](#agent-hooks)).
- Prettier doesn't wrap comments. To hold them to the print width, enable `@stylistic/max-len` (core `max-len` is deprecated) after `eslint-config-prettier`, which turns both off, with `comments` set to the print width and `ignoreStrings`, `ignoreTemplateLiterals`, `ignoreRegExpLiterals` and `ignoreUrls` on. In `.svelte` files Prettier owns the markup and leaves long attributes and text alone, so there set `code` high and let it hold only the script's comments.

## JavaScript and TypeScript

Use ESLint with typescript-eslint's type-checked presets (`strictTypeChecked`, `stylisticTypeChecked`) where the project allows.

| Removed rule | Enforce with |
|---|---|
| Strict equality | `eqeqeq` (`smart` permits `== null`) |
| `const` by default, never `var` | `prefer-const`, `no-var` |
| Template literals, destructuring | `prefer-template`, `prefer-destructuring`; in TypeScript files the type-aware `@typescript-eslint/prefer-destructuring`, with the core rule off |
| `?.` and `??` | `@typescript-eslint/prefer-optional-chain`, `@typescript-eslint/prefer-nullish-coalescing` |
| No floating promises; no `async` event handlers | `@typescript-eslint/no-floating-promises`, `@typescript-eslint/no-misused-promises` |
| Throw `Error` instances | `@typescript-eslint/only-throw-error` |
| No `any`, no `as any` | `@typescript-eslint/no-explicit-any`, the `no-unsafe-*` rules |
| Justified `@ts-expect-error`, no `@ts-ignore` | `@typescript-eslint/ban-ts-comment` with `allow-with-description` |
| Justified `eslint-disable` | `@eslint-community/eslint-comments/require-description` |
| No non-null assertions | `@typescript-eslint/no-non-null-assertion` |
| Exhaustive `switch` over unions | `@typescript-eslint/switch-exhaustiveness-check` |
| Explicit types on exports | `@typescript-eslint/explicit-module-boundary-types`, or `isolatedDeclarations: true` |
| `import type` for type-only imports | `@typescript-eslint/consistent-type-imports` plus `verbatimModuleSyntax: true` |
| Caught errors are `unknown` | `useUnknownInCatchVariables` (part of `strict`) |
| No stray `console.log` | `no-console` |
| No unused code | `@typescript-eslint/no-unused-vars`, `noUnusedLocals`, `noUnusedParameters` |
| No empty `catch` | `no-empty` |
| One level of nested ternary | `no-nested-ternary` |
| Function and file size, parameter count | `max-lines-per-function`, `max-lines` (both with `skipComments`, so documenting code doesn't count against it), `max-params`; the two size rules as warnings |
| Low cognitive complexity | `sonarjs/cognitive-complexity` |
| No commented-out code | `sonarjs/no-commented-code` |
| Named constants for magic values | `@typescript-eslint/no-magic-numbers`, as a warning: it flags a number's first use, while the rule waits for repeats |
| `for...of` over index loops | `unicorn/no-for-loop` |
| Rules of React, Rules of Hooks | `eslint-plugin-react-hooks` (including its React Compiler rules) |
| Accessible names, labels, semantic elements, no positive `tabIndex` | `eslint-plugin-jsx-a11y` (`alt-text`, `control-has-associated-label`, `label-has-associated-control`, `prefer-tag-over-role`, `tabindex-no-positive`) |
| `rel="noopener"` on `target="_blank"` | `react/jsx-no-target-blank` |
| Testing Library: `findBy*` over sleeps, no needless `act()` | `eslint-plugin-testing-library` (`prefer-find-by`, `no-unnecessary-act`, `prefer-screen-queries`) |
| Strict compiler options | `tsconfig.json`: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, or extend `@tsconfig/strictest` |

In test files, turn off `max-lines-per-function`, since a `describe` block is one function, and `@typescript-eslint/no-magic-numbers`, since expected values read best as literals.

## Python

Use Ruff for linting and a type checker (pyright, or mypy with `disallow_untyped_defs`) in CI.

| Removed rule | Ruff rules |
|---|---|
| PEP 8 naming | `N` |
| f-strings, modern typing syntax | `UP` (e.g. `UP006`, `UP007`, `UP031`, `UP032`) |
| Comprehensions over `map`/`filter` and accumulate loops | `C4`, `PERF401` |
| Type hints on public functions | `ANN` |
| No bare or swallowing `except` | `E722`, `BLE001`, `S110` |
| `raise ... from err` | `B904` |
| No blocking calls in `async def` | `ASYNC` |
| No unreferenced `create_task` | `RUF006` |
| Context managers for resources | `SIM115` |
| `pathlib` over `os.path` | `PTH` |
| No `print` for diagnostics | `T201` |
| Lazy log interpolation | `G004` |
| No mutable default arguments | `B006` |
| No `global` | `PLW0603` |
| Keyword arguments for booleans | `FBT` |
| Named constants for magic values | `PLR2004` |
| Function size, parameter count, complexity | `PLR0915`, `PLR0913`, `C901` |
| No commented-out code | `ERA001` |
| No unused imports, variables or arguments | `F401`, `F841`, `ARG` |
| pytest style; specific `pytest.raises` | `PT` (e.g. `PT009`, `PT011`, `PT027`) |
| Injection, `eval`, shell strings, insecure randomness | `S` (flake8-bandit), e.g. `S102`, `S307`, `S602`, `S311` |

In test files, ignore `S101`, since pytest asserts with `assert`, and `PLR2004`, since expected values read best as literals (`[tool.ruff.lint.per-file-ignores]`).

Ruff has no warning level. Keep function size and magic values (`PLR0915`, `PLR2004`) out of the selection that fails, and run them in a script of their own with `ruff check --select PLR0915,PLR2004 --exit-zero`.

## Architecture

- Layer direction, feature "doors" and import cycles:
  - JS/TS: `dependency-cruiser` or `eslint-plugin-boundaries`, plus `import/no-cycle` (or `madge --circular`) for cycles alone.
  - Python: `import-linter` contracts (`layers`, `independence`, `forbidden`).
- No scattered environment reads, except in the config module:
  - JS/TS: `n/no-process-env`.
  - Python: Ruff `TID251` (banned API) for `os.environ` and `os.getenv`.

## Repository and CI

- **Secrets:** gitleaks or trufflehog in a pre-commit hook and in CI; enable your host's push protection. A secret that reaches a commit must be rotated.
- **Commit messages:** commitlint (`header-max-length` 72, `subject-full-stop`, `subject-case`).
- **Shared branches:** protect them against force-pushes and history rewrites.
- **Lockfiles:** install in CI with `npm ci`, `pnpm install --frozen-lockfile` or `uv sync --locked`, so a missing or stale lockfile fails the build.
- **Vulnerabilities:** Dependabot or Renovate, plus `npm audit` or `pip-audit` in CI; triage new advisories.
- **Release age:** hold back dependency versions published in the last few days, so a broken or compromised release is caught first: pnpm `minimumReleaseAge`, Renovate `minimumReleaseAge`.
- **Migrations:**
  - fail CI when a migration file that already exists on the main branch is modified;
  - lint migrations for destructive or locking operations (squawk for Postgres, or your framework's equivalent).
- **HTTP APIs:** `oasdiff breaking` against the published OpenAPI contract; Spectral for naming and casing.
- **Tests:**
  - run them in random order (`pytest-randomly`, Vitest `sequence.shuffle`, Jest `--randomize`);
  - reset mocks between tests in runner config: `clearMocks` for call history, plus `resetMocks` (Jest) or `mockReset` (Vitest) for standalone mock implementations, plus `restoreMocks` for spies and replaced properties;
  - reset network handlers after each test (MSW: `server.resetHandlers()` in `afterEach`);
  - enforce coverage thresholds in runner config, once the suite covers the main modules.

## Agent hooks

Most coding agents can run commands around their own actions. Wire these in your agent tool. The commands are project-specific. [Set up tooling](../INSTALL.md#set-up-tooling) wires the first two.

- **After each file edit:** run the formatter and auto-fixable lint rules on that file, hand remaining errors back to the agent, and show it the remaining warnings without failing.
- **When the agent finishes a task:** check formatting and lint on the changed files without changing them, then run type checking and the affected tests, and hand any failures back to the agent.
- **Before shell commands:** block force-pushes to shared branches, `git commit --no-verify`, and edits that weaken compiler or linter settings.

For checks that should also apply to people and to every tool, prefer git hooks (pre-commit, lefthook) over agent-only hooks.

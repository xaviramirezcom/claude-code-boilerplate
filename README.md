# claude-code-boilerplate

A **hardened Claude Code setup** you can drop into a repo so an AI coding agent
stays honest: it can't quietly weaken your tests, run destructive commands, or
skip the quality gate — and every change lands formatted, typed, and covered.

Clone it, copy a few folders into your project, and you get guardrails that hold
in three places: **at edit time** (Claude Code hooks), **at commit time**
(pre-commit), and **on the PR** (CI).

> Extracted from a production-style Django + Next.js project. The guardrail
> *machinery* is stack-agnostic; the example **rules, skills, pre-commit, and CI
> are flavored for a Django + Next.js monorepo** — swap the stack-specific
> commands for yours (see [Adapting to your stack](#adapting-to-your-stack)).

## What's inside

```
.claude/
  settings.json          permissions (allow/deny/ask) + the hook wiring
  settings.local.json.example   template for per-machine overrides (gitignored)
  hooks/
    block-dangerous.sh    PreToolUse(Bash): blocks rm -rf, force-push, secret
                          exfiltration, --no-verify, pytest --no-cov, …
    guard-tests.sh        PreToolUse(Edit/Write): blocks test-integrity gaming —
                          new skip/only/xfail markers, type/lint suppressions,
                          removed assertions, coverage-threshold edits
    format-file.sh        PostToolUse(Edit/Write): auto-formats the file just written
    quality-gate.sh       Stop: reminds Claude of the definition-of-done when
                          source changed
  commands/verify.md      /verify — run the full gate and report pass/fail
  agents/code-reviewer.md a read-only reviewer subagent (diff → prioritized findings)
  rules/                  path-scoped conventions (auto-load on matching files)*
  skills/                 reusable workflows: /spec-implement, /test-driven,
                          /integration-test, /conventional-commit, …*
.githooks/pre-commit      fast local gate: lint · format · arch · tests +
                          a staged-test skip-marker block*
examples/ci.yml           the full lint/type/test gate to copy into your
                          project's .github/workflows/ (Django + Next.js example)*
.github/workflows/ci.yml  self-validation for THIS repo only (the shipped hook
                          scripts parse; settings.json is valid JSON)
CLAUDE.md                 project-memory template (golden rules + test contract)

*  = contains Django + Next.js specifics — adapt to your stack.
```

## Why it works: guardrails in three places

- **Edit time — Claude Code hooks.** `guard-tests.sh` inspects each proposed
  edit and **blocks** it (exit 2) if it introduces a `skip`/`xfail`/`.only`
  marker, a `# type: ignore`/`@ts-ignore`/`eslint-disable`, removes assertions
  from a test, or touches a coverage threshold. `block-dangerous.sh` refuses
  destructive shell commands and attempts to bypass the gate. Writing *new*
  tests passes cleanly — you can only ever make the suite stronger.
- **Commit time — `.githooks/pre-commit`.** Runs lint, format, architecture
  boundaries, and the tests before a commit is allowed, and refuses commits that
  stage skipped/focused tests. `--no-verify` is separately blocked by the hook
  above, so the agent can't route around it.
- **PR time — `.github/workflows/ci.yml`.** The same gate runs on GitHub, on the
  tests exactly as committed. Local hooks make cheating hard; CI makes it
  visible — the green/red check is what a reviewer sees.

The through-line: **a failing test means the code is wrong, not the test.** The
agent's only path to green is to fix the implementation.

## Quick start

From your project root:

```bash
# 1. Copy the guardrails in (adjust paths to taste)
cp -R path/to/claude-code-boilerplate/.claude          .
cp -R path/to/claude-code-boilerplate/.githooks        .
cp    path/to/claude-code-boilerplate/CLAUDE.md        .
# the CI workflow is an example (Django+Next) — copy it into your workflows dir:
mkdir -p .github/workflows
cp    path/to/claude-code-boilerplate/examples/ci.yml  .github/workflows/ci.yml

# 2. Enable the local pre-commit hook (once per clone)
git config core.hooksPath .githooks

# 3. Make the hook scripts executable
chmod +x .claude/hooks/*.sh .githooks/pre-commit
```

Then **edit `CLAUDE.md`** (fill the `<< … >>` placeholders) and **`.claude/settings.json`**
(the `permissions` allow/deny/ask lists) for your stack, and point the commands
in `.claude/commands/verify.md`, `.githooks/pre-commit`, and
`.github/workflows/ci.yml` at your real lint/type/test commands.

## Adapting to your stack

The reusable core needs no changes: `block-dangerous.sh`, `guard-tests.sh`,
`format-file.sh` (handles Python + JS/TS out of the box), the hook wiring in
`settings.json`, and the golden rules + test contract in `CLAUDE.md`.

Swap these for your stack:

- **`.githooks/pre-commit`** and **`examples/ci.yml`** — replace the
  `ruff` / `mypy` / `lint-imports` / `pytest` and `npm run …` steps with yours.
- **`.claude/commands/verify.md`** — list your actual gate commands.
- **`.claude/rules/`** — the Django/Next conventions are examples; write rules
  for your architecture (each file's front-matter `paths:` globs decide when it
  loads).
- **`.claude/skills/`** — keep the generic ones (`test-driven`,
  `integration-test`, `conventional-commit`); replace the stack-specific ones
  (`django-endpoint`, `react-component`, `spec-implement`).
- **`.claude/settings.json`** — tighten the `permissions` to your commands and paths.

## License

MIT.

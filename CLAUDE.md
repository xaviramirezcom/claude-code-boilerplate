# CLAUDE.md — project memory (template)

This file is loaded into Claude Code at the start of every session. Keep it
short, specific, and verifiable. Reference material lives in `.claude/skills/`
and path-scoped conventions in `.claude/rules/` so this file stays lean.

> **Customize the `<< … >>` placeholders below for your project, then delete
> this note.** The golden rules, the test contract, and the definition of done
> are the reusable core — keep them.

## What we're building

<< One paragraph: what this project is, the stack, and the repo layout.
   e.g. "A <thing> built with <language/framework>, <db>, deployed on <host>." >>

## Golden rules

1. **Tests are not optional.** New behavior ships with tests in the same change,
   and the suite stays green (with a coverage floor). If you add behavior
   without a test, you are not done.
2. **Tests are a contract.** A failing test means the CODE is wrong, not the
   test. To make a test pass you change the implementation — never weaken the
   test. Specifically, NEVER: delete or comment out a test; add
   `@pytest.mark.skip`/`xfail`/`.only`/`it.skip`; loosen or remove an assertion;
   replace the thing under test with a mock; add `# type: ignore`/`@ts-ignore`/
   `eslint-disable` to silence an error; or lower a coverage threshold. These are
   blocked by the `guard-tests` hook and by CI. If one seems truly warranted,
   stop and ask the human to make that change.
3. **Small, reviewable changes.** Prefer a working vertical slice (with tests at
   each layer) over broad half-finished layers.
4. **Type everything.** No untyped public functions; type checks must pass. Don't
   silence the type checker — fix the types.
5. **Keep secrets out of git.** Never read or write `.env*` files or hardcode
   credentials. Use `.env.example` with placeholders.
6. **Respect the architecture boundaries.** << Name your dependency rule and how
   it's enforced, e.g. import-linter / dependency-cruiser. >> A violation fails
   the build.

## Commands (source of truth — keep these working)

```bash
<< install >>
<< lint + format >>
<< type check >>
<< tests + coverage >>
```

Run the whole gate with `/verify`.

## Definition of done for any task

- [ ] Code compiles / type-checks with zero errors.
- [ ] Linter and formatter are clean.
- [ ] New behavior is covered by tests, and the full suite passes.
- [ ] No secrets, no debug prints / `console.log` left behind.
- [ ] Public-facing changes reflected in the README if relevant.

## Detailed conventions

Path-scoped rules load automatically when you touch matching files (see
`.claude/rules/`). Reusable workflows are skills (`.claude/skills/`), invoked as
`/spec-implement`, `/test-driven`, `/verify`, etc.

> The `.claude/rules/`, `.claude/skills/`, `.githooks/pre-commit`, and
> `.github/workflows/ci.yml` shipped here are a **worked example for a
> Django + Next.js monorepo** (DDD/hexagonal backend, Feature-Sliced frontend).
> Swap the stack-specific commands and rules for yours; the hooks, the test
> contract, and the CI shape are the reusable part. See `README.md`.

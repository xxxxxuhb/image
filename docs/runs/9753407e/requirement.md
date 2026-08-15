# Requirement — Run 9753407e

## Metadata

| Field | Value |
|-------|-------|
| Run ID | 9753407e |
| Studio run | 4519ce9989244b29 |
| Work order | 测试环境 (wo-mstq3o1g) |
| Studio project | img-test |
| Repository | `img` (`C:\Users\007064\AgentStudio\img-test\img`) |
| Release target | staging |
| Production | disabled |
| Human feedback | (none) |

## Raw requirement

> 项目新建一个 test.md，写入内容 testtest

## Clarified requirement

Add a single new markdown file named `test.md` at the **repository root** of the `img` repo. The file must contain the literal text `testtest` and nothing else beyond optional line-ending normalization by the editor.

This ticket is scoped to the test/staging delivery path (work order 测试环境). It validates the multi-agent pipeline end-to-end with a minimal, verifiable file change. No application logic, build tooling, or deployment scripts are in scope.

## Repository context

Current repo root contents relevant to this change:

| Path | Role |
|------|------|
| `AGENTS.md` | Pipeline / Bridge configuration (do not modify for this ticket unless orchestration requires it) |
| `docs/` | Run artifacts and documentation |
| `log.png` | Existing asset (must remain unchanged) |
| `test.md` | **Does not exist yet** — to be created by dev stage |

Project config has empty `install`, `test`, `lint`, `deploy_staging`, and `smoke_staging` commands. Verification will be manual.

## In scope

- Create `test.md` at repo root with content `testtest`.

## Out of scope

- Changes to `log.png`, `AGENTS.md`, or any file under `.git/`
- Application or image-processing logic (repo has no app source beyond assets/docs)
- Production release (disabled)
- Automated test/lint/deploy execution (commands not configured)
- Pipeline artifact files other than this requirement document (owned by respective agents)

## Acceptance criteria

All criteria must pass in **this repository** before the dev stage is considered complete:

1. **File exists:** `test.md` is present at `C:\Users\007064\AgentStudio\img-test\img\test.md` (repo root, not under `docs/`).
2. **Content:** File body is exactly the eight characters `testtest` with no leading/trailing whitespace or additional lines. A single trailing newline at EOF is acceptable if the editor adds it automatically; content must not include BOM or extra bytes.
3. **Isolation:** Git diff for the dev change set includes only the new `test.md` (plus any pipeline docs written by non-dev agents). Existing files (`log.png`, `AGENTS.md`, etc.) are unchanged.
4. **Forbidden paths:** No writes under `.git/`.
5. **Staging readiness:** Change is documentable for staging release notes; no production deploy is required or expected.

## Verification (for downstream test agent)

```powershell
Test-Path "C:\Users\007064\AgentStudio\img-test\img\test.md"
Get-Content "C:\Users\007064\AgentStudio\img-test\img\test.md" -Raw
```

Expected raw content: `testtest` (optional single `\n` at end only).

## Constraints

- Requirement agent does **not** modify business/source deliverables; `test.md` creation is delegated to the **dev** agent after human approval.
- Human approval required at each pipeline stage (`require_human_approval_each_stage: true`).
- Forbidden paths: `.git/`

## Open questions

| # | Question | Default assumption if unanswered |
|---|----------|----------------------------------|
| 1 | Should `test.md` live at repo root or under a subdirectory (e.g. `docs/`)? | **Repo root** — raw text says “项目新建”, and Bridge routed to this repo root. |
| 2 | Is a trailing newline at EOF required or forbidden? | **Optional** — accept editor-default single newline; reject extra blank lines or spaces. |
| 3 | Should `test.md` be committed in the same run or left unstaged? | **Commit when user/pipeline requests** — not specified in work order; dev/review document git state. |
| 4 | Is UTF-8 encoding explicitly required? | **Yes (implicit)** — use UTF-8 without BOM unless project standard says otherwise. |

## Handoff

- **Next stage:** Human approval of this document and `plan.md`, then **dev** creates `test.md`.
- **Blocked on:** Open questions 1–2 only if stakeholders disagree with default assumptions above.

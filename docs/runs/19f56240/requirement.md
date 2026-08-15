# Requirement — Run 19f56240

## Metadata

| Field | Value |
|-------|-------|
| Run ID | 19f56240 |
| Studio run | a410ddd548b34649 |
| Work order | 测试qoder (wo-mstt4ged) |
| Studio project | img-test |
| Repository | `img` (`C:\Users\007064\AgentStudio\img-test\img`) |
| Release target | staging |
| Production | disabled |
| Human feedback | (none) |

## Raw requirement

> 【工单】测试qoder (wo-mstt4ged)
> 【Studio run】a410ddd548b34649
> 【Studio 项目】img-test
> 新建test-qoder.md 内容增加 测试qoder

## Clarified requirement

Add a single new markdown file named `test-qoder.md` at the **repository root** of the `img` repo. The file must contain the literal text `测试qoder` and nothing else beyond optional line-ending normalization by the editor.

This ticket is scoped to the test/staging delivery path (work order 测试qoder). It validates the multi-agent pipeline end-to-end with a minimal, verifiable file change. No application logic, build tooling, or deployment scripts are in scope.

## Repository context

Current repo root contents relevant to this change:

| Path | Role |
|------|------|
| `AGENTS.md` | Pipeline / Bridge configuration (do not modify for this ticket unless orchestration requires it) |
| `docs/` | Run artifacts and documentation |
| `log.png` | Existing asset (must remain unchanged) |
| `test.md` | Existing file from prior run (must remain unchanged) |
| `test-qoder.md` | **Does not exist yet** — to be created by dev stage |

Project config has empty `install`, `test`, `lint`, `deploy_staging`, and `smoke_staging` commands. Verification will be manual.

## In scope

- Create `test-qoder.md` at repo root with content `测试qoder`.

## Out of scope

- Changes to `log.png`, `AGENTS.md`, `test.md`, or any file under `.git/`
- Application or image-processing logic (repo has no app source beyond assets/docs)
- Production release (disabled)
- Automated test/lint/deploy execution (commands not configured)
- Pipeline artifact files other than this requirement document (owned by respective agents)

## Acceptance criteria

All criteria must pass in **this repository** before the dev stage is considered complete:

1. **File exists:** `test-qoder.md` is present at `C:\Users\007064\AgentStudio\img-test\img\test-qoder.md` (repo root, not under `docs/`).
2. **Content:** File body is exactly the nine characters `测试qoder` with no leading/trailing whitespace or additional lines. A single trailing newline at EOF is acceptable if the editor adds it automatically; content must not include BOM or extra bytes.
3. **Isolation:** Git diff for the dev change set includes only the new `test-qoder.md` (plus any pipeline docs written by non-dev agents). Existing files (`log.png`, `AGENTS.md`, `test.md`, etc.) are unchanged.
4. **Forbidden paths:** No writes under `.git/`.
5. **Staging readiness:** Change is documentable for staging release notes; no production deploy is required or expected.

## Verification (for downstream test agent)

```powershell
Test-Path "C:\Users\007064\AgentStudio\img-test\img\test-qoder.md"
Get-Content "C:\Users\007064\AgentStudio\img-test\img\test-qoder.md" -Raw
```

Expected raw content: `测试qoder` (optional single `\n` at end only).

## Constraints

- Requirement agent does **not** modify business/source deliverables; `test-qoder.md` creation is delegated to the **dev** agent after human approval.
- Human approval required at each pipeline stage (`require_human_approval_each_stage: true`).
- Forbidden paths: `.git/`

## Open questions

| # | Question | Default assumption if unanswered |
|---|----------|----------------------------------|
| 1 | Should `test-qoder.md` live at repo root or under a subdirectory (e.g. `docs/`)? | **Repo root** — raw text says “新建test-qoder.md”, and Bridge routed to this repo root. |
| 2 | Is a trailing newline at EOF required or forbidden? | **Optional** — accept editor-default single newline; reject extra blank lines or spaces. |
| 3 | Should `test-qoder.md` be committed in the same run or left unstaged? | **Commit when user/pipeline requests** — not specified in work order; dev/review document git state. |
| 4 | Is UTF-8 encoding explicitly required? | **Yes (implicit)** — use UTF-8 without BOM unless project standard says otherwise. |

## Handoff

- **Next stage:** Human approval of this document and `plan.md`, then **dev** creates `test-qoder.md`.
- **Blocked on:** Open questions 1–2 only if stakeholders disagree with default assumptions above.

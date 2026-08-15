---
project:
  name: img
  repo_path: C:\Users\007064\AgentStudio\img-test\img
  default_branch: main
  role: docs

pipeline:
  runs_dir: docs/runs/{run_id}
  requirement_doc: docs/runs/{run_id}/requirement.md
  plan_doc: docs/runs/{run_id}/plan.md
  dev_summary: docs/runs/{run_id}/dev-summary.md
  review_doc: docs/runs/{run_id}/review-report.md
  test_report: docs/runs/{run_id}/test-report.md
  release_notes: docs/runs/{run_id}/release-notes-test.md
  status_doc: docs/runs/{run_id}/run-status.md

commands:
  install: ""
  test: ""
  lint: ""
  deploy_staging: ""
  smoke_staging: ""

release:
  target: staging
  production: disabled

constraints:
  require_human_approval_each_stage: true
  forbidden_paths:
    - .git/
---

# AGENTS

Auto-generated on Bridge for Studio project `img-test` / repo `img` (图片).

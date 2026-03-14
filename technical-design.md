# Technical Design: Agentic DevX

## Purpose

Provide a complete, tech-stack agnostic development environment that gives any project the full Agentic SDLC from day one. A developer clones the project, opens it in a DevContainer-capable editor, and immediately has: agent tooling, multi-layer code review, prompt/context engineering coaching, metrics tracking, quality gates, and structured workflows.

This extracts a reusable SDLC bootstrap, defined once and inherited by every project.

---

## Design Principles

### 1. Tech-Stack Agnostic

Nothing in this repo assumes Ruby, TypeScript, Python, or any specific language. Language-specific tools (RuboCop, ESLint, pytest) are the project's responsibility. The DevContainer provides the universal layer: mise, `.githooks/`, markdownlint, Claude Code, Graphite.

### 2. `mise` is the Universal Layer

| Concern | Traditional | mise |
|---------|------------|------|
| Runtime management | nvm, rbenv, pyenv | `mise install` — one tool for all runtimes |
| Task runner | npx, rake, make | `mise run` — universal task API |
| Tool installer | brew, apt, npm -g | `mise use` — declarative, version-pinned |
| Config file | `.nvmrc` + `.ruby-version` + `pyproject.toml` | `.mise.toml` — single source of truth |

### 3. Separation of Concerns: SDLC vs. App

| Owned by DevContainer (SDLC) | Owned by Project (App) |
|-------------------------------|----------------------|
| Claude Code, Graphite CLI, gh CLI | PostgreSQL, Redis, Elasticsearch |
| mise, `.githooks/`, markdownlint | Language runtimes (Ruby, Node, Python) |
| Claude Code hooks (PE/CE, metrics, journal) | App-specific quality gates (RuboCop, ESLint) |
| Base CLAUDE.md, issue/PR templates | Project CLAUDE.md, workspace CLAUDE.md files |
| Base CI workflow (Gemini review) | Extended CI (app tests, app linters, SARIF) |
| SDLC skills (`adx:` prefix) | Workspace skills (`mn:`, `bk:`, etc.) |

### 4. Self-Dependency Extraction Principle

An issue must never depend on infrastructure that IS its own deliverable. When that happens, extract the dependency as a separate issue. Stack the PRs with Graphite.

---

## Component Inventory

### Bootstrap (#1)

Delivers the complete SDLC scaffold in a single PR via a 13-step, 6-commit choreography:

- **`.githooks/`** — native git hooks (post-checkout, commit-msg, pre-commit). No lefthook, no commitlint. Pure shell scripts with zero dependencies.
- **Branch naming** — `type/issue-N-desc` validated on checkout via `.githooks/post-checkout`
- **Commit format** — `type(#N): message` validated via `.githooks/commit-msg` (shell script)
- **`.mise.toml`** — md linting/formatting tools, `setup` task sets `core.hooksPath`
- **DevContainer** — mise, Claude Code, Graphite CLI, gh CLI (runs `mise run setup` during build)
- **markdownlint + mdformat** — markdown quality gates (100 char/line)
- **CLAUDE.md** — base constitution with enforceable rules
- **Templates** — issue + PR templates
- **6 skills** — `/adx:draft-issue`, `/adx:submit-issue`, `/adx:start-issue`, `/adx:submit-pr`, `/adx:review-pr`, `/adx:post-merge`
- **CI** — `scripts/ci-review.sh` + `.github/workflows/ci-review.yml` (Gemini review)
- **Repo config** — `scripts/configure-repo.sh`. Executed before the first PR so the bootstrap PR validates the rules. Settings:
  - `allow_squash_merge`: true
  - `allow_merge_commit`: false
  - `allow_rebase_merge`: false
  - `delete_branch_on_merge`: true
  - Branch protection on `main`: enforce admins, require PRs (0 approvals), require `ci` status check (strict), no force push, no deletions

### PE/CE Coach Hook (#2)

- Fires: after each prompt submission
- Scores PE (16 techniques) and CE (15 techniques), 0-100
- Generates recommendations, stores lesson-learned entries
- Defines output contract consumed by #3
- PRECONDITIONS: #1

### Work Tracker + Journal (#3)

**Metrics DB:**
- `.claude/metrics.db` (SQLite) with 29-field schema
- Fields: session_id, prompt_content, pe_score, ce_score, pe/ce_recommendations, model_used, input/output tokens, estimated_cost_usd, tool_calls, files_read/modified, git_diff_lines, tests_passed, context_window_pct_used, wave, feature_area, task_type, outcome_quality
- PE/CE scores always populated (no nullable fields)

**Journal:**
- Entries: `id`, `content`, `type` (insight/reflection/reversal), `session_id`, `wave`, `status` (raw/drafted/published), `timestamp`
- PE/CE Coach lesson-learned patterns flag journal entries
- `triage-text.sh` for subagent self-triage

- PRECONDITIONS: #2

---

## Bootstrap Choreography (#1)

The bootstrap uses a 13-step, 6-commit choreography. Hooks are pure shell scripts with zero dependencies — they go first. The key constraint: **skills must exist before the DevContainer boundary**, so they're created early but committed later.

### Reading the table

- **Step** = execution order (`S` prefix in deps). **Commit** = git commit order (`C` prefix in deps).
- Steps without a commit are actions (file creation, testing) that produce no commit.
- `Depends on` uses `S` for step dependency and `C` for commit dependency.

### Choreography

| Step | Area | Model | Title | Depends on |
|------|------|-------|-------|------------|
| 1 | Init | Haiku | `git init` + `git config core.hooksPath .githooks` + clone wiki into `.wiki/` + `.gitignore` | — |
| 2 | Branch naming | Sonnet 200k | Create post-checkout hook + checkout branch `chore/1-bootstrap-choreography` (test: invalid name fails, valid passes) | S1 |
| 3 | Conventional commit | Sonnet 200k | Create commit-msg hook + **C1** — commit (test: invalid msg fails, valid passes). First commit includes `.gitignore` | S2 |
| 4 | Branch naming | Haiku | **C2** — Commit post-checkout hook | C1 |
| 5 | Md linting | Sonnet 200k | **C3** — `.mise.toml` (md linting/formatting only) + `.markdownlint.json` + `.mdformat.toml` + pre-commit hook | C2 |
| 6 | DevContainer | Opus 200k | **C4** — DevContainer (full setup/installation of dev tools + `mise run setup` sets `core.hooksPath`) | C3 |
| | DevContainer | — | **--- OPEN IN DEVCONTAINER (negative test post-checkout proves git hooks work inside the container) ---** | C4 |
| 7 | SDLC | Opus 1M | **C5** — CLAUDE.md + 6 skills + issue template + PR template (all md autoformatted by pre-commit; negative test commit-msg) | C4 |
| 8 | CI | Opus 200k | **C6** — `scripts/ci-review.sh` + `.github/workflows/ci-review.yml` + `scripts/configure-repo.sh` + run configure-repo (negative test: push to `main` → rejected) | C1 |
| 9 | SDLC | Sonnet 1M | `/adx:draft-issue` → `tmp/issues/01-bootstrap-choreography.md` | S8 |
| 10 | SDLC | Sonnet 200k | `/adx:submit-issue 01` → GitHub issue #1 (skill asks for human approval before publishing) | S9 |
| 11 | PR | Sonnet 200k | `/adx:submit-pr` (`gt create` + `gt submit`, handles `gt sync`/`gt restack` concerns) | C6 |
| 12 | PR | Sonnet 200k | Negative testing: failing CI → blocks merge; only squash merge available | S11 |
| 13 | Review | Sonnet 1M | `/adx:review-pr` → 3-layer review (`/review`, PAL cross-model, CI script), each posting output + accepted/dismissed reasoning as PR comments | S12 |

### Commit Summary

```
C1: .githooks/commit-msg + .gitignore
C2: .githooks/post-checkout
C3: .mise.toml + .markdownlint.json + .mdformat.toml + .githooks/pre-commit
C4: .devcontainer/*
C5: CLAUDE.md + 6 skills + issue template + PR template
C6: scripts/ci-review.sh + .github/workflows/ci-review.yml + scripts/configure-repo.sh
```

### Key Properties

- **Hooks first, no dependencies**: Post-checkout and commit-msg hooks are pure shell scripts with zero deps — they go first
- **No manual `core.hooksPath`**: Set during step 1 as part of init, before any checkout
- **mise `setup` task**: `.mise.toml` includes a `setup` task for DevContainer build-time use
- **Markdown tooling before any `.md` files**: Linting installed at C3 so C5 (all markdown) is validated on commit
- **Single SDLC commit (C5)**: CLAUDE.md + all 6 skills + templates in one commit — they form a coherent unit covering the full SDLC
- **Issue workflow split**: `/adx:draft-issue` (synthesis → `tmp/issues/NN.md`) + `/adx:submit-issue` (human approval → GitHub)
- **`/adx:start-issue`** replaces `/adx:worktree` (ties to issue number, clearer intent)
- **`/adx:submit-pr`** encapsulates Graphite workflow (`gt create` + `gt submit`, handles `gt sync`/`gt restack`)
- **Negative testing**: Steps 2, 3, 7, 8, and 12 include deliberate failure tests to validate hooks, repo settings, and CI enforcement
- **6 skills**: `draft-issue`, `submit-issue`, `start-issue`, `submit-pr`, `review-pr`, `post-merge`
- `.githooks/commit-msg` validates its own commit (C1)
- `.githooks/post-checkout` validates its own branch checkout (S2)
- Markdownlint lints the CLAUDE.md and templates it enables (C3 → C5)
- `/adx:review-pr` executes the review workflow it defines (S13)
- CI review script reviews its own PR locally (C6 → S13)
- **Repo config self-verified**: `scripts/configure-repo.sh` runs at S8, then S8 and S12 validate with negative tests (push to main rejected, failing CI blocks merge, only squash merge available) — the bootstrap PR itself is subject to these rules
- **Single DevContainer boundary**: one restart after C4 verifies hooks inside the container, activates skills, and continues with SDLC + CI + repo config

---

## Acceptance Criteria

### Bootstrap (#1)

- `/adx:review-pr` works end-to-end
- PR comments posted: `/review` output, PAL cross-model review, `scripts/ci-review.sh` output — each with accepted/dismissed reasoning
- `devcontainer build` succeeds
- `claude --version`, `gt --help`, `mise --version`, `gh auth status` pass inside container
- All enforcement tools self-validate within the bootstrap PR
- Repo settings verified with negative tests: push to `main` rejected, failing CI blocks merge, only squash merge available
- `/adx:draft-issue` produces valid issue markdown
- `/adx:submit-issue` publishes to GitHub (after human approval)
- `/adx:submit-pr` submits via Graphite

### Repo-Level (all issues complete)

1. `devcontainer build` succeeds
2. `claude --version`, `gt --help`, `mise --version` pass inside container
3. `.githooks/` hooks fire on git lifecycle events (pre-commit, commit-msg, post-checkout)
4. Multi-layer review fires on every PR
5. PE/CE coaching scores every prompt
6. Metrics DB records every interaction
7. Agent journal captures insights
8. Branch protection blocks direct pushes to `main`
9. All skills functional
10. All dependencies pinned to resolved `x.x.x` versions
11. A project can clone this, add a `docker-compose.yml`, and have the full SDLC active

---

## Reference Implementations

- **DevContainer:** `the-agentic-engineer/.devcontainer/` (check-auth.sh, install-tools.sh, link-claude-config.sh, devcontainer.json)
- **Review skill:** `sass-lint/.claude/skills/review-pr/SKILL.md` (5-phase pattern: AC verification, PAL codereview, Graphite submission, CI monitoring, evidence-based triage, human handoff)
- **Hooks:** `the-agentic-engineer/.claude/hooks/` (triage-quotes.sh for subagent self-triage)

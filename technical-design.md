# Technical Design: Agentic DevX

## Purpose

Provide a complete, tech-stack agnostic development environment that gives any project the full Agentic SDLC from day one. A developer clones the project, opens it in a DevContainer-capable editor, and immediately has: agent tooling, multi-layer code review, prompt/context engineering coaching, metrics tracking, quality gates, and structured workflows.

No project should bootstrap its own SDLC. That infrastructure is extracted here, once, and inherited everywhere.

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

Delivers the complete SDLC scaffold in a single PR via a 15-step, 7-commit choreography:

- **`.githooks/`** — native git hooks (post-checkout, commit-msg, pre-commit). No lefthook, no commitlint. Pure shell scripts with zero dependencies.
- **Branch naming** — `type/issue-N-desc` validated on checkout via `.githooks/post-checkout`
- **Commit format** — `type(#N): message` validated via `.githooks/commit-msg` (shell script)
- **`.mise.toml`** — `setup` task sets `core.hooksPath`, used by DevContainer build
- **DevContainer** — mise, Claude Code, Graphite CLI, gh CLI (runs `mise run setup` during build)
- **markdownlint + mdformat** — markdown quality gates (100 char/line)
- **CLAUDE.md** — base constitution with enforceable rules
- **Templates** — issue + PR templates
- **5 skills** — `/adx:draft-issue`, `/adx:submit-issue`, `/adx:start-issue`, `/adx:review-pr`, `/adx:post-merge`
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

The bootstrap uses a 17-step, 8-commit choreography. Hooks are pure shell scripts with zero dependencies — they go first. The key constraint: **skills must exist before the session restart boundary**, so they're created early but committed later.

### Reading the table

- **Step** = execution order (`S` prefix in deps). **Commit** = git commit order (`C` prefix in deps).
- Steps without a commit are actions (file creation, testing) that produce no commit.
- `Depends on` uses `S` for step dependency and `C` for commit dependency.

### Choreography

| Step | Title | Depends on |
|------|-------|------------|
| 0 | `git init` + `git config core.hooksPath .githooks` + clone wiki into `.wiki/` | — |
| 1 | Create post-checkout hook | S0 |
| 2 | Checkout branch `chore/1-bootstrap-choreography` (test: invalid name fails, valid passes) | S1 |
| 3 | Create commit-msg hook | S2 |
| 4 | **C1** — Commit commit-msg hook (test: invalid msg fails, valid passes) | S3 |
| 5 | **C2** — Commit post-checkout hook | C1 |
| 6 | **C3** — Commit `.gitignore` + `.mise.toml` (`setup` task sets `core.hooksPath`) | C2 |
| 7 | **C4** — Commit DevContainer (runs `mise run setup` during build) | C3 |
| 8 | **C5** — Commit markdown linting + mdformat (100 char/line) + pre-commit hook | C3 |
| 9 | **C6** — Commit CLAUDE.md + all 5 skills + issue template + PR template | C5 |
| | **--- OPEN IN DEVCONTAINER (verify `core.hooksPath` set + negative test post-checkout and commit-msg hooks inside DevContainer + activate skills) ---** | C6 |
| 10 | **C7** — Commit CI review pipeline (`scripts/ci-review.sh` + `.github/workflows/ci-review.yml`) | C1 |
| 11 | **C8** — Commit `scripts/configure-repo.sh` (squash-only merge, delete branch on merge, branch protection with required CI checks) | C1 |
| 12 | Run `scripts/configure-repo.sh` — configure repo settings | C8 |
| 13 | Negative testing: push to `main` → rejected; failing CI check → blocks merge; only squash merge available | S12 |
| 14 | `/adx:draft-issue` → `tmp/issues/01-bootstrap-choreography.md` (review draft) | S13 |
| 15 | `/adx:submit-issue 01` → GitHub issue #1 | S14 |
| 16 | `gt create` + `gt submit` (Graphite stack + submit, never raw git push) | C8 |
| 17 | `/adx:review-pr` → 3-layer review (`/review`, PAL cross-model, CI script), each posting output + accepted/dismissed reasoning as PR comments | S16 |

### Commit Summary

```
C1: .githooks/commit-msg
C2: .githooks/post-checkout
C3: .gitignore + .mise.toml (setup task sets core.hooksPath)
C4: .devcontainer/* (runs mise setup during build)
C5: .markdownlint.json + .mdformat.toml + .githooks/pre-commit
C6: CLAUDE.md + 5 skills + issue template + PR template
C7: scripts/ci-review.sh + .github/workflows/ci-review.yml
C8: scripts/configure-repo.sh
```

### Key Properties

- **Hooks first, no dependencies**: Post-checkout and commit-msg hooks are pure shell scripts with zero deps — they go first
- **No manual `core.hooksPath`**: Set during step 0 as part of init, before any checkout
- **mise `setup` task**: `.mise.toml` includes a `setup` task for DevContainer build-time use
- **Markdown tooling before any `.md` files**: Linting installed at C5 so C6 (all markdown) is validated on commit
- **Single SDLC commit (C6)**: CLAUDE.md + all 5 skills + templates in one commit — they form a coherent unit covering the full SDLC
- **Issue workflow split**: `/adx:draft-issue` (synthesis → `tmp/issues/NN.md`) + `/adx:submit-issue` (publish → GitHub)
- **`/adx:start-issue`** replaces `/adx:worktree` (ties to issue number, clearer intent)
- **Negative testing**: Steps 2, 4, and 13 include deliberate failure tests to validate hooks and repo settings
- **5 skills**: `draft-issue`, `submit-issue`, `start-issue`, `review-pr`, `post-merge`
- `.githooks/commit-msg` validates its own commit (C1)
- `.githooks/post-checkout` validates its own branch checkout (S2)
- Markdownlint lints the CLAUDE.md and templates it enables (C5 → C6)
- `/adx:review-pr` executes the review workflow it defines (S17)
- CI review script reviews its own PR locally (C7 → S17)
- **Repo config self-verified**: `scripts/configure-repo.sh` runs at S12, then S13 validates with negative tests (push to main rejected, failing CI blocks merge, only squash merge available) — the bootstrap PR itself is subject to these rules
- **Single DevContainer boundary**: one restart after C6 verifies hooks inside the container, activates skills, and continues with CI + repo config
- Graphite manages PR submission (`gt create` + `gt submit`, never raw `git push`)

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
- `/adx:submit-issue` publishes to GitHub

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

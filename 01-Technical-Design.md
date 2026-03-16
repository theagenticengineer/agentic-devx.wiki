# Technical Design: Agentic DevX

## Getting Started

Clone the wiki, then run the bootstrap plan:

```bash
git clone <wiki-clone-url> .wiki
claude "plan bootstrap of @.wiki/technical-design.md"
```

---

## Agent Scope

This document and the three wiki files it references are the **complete and sufficient context**
for planning and executing any work described here. No other files, codebases, URLs, or external
context are needed or permitted.

**Allowed context** (read these; read nothing else):

- `.wiki/technical-design.md` — this file
- `.wiki/01A-DevContainer.md` — referenced by [[DevContainer|01A-DevContainer]] (includes session sync design)
- `.wiki/01C-SDLC-Skills.md` — referenced by [[SDLC Skills|01C-SDLC-Skills]]

**Script rule — non-negotiable:**

All shell scripts and JSON configs in the wiki pages (`devcontainer.json`, `install-tools.sh`,
`link-claude-config.sh`, `check-auth.sh`) are **already tested and validated**. Copy them
**verbatim** — do not rewrite, adapt, or "improve" them. When the wiki provides exact file
content, that content is authoritative. Never write these from scratch.

**Prohibited**:

- Reading files outside `.wiki/` to inform planning decisions
- Fetching external URLs, documentation, or package references
- Injecting context from the host codebase, prior sessions, or other projects
- Expanding scope based on inferred requirements not stated in these four files
- Rewriting or adapting any script that already has exact content in the wiki

If information needed to complete a planning step is absent from these files, stop and flag the
gap explicitly. Do not fill gaps by reading outside this boundary.

---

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
- **`.mise.toml`** — grows across commits: C3 adds tools + `lint` + `setup` tasks,
  C6 adds `review` and `test` tasks; inheriting projects extend by adding tasks to their own `.mise.toml`
- **DevContainer** — mise, Claude Code, Graphite CLI, gh CLI. See [[DevContainer|01A-DevContainer]].
- **markdownlint + mdformat** — markdown quality gates (100 char/line)
- **CLAUDE.md** — base constitution with enforceable rules
- **Templates** — issue + PR templates
- **6 skills** — `adx:draft-issue`, `adx:submit-issue`, `adx:start-issue`, `adx:submit-pr`,
  `adx:review-pr`, `adx:post-merge`. See [[SDLC Skills|01C-SDLC-Skills]].
- **CI** — `scripts/ci-review.sh` + `.github/workflows/ci-review.yml` (Gemini review)
- **Repo config** — `scripts/configure-repo.sh`. Executed before the first PR so the bootstrap PR validates the rules. Settings:
  - `allow_squash_merge`: true
  - `allow_merge_commit`: false
  - `allow_rebase_merge`: false
  - `delete_branch_on_merge`: true
  - Branch protection on `main`: enforce admins, require PRs (0 approvals), require status checks `ci-lint`, `ci-test`, `ci-review` (strict), no force push, no deletions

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

### Bootstrap Commit Strategy

During bootstrap, **C1–C4 land directly on `main`**. This is necessary because:

1. VS Code looks for `.devcontainer/` at the root of the folder you open — not inside a worktree
2. Linked worktrees cannot be opened in DevContainer: the worktree's `.git` pointer references a
   host path that does not exist inside the container

**Phase 1 — host, before DevContainer (S1–S6):** commit C1–C4 directly on `main`.\
**Phase 2 — branch surgery (S6.17–S6.20):** after `/resume` inside the DevContainer,
cherry-pick C1–C4 onto the feature branch, keep `main` unchanged, switch to worktree,
verify PAL MCP.\
**Phase 3 — inside DevContainer, from worktree (S7–S8):** commit C5–C6 on the feature
branch. The PR contains all 6 commits.

`main` is **not** reset during branch surgery. C1–C4 stay on `main` so that git hooks
(commit-msg, pre-commit, post-checkout) remain functional throughout development.
The reset happens later, at S10.9 (immediately before `/adx:submit-pr`), once all
commits and hook testing are complete. This allows `gt sync` to work because local
and remote `main` are back in sync.

The S2 worktree creation is used **only to test** the post-checkout hook. No commits are made
from the worktree until Phase 2 completes.

### Push Discipline

Do not push to the remote unless a choreography step explicitly mandates it. The only
permitted push during Phase 1 is:

- **S1.2.5** — `git push --force origin HEAD:main` (creates the remote branch; required for
  branch protection in S8)

All subsequent pushes happen through `gt submit` (S11.3), after CI is configured (S8) and
branch protection is active. Pushing `main` after C2, C3, or C4 bypasses the protection rules
that the bootstrap itself is meant to establish — do not push defensively "just in case".

---

### Permission Pre-seed

Before starting the choreography, create `.claude/settings.local.json` so the
agent can run common commands without manual approval on every step:

```json
{
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(gh:*)",
      "Bash(gt:*)",
      "Bash(mise:*)",
      "Bash(claude:*)",
      "Bash(chmod:*)",
      "Bash(mkdir:*)",
      "Bash(rm:*)",
      "Bash(cd:*)",
      "Bash(curl:*)",
      "Bash(echo:*)",
      "Bash(printf:*)",
      "Bash(bash:*)",
      "Bash(awk:*)",
      "Bash(which:*)",
      "Bash(alias:*)",
      "Read(//home/vscode/**)",
      "WebSearch",
      "WebFetch(domain:raw.githubusercontent.com)",
      "WebFetch(domain:github.com)",
      "WebFetch(domain:containers.dev)"
    ]
  }
}
```

This file is `.gitignore`-safe (not committed) and local to each developer.

---

### Choreography

IMPORTANT: Enter plan mode before start orchestrating the choreography below.

| Step | Area | Model | Title | Depends on |
|------|------|-------|-------|------------|
| 1 | Init | Haiku | Initial setup | plan mode is active |
| 1.1 | Init | Haiku | Create placeholder issue #1 if it doesn't exist: `gh issue create --title "Bootstrap SDLC scaffold" --body "Placeholder"` | S1 |
| 1.2 | Reset | Haiku | Reset remote to clean state | S1.1 |
| 1.2.1 | Reset | Haiku | `git init` | S1.2 |
| 1.2.2 | Reset | Haiku | `git remote add origin <url>` | S1.2.1 |
| 1.2.3 | Reset | Haiku | Create `.gitignore` (entries: `.wiki`, `tmp/`, `.worktrees`) + `git add .gitignore` | S1.2.2 |
| 1.2.4 | Reset | Haiku | `git commit -m "chore(#1): init repository"` — initial commit required so `post-checkout` fires in S2 | S1.2.3 |
| 1.2.5 | Reset | Haiku | `git push --force origin HEAD:main` — wipe remote history | S1.2.4 |
| 1.3 | Init | Haiku | `git config core.hooksPath "$(pwd)/.githooks"` (absolute path) | S1.2.5 |
| 2 | Branch naming | Sonnet 200k | Create `.githooks/post-checkout` hook. Rule 2 `case` pattern must use trailing `/`: `"${WORKTREES_DIR}/"*` | S1.2.4 |
| 2.1 | Branch naming | Sonnet 200k | Hook enforces: worktree-only (no direct checkout) | S2 |
| 2.2 | Branch naming | Sonnet 200k | Hook enforces: worktrees must be inside `.worktrees/` (case match uses trailing `/` for safety) | S2 |
| 2.3 | Branch naming | Sonnet 200k | Hook enforces: branch name matches `^(main\|(feat\|fix\|chore\|docs\|refactor\|test)/[0-9]+-[a-z0-9-]+)$` | S2 |
| 2.4 | Branch naming | Sonnet 200k | Hook self-cleans on failure (removes worktree + deletes branch) | S2 |
| 2.5 | Branch naming | Sonnet 200k | **STOP GATE** — NC-1: `git checkout -b feat/1-test` → exit 1, "Direct branch checkout is not allowed" | S2.4 |
| 2.6 | Branch naming | Sonnet 200k | **STOP GATE** — NC-2: `git worktree add /tmp/wt -b feat/1-test` → exit 1, "Worktrees must be created inside .worktrees/" | S2.4 |
| 2.7 | Branch naming | Sonnet 200k | **STOP GATE** — NC-3: `git worktree add .worktrees/x -b bad_name` → exit 1, "Invalid branch name" | S2.4 |
| 2.8 | Branch naming | Sonnet 200k | Positive test: `git worktree add .worktrees/chore/1-bootstrap-choreography -b chore/1-bootstrap-choreography` → exit 0 | S2.7 |
| 2.9 | Branch naming | — | **Worktree is for hook testing only** — all commits go to `main` directly, until DevContainer is ready. The worktree will rebase the main commits and clear the main commits when the session is resumed inside the DevContainer. | S2.8 |
| 3 | Conventional commit | Sonnet 200k | Create `.githooks/commit-msg` hook validating `type(#N): message` (message ≥ 10 chars) | S2.9 |
| 3.1 | Conventional commit | Sonnet 200k | **STOP GATE** — `git commit --allow-empty -m "bad"` → exit 1, "Invalid commit message" | S3 |
| 3.2 | Conventional commit | Sonnet 200k | **STOP GATE** — no new commit in `git log --oneline` | S3.1 |
| 3.3 | Conventional commit | Sonnet 200k | **C1** — `git add .githooks/commit-msg` | S3.2 |
| 3.4 | Conventional commit | Sonnet 200k | `git commit -m "chore(#1): add commit-msg hook"` | S3.3 |
| 4 | Branch naming | Haiku | **C2** — `git add .githooks/post-checkout` | C1 |
| 4.1 | Branch naming | Haiku | `git commit -m "chore(#1): add post-checkout branch naming hook"` | S4 |
| 5 | Md linting | Sonnet 200k | Create `.mise.toml` — `[tools]` (markdownlint-cli2 pinned) + `[tasks.lint]` + `[tasks.setup]` (setup configures git hooks path) | C2 |
| 5.1 | Md linting | Sonnet 200k | Create `.markdownlint.yaml` (line-length 100) | S5 |
| 5.2 | Md linting | Sonnet 200k | Create `.mdformat.toml` (wrap 100) | S5 |
| 5.3 | Md linting | Sonnet 200k | Create `.githooks/pre-commit` (calls `mise run lint`) | S5 |
| 5.4 | Md linting | Sonnet 200k | `mise trust && mise install` | S5.3 |
| 5.5 | Md linting | Sonnet 200k | Verify: `mise exec -- markdownlint-cli2 --version` prints a version | S5.4 |
| 5.6 | Md linting | Sonnet 200k | **STOP GATE** — stage `.md` with line > 100 chars → `git commit` exits 1 with lint error | S5.5 |
| 5.7 | Md linting | Sonnet 200k | **STOP GATE** — fix the line → `git commit` succeeds | S5.6 |
| 5.8 | Md linting | Sonnet 200k | **C3** — `git add .mise.toml .markdownlint.yaml .mdformat.toml .githooks/pre-commit` | S5.7 |
| 5.9 | Md linting | Sonnet 200k | `git commit -m "chore(#1): add markdown linting and pre-commit hook"` | S5.8 |
| 6 | DevContainer | Opus 200k | Setup DevContainer — see [[DevContainer\|01A-DevContainer]] for exact script contents | C3 |
| 6.1 | DevContainer | Opus 200k | Create `.devcontainer/devcontainer.json` | S6 |
| 6.2 | DevContainer | Opus 200k | Create `.devcontainer/install-tools.sh` | S6 |
| 6.3 | DevContainer | Opus 200k | Create `.devcontainer/link-claude-config.sh` | S6 |
| 6.4 | DevContainer | Opus 200k | Create `.devcontainer/check-auth.sh` | S6 |
| 6.5 | DevContainer | Opus 200k | **C4** — `git add .devcontainer/` | S6.4 |
| 6.6 | DevContainer | Opus 200k | `git commit -m "chore(#1): add devcontainer"` | S6.5 |
| 6.7 | DevContainer | — | **STOP GATE** — open `agentic-devx/` (main repo root, not the worktree) in VS Code → Reopen in Container | C4 |
| 6.8 | DevContainer | — | Verify: `claude --version` works | S6.7 |
| 6.9 | DevContainer | — | Verify: `gt --help` works | S6.7 |
| 6.10 | DevContainer | — | Verify: `mise --version` works | S6.7 |
| 6.11 | DevContainer | — | Verify: `gh auth status` passes | S6.7 |
| 6.12 | DevContainer | — | Verify: `uvx --version` works (installed via `jsburckhardt/devcontainer-features/uv` feature) | S6.7 |
| 6.13 | DevContainer | — | Verify: `claude!` alias works | S6.7 |
| 6.14 | DevContainer | — | Verify: `/resume` lists current host session | S6.7 |
| 6.15 | DevContainer | — | Verify: session continues end-to-end (host → container → `/resume`) | S6.14 |
| 6.16 | DevContainer | — | `/resume` to continue from S6.17. Do NOT proceed until ALL S6 ACs pass. | S6.15 |
| 6.17 | Branch surgery | Haiku | Cherry-pick C1–C4 onto feature branch: `git cherry-pick <C1>..<C4>` from `chore/1-bootstrap-choreography` | S6.16 |
| 6.18 | Branch surgery | Haiku | Verify: `main` has C1–C4, feature branch has cherry-picked C1–C4 | S6.17 |
| 6.19 | Branch surgery | Haiku | `cd .worktrees/chore/1-bootstrap-choreography` — all remaining work happens from the feature branch worktree | S6.18 |
| 6.20 | PAL MCP | — | Verify PAL MCP server is connected: `mcp__pal__codereview` tool is available. Requires `uvx` (verified in S6.12). If PAL not configured, add to `~/.claude/.mcp.json` and restart Claude. Do NOT proceed to C5 until PAL is functional. | S6.19 |
| 7 | SDLC | Opus 1M | Create `CLAUDE.md` — copy verbatim from [[SDLC Skills\|01C-SDLC-Skills]] CLAUDE.md section | S6.20 |
| 7.1 | SDLC | Opus 1M | Create 6 skills in `.claude/skills/adx/`. Generate from [[SDLC Skills\|01C-SDLC-Skills]]. | S7 |
| 7.2 | SDLC | Opus 1M | Create `.github/ISSUE_TEMPLATE/issue.md` | S7 |
| 7.3 | SDLC | Opus 1M | Create `.github/pull_request_template.md` | S7 |
| 7.4 | SDLC | Opus 1M | **C5** — `git add CLAUDE.md .claude/skills/ .github/` | S7.3 |
| 7.5 | SDLC | Opus 1M | `git commit -m "chore(#1): add CLAUDE.md, SDLC skills, and issue/PR templates"` | S7.4 |
| 8 | CI | Opus 200k | Create `scripts/ci-review.sh` — must use `x-goog-api-key` header (not URL query param), must `exit 1` on missing `GEMINI_API_KEY` (fail-fast, don't hide bad state). Extract history sync Python into `.devcontainer/sync_history.py` and invoke from `link-claude-config.sh`. | C5 |
| 8.1 | CI | Opus 200k | Create `scripts/configure-repo.sh` — require all 3 checks: `ci-lint`, `ci-test`, `ci-review` | S8 |
| 8.2 | CI | Opus 200k | Create `.github/workflows/ci-lint.yml` (job name: `ci-lint`, `mise run lint`) — `branches: [main]` commented out | S8 |
| 8.3 | CI | Opus 200k | Create `.github/workflows/ci-review.yml` (job name: `ci-review`, `mise run review`) — `branches: [main]` commented out | S8 |
| 8.4 | CI | Opus 200k | Create `.github/workflows/ci-tests.yml` (job name: `ci-test`, `mise run test`, no-op placeholder) — `branches: [main]` commented out | S8 |
| 8.5 | CI | Opus 200k | Add `[tasks.review]` and `[tasks.test]` to `.mise.toml` | S8 |
| 8.6 | CI | Opus 200k | **C6** — `git add scripts/ .github/workflows/ .mise.toml` | S8.5 |
| 8.7 | CI | Opus 200k | `git commit -m "chore(#1): add CI workflows and repo configuration"` | S8.6 |
| 8.8 | CI | Opus 200k | Run `scripts/configure-repo.sh` (squash-only merge, branch protection on `main`) | C6 |
| 8.9 | CI | Opus 200k | **STOP GATE** — `git push origin main` → rejected with branch protection error | S8.8 |
| 9 | SDLC | Sonnet 1M | `/adx:draft-issue` → synthesize issue from context → `tmp/issues/<hash>-bootstrap-choreography.md` | S8.9 |
| 10 | SDLC | Sonnet 200k | `/adx:submit-issue` → detects issue #1 exists from branch name → human approval → updates issue #1 | S9 |
| 10.1 | SDLC | Sonnet 200k | `/adx:start-issue 1` → reads branch from issue | S10 |
| 10.2 | SDLC | Sonnet 200k | Suggest `/clear` (full context clear) | S10.1 |
| 10.3 | SDLC | Sonnet 200k | Create or resume worktree at `.worktrees/chore/1-bootstrap-choreography` | S10.2 |
| 10.4 | SDLC | Sonnet 200k | `gt track` — register branch with Graphite | S10.3 |
| 10.5 | SDLC | Sonnet 200k | Generate implementation plan from issue | S10.4 |
| 10.6 | SDLC | Sonnet 200k | Iterate plan with user until approved | S10.5 |
| 10.7 | SDLC | Sonnet 200k | Post approved plan as issue comment: `gh issue comment 1 --body "..."` | S10.6 |
| 10.8 | SDLC | Sonnet 200k | **STOP GATE** — verify plan comment exists: `gh issue view 1 --comments` | S10.7 |
| 10.9 | Main cleanup | Haiku | Reset local `main` to match remote: `git -C <main-root> reset --hard origin/main` — hooks no longer needed, enables `gt sync` | S10.8 |
| 11 | PR | Sonnet 200k | `/adx:submit-pr` | S10.9 |
| 11.1 | PR | Sonnet 200k | `gt sync` — pull latest from origin | S11 |
| 11.2 | PR | Sonnet 200k | `gt restack` if branch is stacked | S11.1 |
| 11.3 | PR | Sonnet 200k | `gt submit` — push branch and create/update PR | S11.2 |
| 11.4 | PR | Sonnet 200k | `gh pr edit --title "Closes #1: <description>"` | S11.3 |
| 11.5 | PR | Sonnet 200k | `gh pr edit --body "..."` (Summary + Test plan) | S11.4 |
| 12 | PR | Sonnet 200k | `/adx:review-pr` | S11.5 |
| 12.1 | Review | Sonnet 200k | **STOP GATE** — failing CI → merge button disabled | S12 |
| 12.2 | Review | Sonnet 200k | **STOP GATE** — passing CI → only "Squash and merge" available | S12.1 |
| 13 | Review | Sonnet 1M | Layer 1: `/review` (native Claude Code review) → fix or dismiss → post PR comment | S12.2 |
| 13.1 | Review | Sonnet 1M | Layer 2: `mcp__pal__codereview` (PAL cross-model) → fix or dismiss → post PR comment | S13 |
| 13.2 | Review | Sonnet 1M | Layer 3: `mise run review` (CI review script) → fix or dismiss → post PR comment | S13.1 |
| 13.3 | Review | Sonnet 1M | Acceptance criteria verification: `gh issue view 1` → check each AC → mark as checked in issue body, post summary as PR comment | S13.2 |
| 13.4 | CI finalize | Sonnet 1M | Uncomment `branches: [main]` in all 3 CI workflow files, amend C6, `gt submit` to push | S13.3 |
| 13.5 | Review | Sonnet 1M | Hand off to human for merge | S13.4 |
| 14 | Cleanup | Haiku | `/adx:post-merge` — after human merges the PR | S13.5 |
| 14.1 | Cleanup | Haiku | `gt sync` — pull the merge commit and update the stack | S14 |
| 14.2 | Cleanup | Haiku | `git worktree remove .worktrees/chore/1-bootstrap-choreography` | S14.1 |
| 14.3 | Cleanup | Haiku | `git branch -d chore/1-bootstrap-choreography` | S14.2 |
| 14.4 | Cleanup | Haiku | Delete issue draft from `tmp/issues/` | S14.3 |
| 14.5 | Cleanup | Haiku | Report completion: branch deleted, worktree removed, stack updated | S14.4 |

### Negative Test Acceptance Criteria

Each step with a negative test has a **STOP GATE** — do not proceed until all ACs pass.

#### S2 — Post-checkout hook

S1's initial commit establishes HEAD, enabling `git worktree add` to trigger the hook in S2.

This project uses **worktrees only** — no direct branch checkouts. All feature branches must be
created via `git worktree add .worktrees/<branch> -b <branch>` where the worktree path mirrors
the branch name exactly (e.g., branch `chore/1-bootstrap-choreography` → path
`.worktrees/chore/1-bootstrap-choreography`). The hook enforces three rules:

1. Non-`main` branches must be created as worktrees, not direct checkouts
2. Worktrees must live inside `.worktrees/` (relative to repo root)
3. Branch name must match `^(main|(feat|fix|chore|docs|refactor|test)/[0-9]+-[a-z0-9-]+)$`

The hook self-cleans on failure: removes the invalid worktree and deletes the branch before
exiting 1.

Test sequence:

1. `git checkout -b feat/1-test` — must fail (NC-1: direct checkout)
2. `git branch -D feat/1-test 2>/dev/null || true` — clean up
3. `git worktree add /tmp/wt-nc2 -b feat/1-test` — must fail (NC-2: outside `.worktrees/`)
4. `git worktree remove /tmp/wt-nc2 2>/dev/null; git branch -D feat/1-test 2>/dev/null || true` — clean up
5. `git worktree add .worktrees/chore/wt-nc3 -b bad_branch_name` — must fail (NC-3: invalid branch name)
6. `git worktree remove .worktrees/chore/wt-nc3 2>/dev/null; git branch -D bad_branch_name 2>/dev/null || true` — clean up
7. `git worktree add .worktrees/chore/1-bootstrap-choreography -b chore/1-bootstrap-choreography` — must succeed

**Negative AC** (ALL required — STOP if any fail):

- [ ] NC-1: `git checkout -b feat/1-test` exits **1**; stderr contains `"Direct branch checkout is not allowed"`
- [ ] NC-2: `git worktree add /tmp/wt-nc2 -b feat/1-test` exits **1**; stderr contains `"Worktrees must be created inside .worktrees/"`
- [ ] NC-3: `git worktree add .worktrees/chore/wt-nc3 -b bad_branch_name` exits **1**; stderr contains `"Invalid branch name"` and the required pattern

**Positive AC**:

- [ ] `git worktree add .worktrees/chore/1-bootstrap-choreography -b chore/1-bootstrap-choreography` exits **0**
- [ ] Worktree listed in `git worktree list`
- [ ] Directory `.worktrees/chore/1-bootstrap-choreography` exists

> **STOP GATE**: If any AC fails, debug the hook, fix it, re-run all ACs before proceeding.

---

#### S3 — Commit-msg hook (C1 validates itself)

Test sequence:

1. `git commit --allow-empty -m "bad commit message"` — must fail
2. `git commit -m "chore(#1): add commit-msg hook"` — must succeed

**Negative AC** (ALL required — STOP if any fail):

- [ ] Exit code **1** on invalid message
- [ ] stderr contains `"Invalid commit message"`
- [ ] stderr shows required format: `type(#N): message` (message ≥ 10 chars)
- [ ] No new commit in `git log --oneline`

**Positive AC**:

- [ ] Valid commit exits **0**
- [ ] Commit appears in `git log --oneline`

> **STOP GATE**: If any AC fails, debug the hook, fix it, re-run all ACs before proceeding.

---

#### S5 — Pre-commit markdown linting

**`.markdownlint.yaml` required structure:**

```yaml
default: true

MD013:
  line_length: 100
  heading_line_length: 100
  code_block_line_length: 100

# --- Disabled rules ---
# Add disabled here, with a comment explaining why the rule needed to be disabled.

# MD033: inline HTML is used in wiki-style links and badge images
MD033: false

# MD041: first line need not be h1 — skills and templates open with a purpose line,
# not a document title
MD041: false
```

**`[tasks.lint]` in `.mise.toml`** — ignores are passed as glob exclusions directly to the CLI:

```toml
[tasks.lint]
run = """
markdownlint-cli2             \
  --config .markdownlint.yaml \
  '**/*.md'                   \
  '!.wiki/**'                 \
  '!.worktrees/**'            \
  '!tmp/**'                   \
  '!node_modules/**'
"""
```

`.markdownlint.yaml` is the single source of truth for rules — picked up automatically by the
VS Code markdownlint extension and explicitly by the CLI via `--config`. No `.markdownlint-cli2.yaml`
is needed.

**Prerequisites** (MUST run before the test sequence — mise won't exec the linter without this):

```bash
mise trust && mise install
```

Verify: `mise exec -- markdownlint-cli2 --version` must print a version string.

Test sequence:

1. Stage a `.md` file containing a line > 100 characters → commit must fail
2. Fix the line → commit must succeed

**Negative AC** (ALL required — STOP if any fail):

- [ ] `git commit` exits **1**
- [ ] Output contains a markdownlint error referencing line length

**Positive AC**:

- [ ] Valid `.md` file commits successfully

> **STOP GATE**: If any AC fails, debug the hook/lint config, fix it, re-run all ACs before proceeding.

---

#### S6 — DevContainer STOP GATE

Open **`agentic-devx/` (the main repo root)** in VS Code → **Reopen in Container**. Do not open
the worktree directory (`.worktrees/chore/1-bootstrap-choreography`) — see the Known Gotcha below.

**Positive AC** (ALL required — STOP if any fail):

- [ ] `claude --version` works inside container
- [ ] `gt --help` works inside container
- [ ] `mise --version` works inside container
- [ ] `gh auth status` passes inside container
- [ ] `uvx --version` works inside container (installed via `jsburckhardt/devcontainer-features/uv` feature)
- [ ] `claude!` alias launches Claude with `--dangerously-skip-permissions`
- [ ] Host sessions visible: run `claude` inside container → `/resume` lists the current host session
- [ ] Session continues end-to-end: close host session → open DevContainer → run `claude` → `/resume` → session resumes from where it left off

> **STOP GATE**: If any AC fails, debug the relevant script (`install-tools.sh`, `link-claude-config.sh`), rebuild the
> container, and re-run all ACs before proceeding to S7.

---

#### S8 — Branch protection (after `scripts/configure-repo.sh` runs)

**Negative AC** (ALL required — STOP if any fail):

- [ ] `git push origin main` is rejected with a branch protection error (non-zero exit)

**Positive AC**:

- [ ] PR squash merge succeeds
- [ ] Merge-commit and rebase options are absent from the GitHub PR UI

> **STOP GATE**: If any AC fails, check repo settings, re-run `configure-repo.sh`.

---

#### S6.17–S6.20 — Branch surgery + PAL verification

After `/resume` inside the DevContainer and all S6 ACs pass, cherry-pick C1–C4 onto the feature
branch. Do **not** reset `main` here — keep C1–C4 on both branches so hooks remain functional
during development. `main` is reset later at S10.9, immediately before `/adx:submit-pr`.
After switching to the worktree, verify PAL MCP is connected before proceeding to C5.

**Prerequisites**: C1–C4 are on `main` (`git log --oneline` shows 4 commits above the initial
commit). DevContainer is running and all tools verified.

**Steps** (run inside the DevContainer):

1. Cherry-pick C1–C4 onto the feature branch:
   ```bash
   git checkout chore/1-bootstrap-choreography
   git cherry-pick <C1-sha> <C2-sha> <C3-sha> <C4-sha>
   ```
2. Switch to the feature branch worktree:
   ```bash
   cd .worktrees/chore/1-bootstrap-choreography
   ```

**Verification**:

```bash
git -C /workspaces/agentic-devx log --oneline          # main: C1–C4 + initial
git log --oneline                                        # cherry-picked C1–C4 + initial
git worktree list                                        # both worktrees listed
```

**Positive AC** (ALL required — STOP if any fail):

- [ ] `git log --oneline` on `main` shows C1–C4 above the initial commit
- [ ] `git log --oneline` on `chore/1-bootstrap-choreography` shows cherry-picked C1–C4
- [ ] Worktree at `.worktrees/chore/1-bootstrap-choreography` exists and is listed

> **STOP GATE**: If any AC fails, do not proceed to S7.

---

#### S12 — CI enforcement

**Negative AC** (ALL required — STOP if any fail):

- [ ] A commit that causes CI to fail results in the GitHub merge button being disabled

**Positive AC**:

- [ ] Passing CI enables merge; only **Squash and merge** is available

> **STOP GATE**: If any AC fails, check workflow config and branch protection required checks.

---

### Known Gotchas

#### ⚠️ DevContainer must be opened from the main repo root, not a worktree

VS Code looks for `.devcontainer/devcontainer.json` at the root of the folder you open. A linked
worktree lives at `.worktrees/<branch>/` and has its own working directory — VS Code cannot find
`.devcontainer/` there unless it was explicitly committed to that branch's root.

More critically, a linked worktree's `.git` file is a pointer to the host's git internals
(`<repo-root>/.git/worktrees/<name>`). Inside the container, that host path does not exist,
so `git` commands (including `git worktree list`) fail with `fatal: not a git repository`.

**Fix**: Always open `agentic-devx/` (the main repo root) in VS Code. During bootstrap, C4
commits `.devcontainer/` directly to `main`, so the main root always has the config file.

After S6.17–S6.20 (branch surgery), `main` keeps C1–C4 so `.devcontainer/` and `.githooks/`
remain tracked and functional throughout the process.

---

#### ⚠️ Session sync between host and container

Host and container see the repo at different paths, so Claude Code stores
sessions in different encoded directories. The `postStartCommand` syncs host
sessions into the container dir so `/resume` finds them.

**Back up before every rebuild:**

```bash
cp -r ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx/ \
      ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx.bak-$(date +%Y%m%d%H%M%S)/
```

Troubleshooting: **[[DevContainer Session Troubleshooting|01B-DevContainer-Session-Troubleshooting]]**

---

#### ⚠️ Base image ships `python3-minimal` — stdlib modules missing

The `mcr.microsoft.com/devcontainers/base:ubuntu-24.04` image includes only
`python3-minimal`, which strips stdlib modules like `json`, `email`, `unittest`.
`link-claude-config.sh` uses `python3 -c "import json; ..."` for history sync —
this fails with `ModuleNotFoundError: No module named 'json'`.

**Fix**: Add the Python devcontainer feature to `devcontainer.json`:

```json
"ghcr.io/devcontainers/features/python:1": { "version": "3.12" }
```

This installs a full Python with all stdlib modules, runs during image build
(before `postCreateCommand`), and avoids bloating `install-tools.sh`.

---

#### `mise trust` must run immediately after mise is installed

`mise trust` must be called right after installing mise and before `eval "$(mise activate bash)"`.
Activation reads `.mise.toml` — if the config is not yet trusted, mise exits with an error and
`set -euo pipefail` aborts the script.

**Fix** (in `install-tools.sh`):

```bash
curl -fsSL https://mise.run | bash
export PATH="$HOME/.local/bin:$PATH"
mise trust                          # <-- must come before activation
eval "$(mise activate bash)"
mise install
```

---

#### `core.hooksPath` and linked worktrees

Git resolves a relative `core.hooksPath` relative to each worktree's own top-level directory
(`git rev-parse --show-toplevel`). In a linked worktree, `--show-toplevel` returns the worktree
path (e.g. `.worktrees/chore/1-bootstrap-choreography`), not the main repo root. Since `.githooks/`
only exists in the main repo, hooks are silently skipped in all linked worktrees when a relative
path is stored.

**Symptom**: `git commit --allow-empty -m "bad message"` exits 0 from inside a worktree.

**Fix**: store the absolute path. `mise run setup` does this at runtime:

```bash
REPO_ROOT=$(git worktree list --porcelain | awk 'NR==1{print $2}')
git config core.hooksPath "$REPO_ROOT/.githooks"
```

`git worktree list --porcelain | awk 'NR==1{print $2}'` always returns the main worktree path
regardless of where the command is run. The resulting absolute path is written into `.git/config`,
which is shared by all worktrees via `GIT_COMMON_DIR`.

Run after `git init` (S1) and again inside the DevContainer (`postCreateCommand` → `mise run setup`).

---

#### `git rev-parse --show-toplevel` is worktree-relative

Inside a linked worktree, `git rev-parse --show-toplevel` returns the **worktree** directory, not
the main repo root. Any hook or script that needs the main repo root must use:

```bash
MAIN_ROOT=$(git worktree list --porcelain | awk 'NR==1{print $2}')
```

The `post-checkout` hook uses this pattern for rule enforcement and self-cleanup.

---

### Negative Test Execution Discipline

When running STOP GATE negative tests:

1. **Run each test as a separate command** — do not chain NC-1, NC-2, NC-3 into a single shell
   one-liner with `&&` or `;`. Each test must be its own command so its output and exit code are
   independently visible.

2. **Do not add label prefixes** — do not prepend `echo "=== NC-1 ==="` before commands. The
   command itself is the label. Prefixes clutter the output and obscure whether the hook message
   or the echo fired.

3. **Do not collapse output** — show raw stdout + stderr so pass/fail is unambiguous. The hook
   error message, the branch deletion confirmation, and the exit code must all be visible.

4. **Always print exit code** — append `; echo "exit: $?"` to each test command. A hook that fires
   but exits 0 is a silent failure.

**Correct pattern**:

```bash
git checkout -b feat/1-test 2>&1; echo "exit: $?"
```

**Incorrect pattern**:

```bash
echo "=== NC-1 ===" && git checkout -b feat/1-test 2>&1 && echo "PASSED" || echo "FAILED"
```

---

### Orchestration Rule

> At each STOP GATE: if a negative or positive test AC fails, stop execution, diagnose the root
> cause, fix the implementation, and re-run all ACs for that step before proceeding to the next
> step. Do not skip or work around failing ACs.

### Commit Scope Constraints

Each commit must contain **only** the files listed in the Commit Summary. Do not include files
from adjacent commits, even if they already exist on disk.

| Commit | Exact file set |
|--------|---------------|
| C1 | `.githooks/commit-msg` |
| C2 | `.githooks/post-checkout` |
| C3 | `.mise.toml`, `.markdownlint.yaml`, `.mdformat.toml`, `.githooks/pre-commit` |
| C4 | `.devcontainer/devcontainer.json`, `.devcontainer/install-tools.sh`, `.devcontainer/link-claude-config.sh`, `.devcontainer/check-auth.sh`, `.devcontainer/sync_history.py` |
| C5 | `CLAUDE.md`, `.github/ISSUE_TEMPLATE/issue.md`, `.github/pull_request_template.md`, all six `SKILL.md` files |
| C6 | `scripts/ci-review.sh`, `scripts/configure-repo.sh`, `.github/workflows/ci-review.yml`, `.github/workflows/ci-lint.yml`, `.github/workflows/ci-tests.yml` (no-op placeholder), `.mise.toml` |

**C3 specifically**: `.mise.toml` contains `[tools]` + `[tasks.lint]` + `[tasks.setup]`. `[tasks.setup]`
configures the git hooks path (absolute path, works from any worktree). `[tasks.review]` and
`[tasks.test]` are NOT part of C3 — added in C6 (CI). Do not merge these concerns across commits.

**`.gitignore` directory patterns**: Entries `tmp/`, `.wiki`, `.worktrees` must match directories.
Test with `git status` after creation — none of these paths should appear as untracked.

### Commit Summary

```
C1: .githooks/commit-msg
C2: .githooks/post-checkout
C3: .mise.toml + .markdownlint.yaml + .mdformat.toml + .githooks/pre-commit
C4: .devcontainer/* (includes sync_history.py)
C5: CLAUDE.md + 6 skills + issue template + PR template
C6: scripts/ci-review.sh + scripts/configure-repo.sh
    + .github/workflows/ci-review.yml
    + .github/workflows/ci-lint.yml
    + .github/workflows/ci-tests.yml (no-op placeholder)
    + .mise.toml
```

### Key Properties

- **All versions pinned**: Every dependency must be pinned to a resolved `x.x.x` version — no `@latest`, no unpinned ranges. This applies to `.mise.toml` tools, `npm i -g` packages in `install-tools.sh`, devcontainer features, and GitHub Actions. Pin Graphite CLI: `npm i -g @withgraphite/graphite-cli@<version>`.
- **Hooks first, no dependencies**: Post-checkout and commit-msg hooks are pure shell scripts with zero deps — they go first
- **Post-checkout safety**: Rule 2 `case` pattern uses trailing `/` (`"${WORKTREES_DIR}/"*`) to prevent matching paths like `.worktrees-other/`
- **`core.hooksPath` must be an absolute path**: Git resolves a relative `core.hooksPath` relative
  to each worktree's own top-level directory, not the main repo root. Since `.githooks/` only lives
  in the main repo, all linked worktrees silently skip hooks when a relative path is stored. Fix:
  `mise run setup` resolves the main repo root at runtime and writes the absolute path into
  `.git/config` (shared by all worktrees via `GIT_COMMON_DIR`):
  ```toml
  [tasks.setup]
  description = "Configure git hooks path (run once after clone or devcontainer start)"
  run = """
  REPO_ROOT=$(git worktree list --porcelain | awk 'NR==1{print $2}')
  git config core.hooksPath "$REPO_ROOT/.githooks"
  """
  ```
  S1 also runs this immediately after `git init` so hooks fire before the first worktree is created.
- **C3 scope**: `.mise.toml` at C3 contains `[tools]` + `[tasks.lint]` + `[tasks.setup]`.
  `[tasks.review]` and `[tasks.test]` go in C6. The pre-commit hook calls `mise run lint` — same
  task that CI calls — so local and CI linting are always identical. `[tasks.lint]` invokes the CLI
  with `--config .markdownlint.yaml` and glob exclusions; no `.markdownlint-cli2.yaml` file.
- **mise as extension point**: Inheriting projects override tasks by adding their own `[tasks.lint]`,
  `[tasks.test]`, etc. in their `.mise.toml`. The CI workflows never change — they always call
  `mise run lint`, `mise run review`, `mise run test`.
- **mise trust before STOP GATE**: After creating `.mise.toml`, run `mise trust && mise install` on the host before testing the pre-commit hook. Without trust, mise refuses to exec the linter and the hook silently fails with a misleading error.
- **Markdown tooling before any `.md` files**: Linting installed at C3 so C5 (all markdown) is validated on
  commit. `[tasks.lint]` passes glob exclusions (`!.wiki/**`, `!.worktrees/**`, `!tmp/**`) directly to the
  CLI — no `.markdownlint-cli2.yaml` needed. `.markdownlint.yaml` is the single rules file used by both
  the CLI (`--config`) and the VS Code markdownlint extension.
- **Single SDLC commit (C5)**: CLAUDE.md + all 6 skills + templates in one commit — they form a coherent unit covering the full SDLC
- **Issue workflow split**: `/adx:draft-issue <branch-name>` (synthesis → `tmp/issues/NN.md`,
  branch name embedded in draft and issue) + `/adx:submit-issue` (human approval → GitHub)
- **Branch name in issue template**: Every issue includes a `Branch name:` field set by
  `/adx:draft-issue`. This enables idempotency — `/adx:start-issue <N>` always knows the exact
  worktree path by reading the issue. For parallel subtasks or stacked PRs under the same issue,
  each subtask gets its own branch name. Subissues also carry a `Branch name:` field.
- **Worktree path = branch name**: `git worktree add .worktrees/<branch> -b <branch>` — path
  mirrors branch exactly. E.g., `chore/1-bootstrap-choreography` →
  `.worktrees/chore/1-bootstrap-choreography`.
- **`/adx:start-issue <N>`** — required arg: issue number. Steps: (1) fetch issue (`gh issue view
  <N>`), extract `Branch name:` field; (2) suggest `/clear` (full clear, not compact); (3) create
  or resume worktree at `.worktrees/<branch>` + run `gt track`; (4) generate implementation plan
  from issue contents; (5) post plan as GitHub issue comment.
  **STOP GATE**: plan comment must exist on the issue before proceeding.
- **`/adx:submit-pr`** encapsulates Graphite workflow (`gt create` + `gt submit`, handles `gt sync`/`gt restack`)
- **Negative testing**: Steps 2, 3, 7, 8, and 12 include deliberate failure tests to validate hooks, repo settings, and CI enforcement
- **6 skills**: `draft-issue`, `submit-issue`, `start-issue`, `submit-pr`, `review-pr`, `post-merge`
- `.githooks/commit-msg` validates its own commit (C1)
- `.githooks/post-checkout` validates its own branch checkout (S2)
- Markdownlint lints the CLAUDE.md and templates it enables (C3 → C5)
- `/adx:review-pr` executes the review workflow it defines (S13)
- CI review script reviews its own PR locally (C6 → S13)
- **CI must fail-fast**: `scripts/ci-review.sh` must `exit 1` when `GEMINI_API_KEY` is missing — never silently skip. CI should expose bad state, not hide it. Use `x-goog-api-key` header instead of URL query param.
- **CI job names must be unique**: `ci-lint`, `ci-test`, `ci-review` — each is a separate required status check in branch protection. All three must pass for merge.
- **History sync extracted to Python**: The inline `python3 -c` block in `link-claude-config.sh` must be extracted to `.devcontainer/sync_history.py` and invoked as `python3 .devcontainer/sync_history.py`.
- **PAL MCP verified before C5**: After DevContainer starts and branch surgery completes (S6.19), verify `mcp__pal__codereview` is available before proceeding to SDLC work.
- **Repo config self-verified**: `scripts/configure-repo.sh` runs at S8, then S8 and S12 validate with negative tests (push to main rejected, failing CI blocks merge, only squash merge available) — the bootstrap PR itself is subject to these rules
- **CI bootstrap pattern**: Workflow files are created with `branches: [main]` commented out
  (`# branches: [main]  # TODO: uncomment after first PR merges`). This lets the bootstrap PR
  validate itself — GitHub Actions needs workflows on the head branch but also needs the trigger
  to match. After CI passes and acceptance criteria are verified (S13.3), S13.4 uncomments the
  filter and amends C6. Future PRs only trigger CI on PRs targeting `main`.
- **Graphite-only pushes**: CLAUDE.md prohibits `git push` — all pushes go through `gt submit`.
  The only exception is the initial bootstrap push (S1.2.5) before branch protection is active.
- **Single DevContainer boundary**: one restart after C4 verifies hooks inside the container, activates skills, and continues with SDLC + CI + repo config

---

## Acceptance Criteria

### Bootstrap (#1)

- `/adx:review-pr` works end-to-end
- PR comments posted: `/review` output, PAL cross-model review, `scripts/ci-review.sh` output — each with accepted/dismissed reasoning
- `devcontainer build` succeeds
- `claude --version`, `gt --help`, `mise --version`, `gh auth status` pass inside container
- `claude!` launches Claude with `--dangerously-skip-permissions`
- All enforcement tools self-validate within the bootstrap PR
- Repo settings verified with negative tests: push to `main` rejected, failing CI blocks merge, only squash merge available
- `/adx:draft-issue` produces valid issue markdown
- `/adx:submit-issue` publishes to GitHub (after human approval)
- `/adx:submit-pr` submits via Graphite
- `ci-review.sh` uses `x-goog-api-key` header (not URL query param) for Gemini API
- `ci-review.sh` exits 1 on missing `GEMINI_API_KEY` (fail-fast, no silent skip)
- Inline Python in `link-claude-config.sh` extracted to `.devcontainer/sync_history.py`
- Post-checkout hook `case` pattern uses trailing `/` for `.worktrees/` match
- All dependencies pinned to resolved versions (no `@latest`)
- CI job names are unique: `ci-lint`, `ci-test`, `ci-review` — all required in branch protection
- PAL MCP server verified after DevContainer first start (before C5)

### Repo-Level (all issues complete)

1. `devcontainer build` succeeds
2. `claude --version`, `gt --help`, `mise --version` pass inside container
3. `claude!` is available and launches Claude with `--dangerously-skip-permissions`
4. `.githooks/` hooks fire on git lifecycle events (pre-commit, commit-msg, post-checkout)
5. Multi-layer review fires on every PR
6. PE/CE coaching scores every prompt
7. Metrics DB records every interaction
8. Agent journal captures insights
9. Branch protection blocks direct pushes to `main`
10. All skills functional
11. All dependencies pinned to resolved `x.x.x` versions
12. A project can clone this, add a `docker-compose.yml`, and have the full SDLC active

---

## Reference Documentation

- [[DevContainer|01A-DevContainer]] — scripts, mounts, tool inventory, acceptance criteria
- [[DevContainer Session Troubleshooting|01B-DevContainer-Session-Troubleshooting]] — session sync failure modes and alternatives
- [[SDLC Skills|01C-SDLC-Skills]] — `/adx:draft-issue` through `/adx:post-merge`

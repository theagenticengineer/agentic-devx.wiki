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
- `.wiki/01A-DevContainer.md` — referenced by [[DevContainer|01A-DevContainer]]
- `.wiki/01C-SDLC-Skills.md` — referenced by [[SDLC Skills|01C-SDLC-Skills]]
- `.wiki/01B-Session-Sync-Design.md` — referenced by [[Session Sync Design|01B-Session-Sync-Design]]

**Prohibited**:

- Reading files outside `.wiki/` to inform planning decisions
- Fetching external URLs, documentation, or package references
- Injecting context from the host codebase, prior sessions, or other projects
- Expanding scope based on inferred requirements not stated in these four files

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
- **`.mise.toml`** — grows across commits: C3 adds tools + `lint` task, C4 adds `setup` task,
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

### Bootstrap Commit Strategy

During bootstrap, **all commits (C1–C6) land directly on `main`**. This is necessary because:

1. VS Code looks for `.devcontainer/` at the root of the folder you open — not inside a worktree
2. Linked worktrees cannot be opened in DevContainer: the worktree's `.git` pointer references a
   host path that does not exist inside the container

**Phase 1 — host, before DevContainer (S1–S6):** commit C1–C4 directly on `main`.\
**Phase 2 — inside DevContainer (S7–S8):** commit C5–C6 directly on `main`.\
**Phase 3 — branch surgery (S8b):** cherry-pick C1–C6 onto the feature branch, reset `main` to
the initial commit. The PR then contains exactly those 6 commits.

The S2 worktree creation is used **only to test** the post-checkout hook. No commits are made
from the worktree during bootstrap.

---

### Choreography

| Step | Area | Model | Title | Depends on |
|------|------|-------|-------|------------|
| 1 | Init | Haiku | `git init` + `git remote add origin` + `git config core.hooksPath .githooks` + `.gitignore` (.wiki, tmp, .worktrees) + **initial commit** (`chore(#1): init repository`). The initial commit is required: `git checkout -b` does not trigger `post-checkout` on an empty repository (no HEAD exists), so S2's negative test would silently pass without it. After the initial commit: (1) create placeholder issue #1 on GitHub if it doesn't already exist (`gh issue create --title "Bootstrap SDLC scaffold" --body "Placeholder for bootstrap choreography"`), (2) `git push origin main` to create `main` on the remote (required for branch protection in S8). | — |
| 2 | Branch naming | Sonnet 200k | Create post-checkout hook + negative test (invalid name → hook fires → fails → delete branch) + `git worktree add .worktrees/chore/1-bootstrap-choreography -b chore/1-bootstrap-choreography` (valid → passes). **The worktree is used for hook testing only — all commits during bootstrap go to `main` directly.** | S1 |
| 3 | Conventional commit | Sonnet 200k | Create commit-msg hook + **C1** — commit (test: invalid msg fails, valid passes). First commit includes `.gitignore` | S2 |
| 4 | Branch naming | Haiku | **C2** — Commit post-checkout hook | C1 |
| 5 | Md linting | Sonnet 200k | **C3** — `.mise.toml` (**markdown tools + `[tasks.lint]`** — `markdownlint-cli2` pinned; `mise run lint` added here so the pre-commit hook and CI both call the same task) + `.markdownlint.yaml` + `.mdformat.toml` + `.githooks/pre-commit` (calls `mise run lint`). Ignores are passed as glob exclusions in the `[tasks.lint]` invocation — no `.markdownlint-cli2.yaml` needed. Run `mise trust && mise install` after file creation and before the STOP GATE test. | C2 |
| 6 | DevContainer | Opus 200k | **C4** — `.devcontainer/devcontainer.json` + `install-tools.sh` + `link-claude-config.sh` + `check-auth.sh`. Add `[tasks.setup]` to `.mise.toml`. `postCreateCommand` runs `install-tools.sh` (ends with `mise run setup` to write absolute `core.hooksPath`). `postStartCommand` runs `link-claude-config.sh` + `check-auth.sh`. See [[DevContainer\|01A-DevContainer]] for full scripts and acceptance criteria. | C3 |
| | DevContainer | — | **--- STOP GATE: After committing C4 to `main`, Claude must pause and tell the user: "C4 is committed on `main`. Open `agentic-devx/` (the **main repo root**, not the worktree) in VS Code → Reopen in Container. Start a new Claude session inside it, then `/resume` to continue from S7." Do NOT proceed to S7 until ALL S6 ACs pass (see S6 section). ---** | C4 |
| 7 | SDLC | Opus 1M | **C5** — `CLAUDE.md` + 6 skills + issue template + PR template (all md autoformatted by pre-commit). Generate each `SKILL.md` from [[SDLC Skills\|01C-SDLC-Skills]]. | C4 |
| 8 | CI | Opus 200k | **C6** — `scripts/ci-review.sh` + three workflows + `scripts/configure-repo.sh` + add `[tasks.review]` and `[tasks.test]` to `.mise.toml` + run configure-repo (negative test: push to `main` → rejected). All CI commands are mise tasks — workflows just call `mise run <task>`. Inheriting projects extend by overriding tasks in their own `.mise.toml`. Workflow trigger: `pull_request` with **no branch filter**. Three required checks: `ci-lint` (`mise run lint`), `ci-review` (`mise run review`, runs `scripts/ci-review.sh`), `ci-tests` (`mise run test`, no-op placeholder). | C1 |
| 8b | Branch surgery | Haiku | **Cherry-pick C1–C6 onto the feature branch and clean `main`** (see S8b section below). After this step: `main` = initial commit only; `chore/1-bootstrap-choreography` = C1–C6. | C6 |
| 9 | SDLC | Sonnet 1M | `/adx:draft-issue chore/1-bootstrap-choreography` → `tmp/issues/01-bootstrap-choreography.md` (branch name embedded in draft) | S8b |
| 10 | SDLC | Sonnet 200k | `/adx:submit-issue` → detects issue #1 exists from branch name → human approval → updates issue #1 (with `Branch name: chore/1-bootstrap-choreography`); then `/adx:start-issue 1` → reads branch from issue, suggests `/clear`, creates worktree `.worktrees/chore/1-bootstrap-choreography`, generates plan, posts as issue comment. **STOP GATE**: plan comment must exist on the issue before proceeding. | S9 |
| 11 | PR | Sonnet 200k | `/adx:submit-pr` (`gt create` + `gt submit`, handles `gt sync`/`gt restack` concerns) | S10 |
| 12 | PR | Sonnet 200k | Negative testing: failing CI → blocks merge; only squash merge available | S11 |
| 13 | Review | Sonnet 1M | `/adx:review-pr` → 3-layer review (`/review`, PAL cross-model, CI script), each posting output + accepted/dismissed reasoning as PR comments | S12 |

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
2. `git commit -m "chore(#1): add commit-msg hook and gitignore"` — must succeed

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

#### S8b — Branch surgery

After all 6 commits are on `main` and the DevContainer STOP GATEs pass, extract the commits onto
the feature branch and reset `main` to the initial commit.

**Prerequisites**: all 6 commits are on `main` (`git log --oneline` shows C1–C6 above the initial
commit).

**Steps** (run inside the DevContainer):

1. Get the initial commit SHA:
   ```bash
   INITIAL=$(git log --oneline | tail -1 | awk '{print $1}')
   ```
2. Move the feature branch pointer to the current `main` HEAD (no hook fires):
   ```bash
   git branch -f chore/1-bootstrap-choreography HEAD
   ```
3. Reset `main` to the initial commit (working tree loses C1–C6 files):
   ```bash
   git reset --hard "$INITIAL"
   ```
4. Create the worktree for the feature branch (post-checkout hook fires and must pass):
   ```bash
   git worktree add .worktrees/chore/1-bootstrap-choreography chore/1-bootstrap-choreography
   ```

**Verification**:

```bash
git log --oneline                             # main: initial commit only
git -C .worktrees/chore/1-bootstrap-choreography log --oneline  # C1–C6 + initial
git worktree list                             # both worktrees listed
```

**Positive AC** (ALL required — STOP if any fail):

- [ ] `git log --oneline` on `main` shows only the initial commit
- [ ] `git log --oneline` on `chore/1-bootstrap-choreography` shows 6 commits above initial
- [ ] Worktree at `.worktrees/chore/1-bootstrap-choreography` exists and is listed

> **STOP GATE**: If any AC fails, do not proceed to S9. Verify the cherry-pick steps ran in order.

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

After S8b (branch surgery), `main` is reset to the initial commit and no longer has
`.devcontainer/` in git history — but the files remain on disk as untracked until the PR merges
and `git checkout main` writes them back.

---

#### ⚠️ Session sync between host and container

Host and container see the repo at different paths, so Claude Code stores
sessions in different encoded directories. The `postStartCommand` copies host
sessions into the container dir with the `cwd` field rewritten so `/resume`
finds them.

**Back up before every rebuild:**

```bash
cp -r ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx/ \
      ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx.bak-$(date +%Y%m%d%H%M%S)/
```

**Past incident (2026-03-15):** Hard-linked files shared inodes. Opening one
for writing truncated both. All 24 session files wiped to 0 bytes.

Full design, working solution, and failed approaches:
**[[Session Sync Design|01B-Session-Sync-Design]]**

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
| C1 | `.githooks/commit-msg`, `.gitignore` |
| C2 | `.githooks/post-checkout` |
| C3 | `.mise.toml`, `.markdownlint.yaml`, `.mdformat.toml`, `.githooks/pre-commit` |
| C4 | `.devcontainer/devcontainer.json` (and any helper scripts) |
| C5 | `CLAUDE.md`, `.github/ISSUE_TEMPLATE/issue.md`, `.github/pull_request_template.md`, all six `SKILL.md` files |
| C6 | `scripts/ci-review.sh`, `scripts/configure-repo.sh`, `.github/workflows/ci-review.yml`, `.github/workflows/ci-lint.yml`, `.github/workflows/ci-tests.yml` (no-op placeholder) |

**C3 specifically**: `.mise.toml` contains `[tools]` + `[tasks.lint]` only. `[tasks.setup]` is NOT
part of C3 — added in C4 (DevContainer). `[tasks.review]` and `[tasks.test]` are NOT part of C3 —
added in C6 (CI). Do not merge these concerns across commits.

**`.gitignore` directory patterns**: Entries `tmp/`, `.wiki`, `.worktrees` must match directories.
Test with `git status` after creation — none of these paths should appear as untracked.

### Commit Summary

```
C1: .githooks/commit-msg + .gitignore
C2: .githooks/post-checkout
C3: .mise.toml + .markdownlint.yaml + .mdformat.toml + .githooks/pre-commit
C4: .devcontainer/*
C5: CLAUDE.md + 6 skills + issue template + PR template
C6: scripts/ci-review.sh + scripts/configure-repo.sh
    + .github/workflows/ci-review.yml
    + .github/workflows/ci-lint.yml
    + .github/workflows/ci-tests.yml (no-op placeholder)
```

### Key Properties

- **Hooks first, no dependencies**: Post-checkout and commit-msg hooks are pure shell scripts with zero deps — they go first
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
- **C3 scope**: `.mise.toml` at C3 contains `[tools]` + `[tasks.lint]`. `[tasks.setup]` goes in C4.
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
- **Repo config self-verified**: `scripts/configure-repo.sh` runs at S8, then S8 and S12 validate with negative tests (push to main rejected, failing CI blocks merge, only squash merge available) — the bootstrap PR itself is subject to these rules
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
- [[SDLC Skills|01C-SDLC-Skills]] — `/adx:draft-issue` through `/adx:post-merge`
- [[Session Sync Design|01B-Session-Sync-Design]] — host ↔ container session sync algorithm

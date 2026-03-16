# SDLC Skills

## CLAUDE.md — Base Constitution

The choreography step S7 must copy this content **verbatim** into `CLAUDE.md`.
Do not rewrite, adapt, or "improve" — paste exactly as shown.

````markdown
# CLAUDE.md — Agentic DevX

This is the base SDLC constitution. All agents and human contributors must
follow these rules. Project-specific overrides go in workspace CLAUDE.md files.

## Git Workflow

### Branch Naming

All branches use the pattern: `type/N-slug`

- **Allowed types:** feat, fix, chore, docs, refactor, test
- **N** = GitHub issue number
- **slug** = lowercase kebab-case description
- **Examples:** `feat/2-add-logging`, `chore/1-bootstrap-choreography`

Direct branch checkouts are not allowed. All feature branches must be created
as worktrees:

```bash
git worktree add .worktrees/<branch> -b <branch>
```

The worktree path mirrors the branch name exactly.

### Commit Messages

All commits use the format: `type(#N): message`

- **Allowed types:** feat, fix, chore, docs, refactor, test
- **N** = GitHub issue number
- **message** = at least 10 characters, describing the change
- **Examples:** `feat(#2): add structured logging framework`,
  `fix(#3): resolve null pointer in auth middleware`

### Hooks

Git hooks live in `.githooks/` and are configured via `core.hooksPath`.
Run `mise run setup` after cloning or starting the DevContainer to configure
the hooks path.

| Hook | Purpose |
|------|---------|
| `commit-msg` | Validates commit message format |
| `post-checkout` | Enforces worktree-only branch creation and naming |
| `pre-commit` | Runs `mise run lint` before each commit |

### Merging

- Only **squash merge** is allowed on `main`
- Direct pushes to `main` are blocked by branch protection
- All changes go through pull requests

### Pushing

**Never use `git push` directly.** All branch pushes go through Graphite:

- `gt submit` — push the current branch and create/update the PR
- `gt sync` — pull latest from origin and update the stack
- `gt restack` — rebase stacked branches onto their updated parents

The only exception is the initial bootstrap (`git push --force origin
HEAD:main` in S1.2.5) before branch protection is active.

## Task Runner

`mise` is the universal task runner. All CI and local commands use `mise run`:

| Task | Purpose |
|------|---------|
| `mise run lint` | Markdown linting (markdownlint-cli2) |
| `mise run setup` | Configure git hooks path |
| `mise run review` | Run CI review script |
| `mise run test` | Run tests (project-specific) |

## Skills

SDLC skills use the `adx:` prefix. The full workflow:

```text
/adx:draft-issue → /adx:submit-issue → /adx:start-issue N
→ /adx:submit-pr → /adx:review-pr → /adx:post-merge
```

## Quality Gates

- Markdown files must pass `markdownlint-cli2` (100 char line length)
- Commit messages must match `type(#N): message` (>= 10 chars)
- Branches must match `type/N-slug` pattern
- PRs require CI to pass before merge
- Three-layer code review: native `/review`, PAL cross-model, CI review script

## DevContainer

Open the **main repo root** in VS Code, not a worktree directory. The
DevContainer provides: Claude Code, Graphite CLI, gh CLI, mise, and all hooks.

Run `claude` to start. Use `claude!` for permissive mode.
````

---

## Skills Overview

Six skills cover the full issue-to-merge workflow. All use the `adx:` prefix
(Agentic DevX). Skills are stored as `SKILL.md` files in `.claude/skills/adx/<name>/`.

The workflow order is:

```
draft-issue → submit-issue → start-issue → submit-pr → review-pr → post-merge
```

---

## /adx:draft-issue

**Trigger:** `/adx:draft-issue`

Synthesizes an issue draft from user-provided context and writes it to
`tmp/issues/`. The branch name is embedded in the draft so `/adx:start-issue` can
create the correct worktree without prompting.

**Steps:**

1. **Context source** — ask the user:
   1. Please provide the context for this issue.
   2. Use the conversation context to draft the issue.

   Wait for the user to answer `1` or `2`. If `1`, wait for the user to provide
   the context before continuing.

2. **Branch name** — ask the user:
   1. Do you want to provide a branch name (to continue work on an existing
      branch)?
   2. Do you want me to suggest a new branch name (`type/N-slugname`)?

   Wait for the user to answer. If `1`, wait for the branch name. If `2`, suggest
   a branch name based on the context and confirm.

3. Derive a slug from the branch name (e.g., `chore/1-bootstrap-choreography` →
   `bootstrap-choreography`).
4. Generate a short hash (first 8 chars of SHA-256 of the slug).
5. Synthesize the issue title and body from the context, following the issue
   template in `.github/ISSUE_TEMPLATE/issue.md`.
6. Set `Branch name: <branch-name>` in the issue body.
7. Write to `tmp/issues/<hash>-<slug>.md` and print the path.

**Line length:** Issue drafts in `tmp/issues/` are not subject to the 100-char
line limit. These files are rendered as HTML on GitHub — write naturally without
artificial line wrapping. The `tmp/` directory is excluded from `markdownlint-cli2`.

**Output:** `tmp/issues/<hash>-<slug>.md`

**Example:**

```text
/adx:draft-issue
→ Context source? (1) Provide context (2) Use conversation
→ User: 2
→ Branch name? (1) Provide name (2) Suggest one
→ User: 2
→ Suggested: chore/1-bootstrap-choreography — ok? (y/n)
→ User: y
→ tmp/issues/a3f1b2c4-bootstrap-choreography.md
```

---

## /adx:submit-issue

**Trigger:** `/adx:submit-issue`

Reads a draft from `tmp/issues/`, shows it for human approval, then creates or
updates the GitHub issue.

**Steps:**

1. List all files in `tmp/issues/` (excluding `done/`).
   - If no drafts exist, report "No drafts found" and stop.
   - If one draft exists, show its slug (titleized, without the hash prefix) and
     ask for yes/no confirmation.
   - If multiple drafts exist, present a numbered list (titleized slugs, no
     hashes) and ask the user to select one.
2. Display the full content of the selected draft for human review. Wait for
   approval before continuing.
3. Check if the draft's `Branch name:` field contains a known issue number (e.g.,
   `chore/1-bootstrap-choreography` → issue #1). If so, check whether that issue
   already exists on GitHub via `gh issue view N`.
   - If the issue exists, confirm with the user: "Issue #N already exists. Update
     it with this draft? (y/n)"
   - If yes, update: `gh issue edit N --title "<title>" --body-file <path>`
   - If no, create a new issue instead.
4. If no existing issue was detected, create a new one:
   `gh issue create --title "<title>" --body-file <path>`
5. Print the issue URL and number.

**Output:** GitHub issue URL + number printed to stdout.

**Example (new issue):**

```text
/adx:submit-issue
→ Drafts:
→   1. Bootstrap Choreography
→   2. Add Logging Framework
→ Select draft (1-2): 1
→ [displays full draft]
→ Submit this issue? (y/n): y
→ Created: https://github.com/theagenticengineer/agentic-devx/issues/2
```

**Example (existing issue from branch name):**

```text
/adx:submit-issue
→ Bootstrap Choreography — submit? (y/n): y
→ [displays full draft]
→ Issue #1 already exists. Update it with this draft? (y/n): y
→ Updated: https://github.com/theagenticengineer/agentic-devx/issues/1
```

---

## /adx:start-issue

**Trigger:** `/adx:start-issue <N>` (GitHub issue number)

Fetches the issue, creates the worktree, generates an implementation plan, and posts
it as a GitHub issue comment.

**Steps:**

1. `gh issue view N` — extract the `Branch name:` field from the issue body.
2. Suggest `/clear` (full context clear, not compact) before continuing.
3. Check if the worktree already exists at `.worktrees/<branch>` (via
   `git worktree list`).
4. If it does not exist, create it:

   ```bash
   git worktree add .worktrees/<branch> -b <branch>
   ```

5. `gt track` — register the branch with Graphite.
6. Generate an implementation plan from the issue title, body, and acceptance
   criteria. Present the plan to the user for review.
7. Iterate with the user until the plan is approved. Do not proceed until the user
   explicitly approves.
8. Post the approved plan as a GitHub issue comment:

   ```bash
   gh issue comment N --body "..."
   ```

9. **STOP GATE:** verify the plan comment was posted by running
   `gh issue view N --comments` and confirming the plan text appears. Do not
   proceed until verified.
10. Ask the user: "Ready to implement the plan?" If yes, execute the plan.
11. Verify completion:
    - All quality gates pass (commit messages, lints, tests)
    - All deliverables are verified
    - All acceptance criteria are satisfied
12. Run `/adx:submit-pr`.

**Output:**

- Worktree at `.worktrees/<branch>`
- Plan posted as issue comment
- Implementation complete and verified
- PR submitted via `/adx:submit-pr`

---

## /adx:submit-pr

**Trigger:** `/adx:submit-pr`

Encapsulates the Graphite PR submission workflow. Handles sync and restack
automatically.

**Steps:**

1. `gt sync` — pull latest from origin and update the stack.
2. If the branch is stacked, `gt restack` to rebase onto the updated parent.
3. `gt submit` — push the branch and create/update the PR on GitHub. The branch is
   already tracked (done in `/adx:start-issue`).
4. Update the PR title:

   ```bash
   gh pr edit --title "Closes #N: <short description>"
   ```

   Extract `N` from the branch name (`type/N-desc`) or commit message
   (`type(#N):`).
5. Update the PR body with Summary and Test plan sections:

   ```bash
   gh pr edit --body "..."
   ```

6. Run `/adx:review-pr`.

**Output:** PR URL printed to stdout, then review started.

---

## /adx:review-pr

**Trigger:** `/adx:review-pr`

Runs a three-layer review and posts each layer's output as a PR comment with
accepted/dismissed reasoning. After all layers pass, verifies acceptance criteria.
Hand off to human when complete.

**Layer 1 — Native Claude Code review:**

1. Run `/review` (built-in Claude Code code review).
2. For each suggestion, either fix it or dismiss it with evidence:
   - Actionable → fix, amend commit, push
   - Dismissed → explain why with reference to authoritative source
3. Post results as a PR comment via `gh pr comment`.

**Layer 2 — PAL cross-model code review:**

1. Get the full diff: `gh pr diff`
2. Run PAL codereview: `mcp__pal__codereview` with the diff as input.
3. For each suggestion, either fix it or dismiss it with evidence:
   - Actionable → fix, amend commit, push
   - Dismissed → explain why with reference to authoritative source
4. Post results as a PR comment via `gh pr comment`.

**Layer 3 — CI review script:**

1. Run: `mise run review` (calls `scripts/ci-review.sh`)
2. For each suggestion, either fix it or dismiss it with evidence:
   - Actionable → fix, amend commit, push
   - Dismissed → explain why with reference to authoritative source
3. Post results as a PR comment via `gh pr comment`.

**Acceptance criteria verification:**

1. Fetch the issue: `gh issue view N` — extract acceptance criteria checklist.
2. Check each criterion against the diff.
3. Post a verification summary as a PR comment (pass/fail per criterion).

**Hand off:** Report PR is ready for human merge review once all three layers
pass and all acceptance criteria are verified.

---

## /adx:post-merge

**Trigger:** `/adx:post-merge`

Cleans up after a PR is merged. Removes the local worktree, deletes the branch,
and updates the Graphite stack state.

**Steps:**

1. Identify the current branch from `git symbolic-ref --short HEAD`.
2. `gt sync` — pull the merge commit and update the stack.
3. `git worktree remove .worktrees/<branch>` — remove the linked worktree.
4. `git branch -d <branch>` — delete the local branch. If this fails,
   troubleshoot: the branch content was merged, so `-d` should succeed. Do not use
   `-D` to force-delete.
5. Delete the issue draft from `tmp/issues/` (already on GitHub).
6. Report completion: branch deleted, worktree removed, stack updated.

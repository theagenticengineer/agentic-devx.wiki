# SDLC Skills

Six skills cover the full issue-to-merge workflow. All use the `adx:` prefix
(Agentic DevX). Skills are stored as `SKILL.md` files in `.claude/skills/adx/<name>/`.

The workflow order is:

```
draft-issue → submit-issue → start-issue → submit-pr → review-pr → post-merge
```

---

## /adx:draft-issue

**Trigger:** `/adx:draft-issue <branch-name>`

Synthesizes an issue draft from the current conversation context and writes it to
`tmp/issues/`. The branch name is embedded in the draft so `/adx:start-issue` can
create the correct worktree without prompting.

**Steps:**

1. Determine the next issue number: find the highest `NN` in `tmp/issues/` and
   increment by 1. Start at `01` if the directory is empty.
2. Derive a slug from the branch name (e.g., `chore/1-bootstrap-choreography` →
   `bootstrap-choreography`).
3. Synthesize the issue title and body from the current conversation context,
   following the issue template in `.github/ISSUE_TEMPLATE/issue.md`.
4. Set `Branch name: <branch-name>` in the issue body.
5. Write to `tmp/issues/NN-<slug>.md` and print the path.

**Output:** `tmp/issues/NN-<slug>.md`

**Example:**

```
/adx:draft-issue chore/1-bootstrap-choreography
→ tmp/issues/01-bootstrap-choreography.md
```

---

## /adx:submit-issue

**Trigger:** `/adx:submit-issue <NN>` (issue file prefix)

Reads a draft from `tmp/issues/`, shows it for human approval, then creates the
GitHub issue.

**Steps:**

1. Read `tmp/issues/NN-*.md` (match by prefix).
2. Display the full content for human review. Wait for approval before continuing.
3. On approval: `gh issue create --title "<title>" --body-file <path>`
4. Print the issue URL and number.

**Output:** GitHub issue URL + number printed to stdout.

**Example:**

```
/adx:submit-issue 01
→ Creates GitHub issue #1
→ Prints: https://github.com/theagenticengineer/agentic-devx/issues/1
```

---

## /adx:start-issue

**Trigger:** `/adx:start-issue <N>` (GitHub issue number)

Fetches the issue, creates the worktree, generates an implementation plan, and posts
it as a GitHub issue comment.

**Steps:**

1. `gh issue view N` — extract the `Branch name:` field from the issue body.
2. Suggest `/clear` (full context clear, not compact) before continuing.
3. Create or resume the worktree:
   ```bash
   git worktree add .worktrees/<branch> -b <branch>
   ```
   If the worktree already exists, skip creation.
4. `gt track` — register the branch with Graphite.
5. Generate an implementation plan from the issue title, body, and acceptance
   criteria.
6. Post the plan as a GitHub issue comment:
   ```bash
   gh issue comment N --body "..."
   ```
7. **STOP GATE:** confirm the plan comment exists on the issue before proceeding.

**Output:** Worktree at `.worktrees/<branch>`, plan posted as issue comment.

---

## /adx:submit-pr

**Trigger:** `/adx:submit-pr`

Encapsulates the Graphite PR submission workflow. Handles sync and restack
automatically.

**Steps:**

1. `gt sync` — pull latest from origin and update the stack. If the branch is
   stacked, `gt restack` to rebase onto the updated parent.
2. `gt create` — create the PR in Graphite (or update it if it already exists).
3. `gt submit` — push the branch and open/update the PR on GitHub.
4. Update the PR title:
   ```bash
   gh pr edit --title "Closes #N: <short description>"
   ```
   Extract `N` from the branch name (`type/N-desc`) or commit message (`type(#N):`).
5. Update the PR body with Summary and Test plan sections:
   ```bash
   gh pr edit --body "..."
   ```

**Output:** PR URL printed to stdout.

---

## /adx:review-pr

**Trigger:** `/adx:review-pr`

Runs a three-layer review and posts each layer's output as a PR comment with
accepted/dismissed reasoning. Hand off to human when all layers complete.

**Layer 1 — PAL cross-model code review:**

1. Get the full diff: `gh pr diff`
2. Run PAL codereview: `mcp__pal__codereview` with the diff as input.
3. For each suggestion, either fix it or dismiss it with evidence:
   - Actionable → fix, amend commit, push
   - Dismissed → explain why with reference to authoritative source
4. Post results as a PR comment via `gh pr comment`.

**Layer 2 — CI review script:**

1. Run: `mise run review` (calls `scripts/ci-review.sh`)
2. Triage each suggestion (same accept/dismiss discipline as Layer 1).
3. Post results as a PR comment.

**Layer 3 — Acceptance criteria verification:**

1. Fetch the issue: `gh issue view N` — extract acceptance criteria checklist.
2. Check each criterion against the diff.
3. Post a verification summary as a PR comment (pass/fail per criterion).

**Hand off:** Report PR is ready for human merge review once all three layers are
complete and all issues are addressed or dismissed with evidence.

---

## /adx:post-merge

**Trigger:** `/adx:post-merge`

Cleans up after a PR is merged. Removes the local worktree, deletes the branch,
and updates the Graphite stack state.

**Steps:**

1. Identify the current branch from `git symbolic-ref --short HEAD`.
2. `gt sync` — pull the merge commit and update the stack.
3. `git worktree remove .worktrees/<branch>` — remove the linked worktree.
4. `git branch -D <branch>` — delete the local branch.
5. Optionally archive the issue draft:
   ```bash
   mkdir -p tmp/issues/done
   mv tmp/issues/NN-*.md tmp/issues/done/
   ```
6. Report completion: branch deleted, worktree removed, stack updated.

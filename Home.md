# Agentic DevX

Tech-stack agnostic Agentic SDLC scaffold. Works for Ruby/Rails, TypeScript, Python — any project. The DevContainer provides the Agentic SDLC regardless of what language the project uses.

---

## Key Design Principle

**`mise` is the universal layer.** `mise` is tech-stack agnostic:

- **Runtime management:** replaces nvm, rbenv, pyenv — `mise install` pins any runtime via `.mise.toml`
- **Task runner:** `mise run` unifies npx, rake, make, pytest, jest, vitest, rspec through a universal task API
- **Tool installer:** installs markdownlint-cli2, any CLI tool as a mise plugin or shim
- **Single config:** `.mise.toml` is the one file that defines what tools exist and at what versions

---

## What This Repo Provides

When you clone this repo and open it in a DevContainer-capable editor (Cursor, VS Code), you get:

**Delivered by Bootstrap (#1):**
1. **DevContainer** with mise, Claude Code, Graphite CLI, gh CLI
2. **CI** — Gemini review on every PR (`scripts/ci-review.sh`)
3. **Multi-layer review** — Claude self-review, PAL cross-model, Gemini CI
4. **Native git hooks** (`.githooks/`) — pre-commit, commit-msg, post-checkout (no lefthook, no commitlint)
5. **Branch naming** convention (`type/issue-N-desc`)
6. **Markdown tooling** (markdownlint + mdformat)
7. **CLAUDE.md base constitution** with enforceable rules
8. **Issue + PR templates** for structured collaboration
9. **6 SDLC skills** (`adx:draft-issue`, `adx:submit-issue`, `adx:start-issue`, `adx:submit-pr`, `adx:review-pr`, `adx:post-merge`)

**Delivered by subsequent issues:**

10. **PE/CE coaching hook** scoring every prompt (#2)
11. **Work tracker + journal** recording interactions and capturing insights (#3)
12. **README** with excellent DX to onboard users: what it does and why it exists, quickstart, didactic SDLC diagram with explanations, hooks and tools available (opt-in), how to extend the DevContainer, credits to the book (#4)

Projects extend this base with their own tech-specific quality gates, services (via `docker-compose.yml`), and workspace skills.

---

## Active Issues

| Issue | Title | Preconditions |
|-------|-------|---------------|
| #1 | Bootstrap | Bare repo |
| #2 | PE/CE Coach Hook | #1 |
| #3 | Work Tracker + Journal | #2 |
| #4 | README | #1 |

**Dependency chain:**
```
#1 (Bootstrap) → #2 (PE/CE Coach) → #3 (Work Tracker + Journal)
              → #4 (README)
```

---

## How Projects Use This

```
your-project/
  .claude/skills/         <- workspace-specific skills (mn:, bk:, etc.)
  .devcontainer/          <- inherited from agentic-devx
  .githooks/              <- inherited, projects add tech-specific hooks
  CLAUDE.md               <- extends base constitution with project rules
  README.md               <- onboarding, quickstart, SDLC diagram, credits
  docker-compose.yml      <- YOUR app services (PostgreSQL, Redis, etc.)
```

The DevContainer's `devcontainer.json` references the project's `docker-compose.yml` via `dockerComposeFile` array — SDLC tools merge with app services. App infrastructure (databases, caches) is the project's responsibility, not the DevContainer's.

---

## Documents

- [[Technical Design|01-Technical-Design]] — Architecture, bootstrap choreography, component inventory
- [[DevContainer|01A-DevContainer]] — Scripts, mounts, tool inventory, S6 acceptance criteria
- [[SDLC Skills|01C-SDLC-Skills]] — `/adx:draft-issue` through `/adx:post-merge`
- [[Session Sync Design|01B-Session-Sync-Design]] — Host ↔ container session sync: solution,
  failed approaches, incident postmortem

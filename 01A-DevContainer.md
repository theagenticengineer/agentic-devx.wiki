# DevContainer

## Purpose

The DevContainer provides the universal Agentic SDLC layer regardless of what language
the project uses. A developer opens the repo in a DevContainer-capable editor (VS Code,
Cursor) and immediately has: Claude Code, Graphite CLI, gh CLI, mise, and all git hooks
wired up.

App-specific services (PostgreSQL, Redis, etc.) are the project's responsibility via
`docker-compose.yml`. This container only provides the SDLC tooling.

---

## Tool Inventory

| Tool | Installed by | Purpose |
|------|-------------|---------|
| mise | `install-tools.sh` | Task runner + tool version manager |
| Claude Code | `install-tools.sh` | AI coding agent (`claude` CLI) |
| Graphite CLI | `install-tools.sh` | Stacked PR workflow (`gt` CLI) |
| gh CLI | devcontainer feature | GitHub API operations |
| Python 3.12 | devcontainer feature | `link-claude-config.sh` history sync (stdlib `json`) |
| markdownlint-cli2 | `mise install` (from `.mise.toml`) | Markdown linting |

---

## Mount Configuration

| Host path | Container path | Purpose |
|-----------|---------------|---------|
| `~/.claude` | `/home/vscode/.claude-host` | Staging mount for auth + session sync |
| `~/.claude/projects` | `/home/vscode/.claude/projects` | Session files (shared between host and container) |
| `~/.claude/container.claude.json` | `/home/vscode/.claude-container.json` | Container-specific `~/.claude.json` — prevents JSON corruption when host and container Claude run simultaneously |
| `~/.config/gh` | `/home/vscode/.config/gh` | gh CLI credentials |
| `~/.config/graphite` | `/home/vscode/.config/graphite` | Graphite CLI credentials |

---

## Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `HOST_PROJECT_PATH` | `${localWorkspaceFolder}` | Host-side absolute project path |
| `CONTAINER_WORKSPACE_FOLDER` | `${containerWorkspaceFolder}` | Container-side absolute project path |
| `GEMINI_API_KEY` | `${localEnv:GEMINI_API_KEY}` | PAL MCP server (optional) |

`HOST_PROJECT_PATH` and `CONTAINER_WORKSPACE_FOLDER` are used by `link-claude-config.sh`
to encode session directory names (Claude Code encodes paths by replacing `/` and `.` with
`-`). See [Session Sync Design](#session-sync-design) below.

---

## postCreateCommand and postStartCommand

```
postCreateCommand:  .devcontainer/install-tools.sh
postStartCommand:   .devcontainer/link-claude-config.sh && .devcontainer/check-auth.sh
```

- `install-tools.sh` — runs once on first build (or rebuild). Installs all tools,
  then runs `mise run setup` to write the absolute `core.hooksPath` into `.git/config`.
- `link-claude-config.sh` — runs on every container start. Copies auth + session files
  from the host staging mount so `/resume` works inside the container.
- `check-auth.sh` — runs on every container start. Prints auth status for all tools.
  Never fails — informational only.

---

## devcontainer.json

```json
{
  "name": "agentic-devx",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu-24.04",
  "features": {
    "ghcr.io/devcontainers/features/github-cli:1": {},
    "ghcr.io/devcontainers/features/node:1": { "version": "22" },
    "ghcr.io/devcontainers/features/python:1": { "version": "3.12" }
  },
  "initializeCommand": "mkdir -p ${localEnv:HOME}/.claude/projects ${localEnv:HOME}/.config/gh ${localEnv:HOME}/.config/graphite && [ -f ${localEnv:HOME}/.claude/container.claude.json ] || echo '{}' > ${localEnv:HOME}/.claude/container.claude.json",
  "mounts": [
    "source=${localEnv:HOME}/.claude,target=/home/vscode/.claude-host,type=bind,consistency=cached",
    "source=${localEnv:HOME}/.claude/projects,target=/home/vscode/.claude/projects,type=bind,consistency=cached",
    "source=${localEnv:HOME}/.claude/container.claude.json,target=/home/vscode/.claude-container.json,type=bind,consistency=cached",
    "source=${localEnv:HOME}/.config/gh,target=/home/vscode/.config/gh,type=bind,consistency=cached",
    "source=${localEnv:HOME}/.config/graphite,target=/home/vscode/.config/graphite,type=bind,consistency=cached"
  ],
  "remoteEnv": {
    "HOST_PROJECT_PATH": "${localWorkspaceFolder}",
    "CONTAINER_WORKSPACE_FOLDER": "${containerWorkspaceFolder}",
    "GEMINI_API_KEY": "${localEnv:GEMINI_API_KEY}",
    "UV_LINK_MODE": "copy"
  },
  "postCreateCommand": ".devcontainer/install-tools.sh",
  "postStartCommand": ".devcontainer/link-claude-config.sh && .devcontainer/check-auth.sh",
  "customizations": {
    "vscode": {
      "extensions": [
        "DavidAnson.vscode-markdownlint",
        "yzhang.markdown-all-in-one"
      ],
      "settings": {
        "editor.wordWrapColumn": 100,
        "editor.tabSize": 2
      }
    }
  }
}
```

---

## install-tools.sh

Installs mise, Claude Code, and Graphite CLI. Sets `claude!` alias. Runs `mise run setup`
at the end to write the absolute `core.hooksPath`.

```bash
#!/usr/bin/env bash
# install-tools.sh
#
# Runs once via postCreateCommand when the container is first created (or rebuilt).
# Installs mise, Claude Code, Graphite CLI. Sets claude! alias.
# Ends with `mise run setup` to write absolute core.hooksPath into .git/config.

set -euo pipefail

# --- mise ---
curl https://mise.run | sh
export PATH="$HOME/.local/bin:$PATH"
# mise trust MUST run before activation — activation reads .mise.toml and aborts
# with set -euo pipefail if the config is not yet trusted.
mise trust
eval "$(mise activate bash)"
grep -q 'mise activate' ~/.bashrc 2>/dev/null || \
  echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc

# --- Project tools from .mise.toml (markdownlint-cli2, etc.) ---
mise install

# --- Claude Code ---
# ~/.claude/projects is bind-mounted, which causes Docker to create ~/.claude as root.
# Fix ownership before the installer writes to it.
sudo chown "$(id -u):$(id -g)" "$HOME/.claude"
curl -fsSL https://claude.ai/install.sh | bash

# --- Graphite CLI (requires node — installed by mise or system) ---
npm i -g @withgraphite/graphite-cli@latest

# --- Shell aliases (bash and zsh) ---
for rc in ~/.bashrc ~/.zshrc; do
  touch "$rc"
  grep -q 'alias claude!' "$rc" 2>/dev/null || \
    echo "alias claude!='claude --dangerously-skip-permissions'" >> "$rc"
  grep -q '.local/bin' "$rc" 2>/dev/null || \
    echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$rc"
done

# --- Configure git hooks path (absolute path, works from any worktree) ---
mise run setup
```

---

## link-claude-config.sh

Symlinks auth/config files from the host staging mount into the container-local
`~/.claude`. Session files are hard-linked between the host-encoded and
container-encoded project directories (both live on the same `~/.claude/projects`
bind mount). History entries are copied with the `project` field rewritten.

`~/.claude.json` gets its own container-specific file (`container.claude.json`) so
host and container Claude instances never write to the same JSON file simultaneously.

```bash
#!/usr/bin/env bash
# link-claude-config.sh
#
# Symlinks Claude Code auth, config, and session files from the container-local
# ~/.claude to the host staging mount at ~/.claude-host. This provides:
#
#   - Auth persistence across rebuilds (credentials survive installer overwrites)
#   - Bidirectional session sync (host <-> container /resume works)
#   - Host MCP config available in container
#   - Installer isolation (claude install writes to container-local dir only)
#
# Runs via postStartCommand on every container start (including the first start
# after postCreateCommand installs Claude Code).

set -euo pipefail

STAGING="/home/vscode/.claude-host"
CONTAINER_JSON="/home/vscode/.claude-container.json"
CLAUDE_DIR="${HOME}/.claude"
CLAUDE_JSON="${HOME}/.claude.json"

# --- Helper: create a symlink from $target -> $source ---
# If the container has a real file but host staging doesn't, seeds the host first.
# Always creates the symlink (even dangling) so future writes go to the host.
link_file() {
  local target="$1"   # container-local path (will become symlink)
  local source="$2"   # staging mount path (host file)

  # Already correctly linked — nothing to do
  if [[ -L "$target" ]] && [[ "$(readlink "$target")" == "$source" ]]; then
    return 0
  fi

  mkdir -p "$(dirname "$target")"
  mkdir -p "$(dirname "$source")"

  # If container has a real file but host doesn't, seed host from container
  # (first-build case: user authenticated in container, tokens need to reach host)
  if [[ -e "$target" ]] && [[ ! -L "$target" ]] && [[ ! -e "$source" ]]; then
    cp -a "$target" "$source"
  fi

  # Remove existing file/dir/symlink at target
  rm -rf "$target"

  # Create symlink (may be dangling if source doesn't exist yet — that's OK;
  # when Claude writes the file, it goes through to the staging mount)
  ln -s "$source" "$target"
}

# --- 1. Top-level config (OAuth session, project settings) ---
# The container gets its OWN ~/.claude.json, separate from the host's.
# Both Claude Code instances (host + container) write to this file
# constantly — sharing it via bind mount causes JSON corruption.
# container.claude.json persists across rebuilds via a dedicated mount.
link_file "$CLAUDE_JSON" "$CONTAINER_JSON"
echo "link-claude-config: ~/.claude.json -> container-specific config"

# --- 2. Auth credentials ---
link_file "$CLAUDE_DIR/.credentials.json" "$STAGING/.credentials.json"
echo "link-claude-config: .credentials.json -> staging"

# --- 3. MCP server config ---
link_file "$CLAUDE_DIR/.mcp.json" "$STAGING/.mcp.json"
echo "link-claude-config: .mcp.json -> staging"

# --- 4. User permission settings ---
link_file "$CLAUDE_DIR/settings.local.json" "$STAGING/settings.local.json"
echo "link-claude-config: settings.local.json -> staging"

# --- 5. Session project directories ---
# Claude Code discovers sessions by scanning ~/.claude/projects/ directories
# whose names match encoded project paths. Since the repo lives at different
# absolute paths on host vs container, session files are hard-linked between
# both encoded directories. Both dirs live on the same bind mount, so hard
# links share inodes — reads/writes through either path update the same file.

HOST_PATH="${HOST_PROJECT_PATH:-}"
CONTAINER_PATH="${CONTAINER_WORKSPACE_FOLDER:-$PWD}"
PROJECTS_DIR="${CLAUDE_DIR}/projects"

if [[ -n "$HOST_PATH" ]]; then
  # Claude Code encodes project paths by replacing / and . with -
  encode_path() {
    echo "$1" | tr '/.' '--'
  }

  HOST_ENCODED="$(encode_path "$HOST_PATH")"
  CONTAINER_ENCODED="$(encode_path "$CONTAINER_PATH")"

  HOST_SESSION_DIR="${PROJECTS_DIR}/${HOST_ENCODED}"
  CONTAINER_SESSION_DIR="${PROJECTS_DIR}/${CONTAINER_ENCODED}"

  mkdir -p "$HOST_SESSION_DIR"
  mkdir -p "$CONTAINER_SESSION_DIR"

  # Hard-link session files between directories (bidirectional).
  sync_sessions() {
    local src="$1" dst="$2"
    for item in "$src"/*; do
      [[ -e "$item" ]] || continue
      local base
      base=$(basename "$item")
      local target="$dst/$base"
      if [[ -f "$item" ]] && [[ ! -L "$item" ]]; then
        if [[ ! -e "$target" ]]; then
          ln "$item" "$target" 2>/dev/null || cp "$item" "$target"
        fi
      elif [[ -d "$item" ]] && [[ ! -L "$item" ]]; then
        mkdir -p "$target"
        sync_sessions "$item" "$target"
      fi
    done
  }

  if [[ "$HOST_ENCODED" != "$CONTAINER_ENCODED" ]]; then
    sync_sessions "$HOST_SESSION_DIR" "$CONTAINER_SESSION_DIR"
    sync_sessions "$CONTAINER_SESSION_DIR" "$HOST_SESSION_DIR"
    echo "link-claude-config: ${CONTAINER_ENCODED} <-> ${HOST_ENCODED} (hard-linked)"
  else
    echo "link-claude-config: ${CONTAINER_ENCODED} (same encoding, no sync needed)"
  fi

  # --- 6. Prompt history (history.jsonl) ---
  # Claude Code uses ~/.claude/history.jsonl for prompt search/autocomplete.
  # The host's history.jsonl (on the staging mount) contains entries with host
  # project paths. We extract entries matching this repo and append them to
  # the container's history.jsonl with the project field rewritten.
  HOST_HISTORY="${STAGING}/history.jsonl"
  CONTAINER_HISTORY="${CLAUDE_DIR}/history.jsonl"

  CONTAINER_PATH="$CONTAINER_PATH" HOST_PATH="$HOST_PATH" HOST_HISTORY="$HOST_HISTORY" CONTAINER_HISTORY="$CONTAINER_HISTORY" \
  python3 -c "
import json, os, sys

container_path = os.environ['CONTAINER_PATH']
host_path = os.environ['HOST_PATH']
host_history = os.environ['HOST_HISTORY']
container_history = os.environ['CONTAINER_HISTORY']

existing = set()
try:
    with open(container_history) as f:
        for line in f:
            try:
                entry = json.loads(line)
                sid = entry.get('sessionId', '')
                ts = entry.get('timestamp', 0)
                if sid and ts:
                    existing.add(f'{sid}:{ts}')
            except json.JSONDecodeError:
                pass
except FileNotFoundError:
    pass

match_paths = {host_path}
added = 0
try:
    with open(host_history) as src, open(container_history, 'a') as dst:
        for line in src:
            try:
                entry = json.loads(line)
                proj = entry.get('project', '')
                if proj not in match_paths:
                    continue
                sid = entry.get('sessionId', '')
                ts = entry.get('timestamp', 0)
                key = f'{sid}:{ts}'
                if key not in existing:
                    existing.add(key)
                    entry['project'] = container_path
                    dst.write(json.dumps(entry, separators=(',', ':')) + '\n')
                    added += 1
            except json.JSONDecodeError:
                pass
    print(f'link-claude-config: history.jsonl += {added} entries from host')
except FileNotFoundError:
    print('link-claude-config: no host history.jsonl found, skipping index sync')
except Exception as e:
    print(f'link-claude-config: history.jsonl sync failed: {e}', file=sys.stderr)
" || echo "link-claude-config: history.jsonl sync skipped (python3 unavailable)"

fi
```

---

## check-auth.sh

Runs after `link-claude-config.sh` on every container start. Checks authentication
status for all tools and prints guidance for anything missing. Never fails.

```bash
#!/usr/bin/env bash
# check-auth.sh
#
# Runs on every container start (postStartCommand) after link-claude-config.sh.
# Checks authentication status for all CLI tools and prints friendly guidance
# for anything that's missing. Never fails — informational only.

set -euo pipefail

# postStartCommand runs in a non-interactive shell — mise isn't activated.
# Export mise-managed tool paths (node, gt, etc.) so checks can find them.
eval "$(~/.local/bin/mise env 2>/dev/null)" || true

echo ""
echo "=== Authentication check ==="
echo ""

ok=true

# --- GitHub CLI ---
if gh auth status &>/dev/null; then
  echo "[ok] gh: authenticated"
else
  ok=false
  echo "[!!] gh: not authenticated"
  echo "     Run on your HOST (not here): gh auth login"
  echo "     Then rebuild the container."
  echo ""
fi

# --- Graphite CLI ---
if gt auth --token &>/dev/null; then
  echo "[ok] gt: authenticated"
else
  ok=false
  echo "[!!] gt: not authenticated"
  echo "     Run on your HOST (not here): gt auth"
  echo "     Then rebuild the container."
  echo ""
fi

# --- Claude Code ---
# Claude Code on macOS stores OAuth tokens in the system Keychain,
# which can't be forwarded to a Linux container. Auth must happen
# inside the container — the token is then stored in the staging
# mount and persists across rebuilds.
claude_json="${HOME}/.claude.json"
claude_creds="${HOME}/.claude/.credentials.json"
claude_ok=false

if [[ -f "$claude_creds" ]] && [[ -s "$claude_creds" ]]; then
  claude_ok=true
elif [[ -f "$claude_json" ]] && grep -q '"oauthAccount"' "$claude_json" 2>/dev/null; then
  claude_ok=true
fi

if $claude_ok; then
  echo "[ok] claude: authenticated"
else
  ok=false
  echo "[!!] claude: not authenticated"
  echo "     Run HERE (inside the container): claude"
  echo "     Complete the OAuth login. Credentials persist across rebuilds."
  echo ""
fi

# --- PAL MCP Server ---
mcp_json="${HOME}/.claude/.mcp.json"
if [[ -f "$mcp_json" ]] && grep -q '"pal"' "$mcp_json" 2>/dev/null; then
  if [[ -n "${GEMINI_API_KEY:-}" ]]; then
    echo "[ok] pal: configured (GEMINI_API_KEY set)"
  else
    ok=false
    echo "[!!] pal: configured but GEMINI_API_KEY not set"
    echo "     Set on your HOST: export GEMINI_API_KEY=\"your-key\""
    echo "     Get a key: https://aistudio.google.com/apikey"
    echo "     Then rebuild the container."
    echo ""
  fi
else
  echo "[--] pal: not configured (optional)"
  echo ""
fi

# --- Summary ---
echo ""
if $ok; then
  echo "All tools authenticated. Ready to work!"
else
  echo "Fix the issues above, then you're good to go."
fi
echo ""
```

---

## Session Sync Design

### Problem

Claude Code discovers sessions by scanning `~/.claude/projects/<encoded-path>/`
where `<encoded-path>` is the absolute project path with `/` and `.` replaced by
`-`. The host and container see the repo at different paths:

| Environment | Absolute path | Encoded dir |
|-------------|--------------|-------------|
| Host (macOS) | `/Users/fabio/workspace/ebooks/agentic-devx` | `-Users-fabio-workspace-ebooks-agentic-devx` |
| Container | `/workspaces/agentic-devx` | `-workspaces-agentic-devx` |

Both dirs live on the same bind mount (`~/.claude/projects/`), but Claude Code
only looks in the dir matching its own `cwd`. So sessions created on the host
are invisible inside the container's `/resume`, and vice versa.

Additionally, each session `.jsonl` file contains a `cwd` field. Even if the
file is placed in the correct directory, Claude Code filters by `cwd` matching
the current working directory. Host sessions have `cwd: /Users/fabio/...` which
doesn't match the container's `/workspaces/...`.

### Solution: Copy + Rewrite cwd (separate dirs, tmp + atomic rename)

The working solution copies host session files into the container-encoded
directory, rewriting the `cwd` field from the host path to the container path.

**Key safety invariants:**

1. **Separate directories** -- the host-encoded and container-encoded dirs are
   always distinct directories (no symlinks, no hard links between them). This
   means source and destination inodes are never shared.

2. **Write to tmp, then atomic rename** -- the Python script writes to
   `$target.tmp`, then calls `os.replace(tmp, dst)`. Even if something goes
   wrong mid-write, the original file is never corrupted.

3. **Skip-if-newer** -- if the container copy is newer than the host copy
   (session was continued inside the container), the host version is not copied
   over it.

**Implementation** (`link-claude-config.sh`, section 5):

```bash
mkdir -p "$HOST_SESSION_DIR"
# Remove legacy symlink if present so CONTAINER_SESSION_DIR is a real dir
[[ -L "$CONTAINER_SESSION_DIR" ]] && rm "$CONTAINER_SESSION_DIR"
mkdir -p "$CONTAINER_SESSION_DIR"

if [[ "$HOST_ENCODED" != "$CONTAINER_ENCODED" ]]; then
  COPIED=0
  for item in "$HOST_SESSION_DIR"/*.jsonl; do
    [[ -f "$item" ]] || continue
    base=$(basename "$item")
    target="$CONTAINER_SESSION_DIR/$base"
    # Skip if the container copy is newer
    [[ -f "$target" ]] && [[ "$target" -nt "$item" ]] && continue
    tmp="${target}.tmp"
    HOST_PATH="$HOST_PATH" CONTAINER_PATH="$CONTAINER_PATH" \
    TARGET="$target" \
    python3 -c "
import json, os
src = '$item'
tmp = os.environ['TARGET'] + '.tmp'
dst = os.environ['TARGET']
host = os.environ['HOST_PATH']
container = os.environ['CONTAINER_PATH']
with open(src) as f, open(tmp, 'w') as out:
    for line in f:
        try:
            entry = json.loads(line)
            if entry.get('cwd') == host:
                entry['cwd'] = container
            out.write(json.dumps(entry, separators=(',', ':')) + '\n')
        except json.JSONDecodeError:
            out.write(line)
os.replace(tmp, dst)
" 2>/dev/null && COPIED=$((COPIED + 1))
  done
  echo "link-claude-config: sessions copied (${COPIED} files, cwd rewritten)"
fi
```

**Why this is safe:**

The critical insight is that `open(dst, 'w')` truncates the file at `dst`
**before** any data is written. If `src` and `dst` share the same inode (via
hard link), truncating `dst` also truncates `src` -- the data is destroyed
before it can be read.

In this implementation:

- `src` is in `-Users-fabio-...-agentic-devx/` (host dir)
- `tmp` and `dst` are in `-workspaces-agentic-devx/` (container dir)
- These are **separate directories** -- no hard links, no symlinks between them
- Writing goes to `tmp` (a new file), never to `dst` directly
- `os.replace(tmp, dst)` is atomic on POSIX -- it either fully replaces or
  doesn't

### Approaches That Failed

**1. Hard-linking (bidirectional sync)** -- Hard links share inodes. Any script
that later opens a hard-linked file for writing (`open(dst, 'w')`) truncates the
shared inode, destroying the original in the other directory. **Result:** All 24
session files wiped to 0 bytes (2026-03-15 incident).

**2. Hard-linking + cwd rewrite** -- If `src` and `dst` were previously
hard-linked, opening `dst` with `'w'` truncates the shared inode. `src` is now
empty. **Result:** Same as approach 1.

**3. Symlink (container dir → host dir)** -- Safe (no inode sharing), but doesn't
solve the problem. The `cwd` field still says `/Users/fabio/...` which doesn't
match the container's `/workspaces/...`. **Result:** `/resume` shows "No
conversations found."

**4. Hard-linking only (no cwd rewrite)** -- Sessions appear under `Ctrl+W` but
NOT in `/resume`, because `cwd` doesn't match.

### Backup Recommendation

Before every DevContainer rebuild, back up session history on the **host**:

```bash
cp -r ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx/ \
      ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx.bak-$(date +%Y%m%d%H%M%S)/
```

---

## Acceptance Criteria (S6 STOP GATE)

All must pass before proceeding to S7. Run inside the container:

- [ ] `claude --version` works
- [ ] `gt --help` works
- [ ] `mise --version` works
- [ ] `gh auth status` passes
- [ ] `claude!` alias launches Claude with `--dangerously-skip-permissions`
- [ ] `/resume` inside container lists the current host session
- [ ] Session continues end-to-end: close host → open container → `/resume` → session
  resumes

If any AC fails: check the relevant script, rebuild the container, re-run all ACs.

# Session Sync Design: Host ↔ Container

## Problem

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

---

## Solution: Copy + Rewrite cwd (separate dirs, tmp + atomic rename)

The working solution copies host session files into the container-encoded
directory, rewriting the `cwd` field from the host path to the container path.

### Key safety invariants

1. **Separate directories** -- the host-encoded and container-encoded dirs are
   always distinct directories (no symlinks, no hard links between them). This
   means source and destination inodes are never shared.

2. **Write to tmp, then atomic rename** -- the Python script writes to
   `$target.tmp`, then calls `os.replace(tmp, dst)`. Even if something goes
   wrong mid-write, the original file is never corrupted.

3. **Skip-if-newer** -- if the container copy is newer than the host copy
   (session was continued inside the container), the host version is not copied
   over it.

### Implementation (`link-claude-config.sh`, section 5)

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

### Why this is safe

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

---

## Approaches That Failed

### 1. Hard-linking (bidirectional sync)

```bash
# DANGEROUS -- DO NOT USE
sync_sessions "$HOST_SESSION_DIR" "$CONTAINER_SESSION_DIR"
sync_sessions "$CONTAINER_SESSION_DIR" "$HOST_SESSION_DIR"
```

Hard links share inodes. Any script that later opens a hard-linked file for
writing (`open(dst, 'w')`) truncates the shared inode, destroying the original
in the other directory.

**Result:** All 24 session files in both directories wiped to 0 bytes
(2026-03-15 incident). Only the active session survived because it was still
being written to by Claude Code.

### 2. Hard-linking + cwd rewrite (open dst for writing)

```python
# DANGEROUS -- DO NOT USE
with open(src) as f, open(dst, 'w') as out:
    for line in f:
        entry = json.loads(line)
        if entry.get('cwd') == host:
            entry['cwd'] = container
        out.write(json.dumps(entry) + '\n')
```

If `src` and `dst` were previously hard-linked (from approach 1), opening `dst`
with `'w'` truncates the shared inode. `src` is now empty. The `for line in f`
loop reads nothing. `dst` ends up as 0 bytes.

**Result:** Same as approach 1. The `open(dst, 'w')` truncated the shared inode
before reading was complete.

### 3. Symlink (container dir -> host dir)

```bash
ln -s "$HOST_SESSION_DIR" "$CONTAINER_SESSION_DIR"
```

Safe (no inode sharing, no file writing), but doesn't solve the problem. Claude
Code finds the files via the symlink, but the `cwd` field still says
`/Users/fabio/...` which doesn't match the container's `/workspaces/...`. Result:
`/resume` shows "No conversations found to resume."

### 4. Hard-linking only (no cwd rewrite)

Same as approach 1 but without trying to rewrite anything. Safe if no other
script opens the files for writing. Sessions appear under `Ctrl+W` (show all
worktrees) but NOT in the default `/resume` view, because `cwd` doesn't match.

---

## Backup Recommendation

Before every DevContainer rebuild, back up session history on the **host**:

```bash
cp -r ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx/ \
      ~/.claude/projects/-Users-fabio-workspace-ebooks-agentic-devx.bak-$(date +%Y%m%d%H%M%S)/
```

The copy + rewrite approach (current solution) is safe because it operates on
separate directories and uses tmp + atomic rename. But the backup is cheap
insurance against future regressions in `link-claude-config.sh`.

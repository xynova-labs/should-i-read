# Set up skills in a should-i-read checkout

**Audience:** Any AI agent (Cursor, GitHub Copilot, Claude Code, Codex) in this host workspace.

**Goal:** Link the optional strop skills, and keep the older Cursor links current. Cursor and Codex read `.agents/skills` themselves, and each computer makes its own links for Claude Code in `.claude/skills`, which git doesn't track.
MUST NOT copy skill bodies unless symlinks or junctions fail and the user approves copy fallback.

**Module path:** `github.com/xynova-labs/should-i-read`

---

## When to run

| Mode | Phases |
|------|--------|
| **Wire only** | 0 → 2 → 3 |
| **Refresh + wire** | 0 → 1 → 2 → 3 |

---

## Phase 0 — Resolve module root

From this checkout (host is the module):

```bash
ROOT="$(git rev-parse --show-toplevel)"
test -d "$ROOT/.agents/skills/should-i-read-operator" || {
  echo "missing .agents/skills/should-i-read-operator under $ROOT"
  exit 1
}
test -d "$ROOT/.agents/skills/host-classify-store" || {
  echo "missing .agents/skills/host-classify-store under $ROOT"
  exit 1
}
test -d "$ROOT/.agents/skills/hoststore-sqlite" || {
  echo "missing .agents/skills/hoststore-sqlite under $ROOT"
  exit 1
}
echo "Module root: $ROOT"
```

---

## Phase 1 — Refresh content (optional)

Only when the user asked to refresh or regenerate skill bodies. Edit files under `.agents/skills/` in place. Do not invent provider patches.

---

## Phase 2 — Wire Cursor

From the repository root:

```bash
go tool task wire-ai-copilots
```

Implementation: [`scripts/wire-cursor-skills.sh`](../scripts/wire-cursor-skills.sh). Host skills use **relative** symlinks (committed). Strop skills are optional and machine-local (gitignored); see [`docs/ai-copilots-setup.md`](../docs/ai-copilots-setup.md).

---

## Phase 3 — Verify

```bash
ROOT="$(git rev-parse --show-toplevel)"
test -L "$ROOT/.cursor/skills/should-i-read-operator"
test -f "$ROOT/.cursor/skills/should-i-read-operator/SKILL.md"
test -L "$ROOT/.cursor/skills/pimalaya-ecosystem"
test -f "$ROOT/.cursor/skills/pimalaya-ecosystem/SKILL.md"
test -L "$ROOT/.cursor/skills/host-classify-store"
test -f "$ROOT/.cursor/skills/host-classify-store/SKILL.md"
test -L "$ROOT/.cursor/skills/hoststore-sqlite"
test -f "$ROOT/.cursor/skills/hoststore-sqlite/SKILL.md"
test -f "$ROOT/AGENTS.md"
```

Pass: symlink resolves; `AGENTS.md` present.
Fail: STOP, fix the link, do not copy skill bodies without user approval.

# Issue #4 — Stage 1: Claude Code session-location docs

- **Issue**: #4 — 支持可视化 Claude Code（CLI/桌面端）的 JSONL 聊天记录
- **Track**: A (content/docs change to `README.md` + `index.html`)
- **Scope this run**: **Stage 1 only** (documentation / guidance). Stage 2 (JSONL
  parsing + rendering) is deferred — see "Deferred" below.
- **Branch**: `feat/issue4-claude-code-docs`

## Decisions captured from the user

1. **Scope = Stage 1 only.** Ship the docs first; no parser yet.
2. **Stage 2 import mechanism (when built) = File System Access API**, with a
   drag / manual fallback for browsers that don't support the directory picker
   (Firefox/Safari). Recorded here so Stage 2 doesn't relitigate it.

## Verified facts (issue demanded no fabrication — these were checked, not guessed)

| Fact | Status | Evidence |
|------|--------|----------|
| macOS CLI/TUI path `~/.claude/projects/<encoded-cwd>/<sessionId>.jsonl` | **Confirmed** | This very session lives at `/Users/lizhiwei/.claude/projects/-Users-lizhiwei-codes-claude-chat-viewer/428e9436-….jsonl` |
| cwd encoding: `/` → `-` (e.g. `/Users/lizhiwei/codes/claude-chat-viewer` → `-Users-lizhiwei-codes-claude-chat-viewer`) | **Confirmed** | Observed directory names on disk |
| JSONL shape: one JSON object per line, keyed by `type` (`user`/`assistant`/`attachment`/`mode`/`permission-mode`/`last-prompt`/`file-history-snapshot`/`summary`…); `user`/`assistant` lines carry `message{role,content}` in Anthropic block format | **Confirmed** | Parsed the live `.jsonl` |
| Linux CLI/TUI `~/.claude/projects/...` | **High confidence** | Claude Code resolves storage from `os.homedir()/.claude` on all POSIX platforms (same code path as macOS) |
| Windows CLI/TUI `%USERPROFILE%\.claude\projects\...` (= `C:\Users\<name>\.claude\projects\...`) | **High confidence** | Same `os.homedir()/.claude` convention on Windows |
| Desktop app keeps a **separate** session history from the CLI | **Confirmed** | [Official Claude Code desktop docs](https://code.claude.com/docs/en/desktop): "Each maintains separate session history." (Earlier draft wrongly claimed the same `~/.claude/projects/` folder — corrected.) |
| Desktop-app macOS path `~/Library/Application Support/Claude/claude-code-sessions/<accountId>/<orgId>/local_*.json` | **Confirmed** | [anthropics/claude-code#29373](https://github.com/anthropics/claude-code/issues/29373) (migration from `local-agent-mode-sessions` → `claude-code-sessions` in v1.1.4498); files are `local_*.json`, not `.jsonl` |
| Desktop-app Windows path (under Claude app data, e.g. `%APPDATA%\Claude\claude-code-sessions\...`); Linux has no desktop app | **High confidence** | Official docs: desktop app ships macOS + Windows only, "not available on Linux"; Windows path mirrors the macOS app-data convention |

## Hidden-directory access (per OS) — for the docs

- **macOS**: Finder `Cmd+Shift+G` → paste path; or `Cmd+Shift+.` toggles hidden files.
- **Windows**: Explorer address bar → paste path; or View → Show → Hidden items.
- **Linux**: file manager `Ctrl+H`.

## "Find it yourself" fallback (robust + honest; avoids path guessing)

- macOS/Linux: `ls ~/.claude/projects` / `find ~/.claude/projects -name '*.jsonl'`
- Windows PowerShell: `dir $env:USERPROFILE\.claude\projects`

## Work Items

### WI-1 — README: add "Claude Code (CLI/桌面端) 的会话在哪里" section
- **Acceptance**: New bilingual section lists per-OS CLI/TUI paths, how to open
  hidden dirs, and the find-it-yourself command. Clearly states the viewer can't
  yet parse `.jsonl` (Stage 2). No fabricated desktop path.
- **Proof**: Section present; every path matches the verified table; desktop is
  framed as "same folder / search to locate", not a made-up path.
- **Rollback**: revert the README hunk.

### WI-2 — index.html: on-page guidance mirroring WI-1
- **Acceptance**: A collapsible block on the landing page (matching existing
  `details`/letter visual style) repeats the per-OS locations + hidden-dir tips,
  in the existing offline/no-network style (no external assets, no scripts added
  that make network calls).
- **Proof**: Block renders; styling consistent; page still makes zero network
  requests; opening the file offline still works.
- **Rollback**: revert the index.html hunk.

## Gate commands (detected)

No build/test toolchain in repo (single static HTML, no `package.json`). Gates:
- HTML well-formedness sanity check (tag balance / no obvious breakage).
- Manual: open `index.html`, confirm landing renders and the new block expands.
- Privacy invariant: `grep` for any new `http(s)://` script/network usage — must
  remain none beyond the existing GitHub link.

## Deferred to Stage 2 (NOT in this run)

- Parse Claude Code `.jsonl` (map `message.content` blocks → existing renderer;
  skip meta line types; handle `role` vs the export's `sender`; dedup sidechains).
- Directory import via **File System Access API** + drag/manual fallback.
- Auto-list all sessions under an authorized directory.
- Preserve the "纯前端 / 不上传" privacy promise; cross-OS + cross-browser test.

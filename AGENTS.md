<!-- BEGIN:digg-org-rules -->
<!-- Copied from digg-consulting/ORG-RULES.md by sync-org-rules.sh. Edit the master, not this block. -->

## Org rules (digg-consulting)

These rules apply to every repository in github.com/digg-consulting. This repo's own rules follow in the next section; where they conflict, the repo's rules win.

- **Git identity:** commit as David Gadoury <gadouryd@gmail.com>. Commit messages list only the human author: no `Co-authored-by` or other trailers for Claude, Cursor, Kilo or any AI tool.
- **Remotes:** `origin` is `git@github.com:digg-consulting/<repo>.git`; the default branch is `main`.
- **Pushing:** pushing through Claude's GitHub integration is fine. Never force-push, rewrite pushed history or delete remote branches without asking first.
- **Before every commit:** run `git status` and read what is staged. Never commit secrets (`.env`, API keys, tokens, private keys) or customer data (call transcripts, participant lists, client billing data).
- **Tests:** run the repo's tests before committing code changes; the commands are in the repo section below.
- **Handoffs:** handoff notes go in `docs/handoffs/handoff-<topic>-<YYYY-MM-DD>.md` and are committed.
- **Agent config:** project rules live in `AGENTS.md` (this file); `CLAUDE.md` only imports it. Don't add rules to `.cursor/`, `.kilo/rules/` or `.kilocode/rules/`. Commit `.claude/settings.json`; keep `.claude/settings.local.json` and `CLAUDE.local.md` gitignored.
- **Config and cache paths:** tools follow XDG under the `digg/<tool>` namespace: `~/.config/digg/<tool>/`, `~/.cache/digg/<tool>/`.

<!-- END:digg-org-rules -->

## This repo: offline-video-scribe

Offline Video Scribe (OVS): turns a video into `.txt`, `.srt` and `.vtt` locally with mlx-whisper. Python 3.12+, uv, CLI `offline-video-scribe` (`ovs`).

- **Setup:** `./install.sh` for development (includes test dependencies), or `uv sync`.
- **Tests:** `uv run python -m pytest`
- **Docs:** `docs/INSTALL.md`, `docs/INSTALLER.md`, `docs/HUGGINGFACE.md`, `docs/RELEASE.md`.
- Videos, transcripts and models stay outside this repo; never commit them. Keep `uv.lock` committed.

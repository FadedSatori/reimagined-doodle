# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Persistence (applies to every session)

- This GitHub repo is the only store of record. Nothing lives in a Claude session, scratchpad, `/tmp`, or a chat reply. Anything not committed and pushed is treated as lost.
- Before ending a session or reporting work done: commit, push, then confirm with `git ls-remote origin <branch>` that the remote head equals local `HEAD`.
- Documents, notes, research, exports and generated artifacts go into the repo in the folder where they belong. If a hosted copy also exists (Artifact, Notion, Drive), the repo copy is canonical.
- `claude/*` and `ccr-*` branches are staging, not storage. Open a PR for them, and tell the owner what is still unmerged.
- Never commit secrets. Keep keys in `.env` (gitignored) or the owner's secret store.

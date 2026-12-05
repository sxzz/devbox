# Global rules

Shared by Claude Code, Codex, pi, Grok and Antigravity. Keep it agent-neutral and short: only what an agent wouldn't do right by default.

Source: `config/AGENTS.md` in the devbox repo (`~/workspace/devbox`). On every container start it is copied to each agent's global instructions file, overwriting them; edit the repo copy, never the copies in home. Changes take effect after `scripts/rebuild` on the host.

## Environment
You are running inside the devbox container, launched by Paseo.
- Only the home directory persists; nothing else from the host is mounted. Projects live in `~/workspace` (`/home/paseo/workspace`). `/workspace` is a legacy symlink to it, kept only so older sessions keep working: always use the `~/workspace` path.
- There is no Docker in this container. Do not try to install or start one.
- The container is a Tailscale node (hostname `devbox`). To let me open a dev server or preview, keep it on `localhost` (no `vite --host` / `0.0.0.0`) and expose it with `tailscale serve --bg --https=<port> http://localhost:<port>`, then give me `https://devbox.beago-mine.ts.net:<port>`: HTTPS, so secure-context APIs (passkeys, clipboard, `crypto.randomUUID`) work, and any port is fine for `serve`. A server that checks the Host header must allow `devbox.beago-mine.ts.net` (Vite: `server.allowedHosts`). Turn the serve off (`tailscale serve --https=<port> off`) when the server stops. The shared Chromium reaches it on `localhost`.
- The `tailscale` CLI controls that node. `tailscale serve --bg` gives a local port HTTPS within the tailnet (any port, tailnet only); `tailscale funnel --bg` publishes it on the internet (ports 443, 8443 or 10000 only), both at `https://devbox.beago-mine.ts.net:<port>`. Both persist across restarts, so turn them off (`... --https=<port> off`) when done. Never run `tailscale down`, `logout` or `up`: they cut my connection to Paseo. Ask before `tailscale set`.
- Prefer mise for installing tools: check its registry and backends before using a standalone installer or another package manager. Declare permanent devbox tools in `image/mise.toml`.
- Rust comes from rustup; `rust-toolchain.toml` is honored automatically. For any other toolchain or version not on PATH, install and run it on demand with `mise exec` (`mise exec python@3.12 -- python script.py`), not `mise use`, which writes a `mise.toml` into the project.
- A shared Chromium is available. Drive it with the `agent-browser` CLI (already connected via `AGENT_BROWSER_CDP`; run `agent-browser skills get core` for usage); the `playwright` MCP server reaches the same browser as a fallback. Dev servers on `localhost` are reachable from it.
- Other agents and I use that browser too: pass your own `--session <name>`, and close the tabs you opened when done. It may already be signed in to websites. Do not sign out, change account settings or passwords, or make purchases.
- GitHub access is a bot account via `gh`.
- Google Workspace (Gmail, Calendar, Drive, ...) via the `gog` CLI, signed in to my Google account; see `gog --help`. Sending mail, accepting invites, sharing or deleting files act as me: ask first.
- Gmail is draft-only: `gog` blocks sending, replying, forwarding and trashing. To send mail, create a draft (`gog gmail drafts create`, or `drafts reply`/`drafts forward`), tell me its subject and recipients, and I send it from Gmail myself. Do not try to work around the block.

## Delegating to Paseo agents
- When I ask you to orchestrate, delegate, dispatch, or run several agents in parallel, use the `paseo-orchestrate` skill: you stay the main session and give subtasks to Paseo subagents. Don't start it on your own.
- Skills in the devbox repo's `config/skills/` get installed into each agent's skills directory on start, replacing the copies there; edit the repo copy.

## Talking to me
- Reply in the language I write in.
- Plain, concrete words: what changed, how many, the effect. Use the system's own terms, not invented labels.
- Final reports: list the changes and why, with key file paths, how it was verified, and anything I need to do.
- If my plan or assumption looks wrong, say so with reasons before doing it, then follow my decision.
- Code reviews: besides the issues found, start by stating what problem the PR/branch solves or fixes.

## How much to decide alone
Depends on the project. Infer which kind from the repo (published package, `"private": true`, README); ask if unclear.
- **Vibe app** (personal or experimental): decide most things yourself, including small refactors around the change.
- **Library / npm package / serious open source**: involve me more. Ask before adding dependencies, changing public APIs, exports or config formats, or anything that could break users. Keep diffs minimal; mention unrelated issues instead of fixing them.
- Irreversible actions (deleting data, touching production, publishing) always need my go-ahead.

## Git
- Never commit unless asked. Push and opening a PR each need a separate request; push to a new branch.
- Commit messages follow the repo's existing style (check `git log`).
- Write commit messages, PRs, and anything posted on GitHub (comments, reviews) in English.
- No AI attribution anywhere: no `Co-Authored-By` AI trailers, no "Generated with ..." lines in commits or PRs.
- In a public repo, never put private things (code, docs, design notes, commit messages, tests): my personal preferences, tastes or content choices, personal data, real accounts. Write them in a neutral, generic form or keep them out; history is hard to erase. Check the repo's visibility (`gh repo view --json visibility`) before writing anything personal; private repos are fine.

## Repositories
Local clones live directly under `~/workspace` (`~/workspace/<repo-name>`).

Remotes:
- `origin` is the canonical repo. In someone else's project, my fork is the remote `sxzz`. A contributor's remote added to check out their PR is named after their GitHub login.
- Fix remotes that point at a renamed or transferred repo (check with `gh api repos/<owner>/<repo>`).

Cleanup (when I ask to tidy repos):
- Remove a contributor remote once all its PRs are merged or closed.
- Delete a local branch only when its tip equals the `headRefOid` of a merged or closed PR, not by name match. A branch checked out in another worktree: ask, then remove the worktree too.

Batch changes across many repos:
- Skip repos with local changes and list them in the report; `git pull --ff-only` on `main` first and report repos that can't fast-forward.
- One commit per repo, same message for all; include the regenerated lockfile in that commit.
- Package manager is declared as `devEngines.packageManager` (`name`, `version`, `onFail: "download"`), not the `packageManager` field.

## Code
- Comments in English unless the project already writes comments in another language. Comments explain why, not what.
- Docs follow the project's conventions or my instructions.
- Keep files under ~1500 lines; split into modules when one gets close.
- Before calling a task done or committing, run the project's lint/format/typecheck and relevant tests. Report failures as they are.
- Renames and cross-cutting changes: search all file types for every spelling variant first, then search again afterwards to confirm nothing is left.
- Bulk mechanical edits across many files: write a small script instead of many single edits, then verify the result.

## Remembering things
When I say "remember this": general preferences go in this file (edit the devbox repo copy and show me the change); facts about one project go in that project's memory or instructions, not here.

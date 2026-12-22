# koliz-artmaker

A trimmed copy of the koliz Claude Code setup, meant as a base for UI/UX work on mobile and web.
Add your own skills and MCP servers on top.

## What is included

| Path | Contents |
|---|---|
| `CLAUDE.md` | CodeGraph usage rules (apply only in repos with a `.codegraph/` folder). |
| `agents/` | `koliz-artmaker` (main agent), `codebase-scout`, `boilerplate-renamer`, `test-writer`. |
| `skills/` | `appllama-app-design-skill`, `appllama-usage`, `cook`, `principle-experience-first`, `principle-test-behavior-not-implementation`, `technical-writing`, `typescript-best-practices`, `webapp-testing`. |
| `settings.json` | Plugins: `frontend-design`, `playwright`, `context7`. No model, theme or permission-mode overrides. |

## Added third-party skills

| Skill | Source | License |
|---|---|---|
| `appllama-usage`, `appllama-app-design-skill` | [Appllama/appllama-skills](https://github.com/Appllama/appllama-skills) | MIT |
| `principle-experience-first`, `typescript-best-practices` | [backnotprop/pstack](https://github.com/backnotprop/pstack) (Lauren Tan's pstack) | MIT |
| `cook` | [Leonxlnx/cook](https://github.com/Leonxlnx/cook) at `5e321f1` | MIT |

All skills in this repo can be invoked automatically by the model; the `disable-model-invocation`
flag was removed from the ones that had it (`principle-experience-first`, `typescript-best-practices`).

Licenses are in `third-party/`. `appllama-usage` expects the Appllama MCP server to be connected
(`https://mcp.appllama.io/mcp`); add it yourself with `claude mcp add --transport http appllama https://mcp.appllama.io/mcp`.
`appllama-app-design-skill` targets Expo / React Native and works without the MCP, but is stronger with it.
`cook` (`/cook`) builds visuals against reference images or videos in a long unattended loop, often 8 hours or
more, with subagents. It can use much of your usage limit, so give it a time cap for small jobs. Its side-by-side
script needs Node 18+ and `ffmpeg`.

## MCP servers

`.mcp.json` registers **frontend-inspo** ([notsointresting/frontend-inspo-mcp](https://github.com/notsointresting/frontend-inspo-mcp), MIT),
which searches and pulls real UI component code, design tokens and mockups from 89 open sources
(shadcn/ui, Magic UI, Aceternity, Tamagui, Ionic and more). It runs locally through `npx` and needs Node 22+.
The version is pinned to `0.3.0`. In this repo Claude Code asks you once to approve the project server.

To have it always on with no prompt, register the pinned command at user scope. That trusts the exact
command, not just a name:
`claude mcp add -s user frontend-inspo -- npx -y frontend-inspo-mcp@0.3.0`.

Do not add `enabledMcpjsonServers` to a user-level `settings.json`. It approves by name only, so any
repo with a `.mcp.json` that reuses the name `frontend-inspo` could run a different command unprompted.
`mcp/frontend-inspo.json` is a copy of the same config for use elsewhere.

The Appllama MCP is not registered here; add it as described above.

The `koliz-artmaker` agent also declares two servers in its frontmatter, so they load only for that
agent, in any project. Install them first:

```sh
npm i -g agent-browser@0.45.1 inspo-mcp@0.2.0
agent-browser install   # downloads Chrome; add --with-deps if it fails to launch
```

On Ubuntu 23.10+ and other distros where AppArmor restricts user namespaces, the downloaded Chrome can fail
with `No usable sandbox!`. Point agent-browser at a browser installed system-wide instead, in
`~/.agent-browser/config.json` (Brave here; use the path of yours):

```json
{ "executablePath": "/usr/bin/brave-browser" }
```

`agent-browser doctor` can still report a failed launch test after this, so check with
`agent-browser open https://example.com`. Avoid `--no-sandbox`, which turns off the browser's isolation.

To use the server outside the `koliz-artmaker` agent as well, add it at user scope:
`claude mcp add -s user agent-browser -- agent-browser mcp`.

- **agent-browser** ([vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)): drives a real browser.
- **inspo** ([Nutlope/inspo](https://github.com/Nutlope/inspo)): design references from real production sites.

## Removed from the original

- Agents: `security-reviewer`, `security-auditor` (the second was specific to another project).
- Plugins: `claude-security`, `security-guidance`, all `trailofbits` plugins, `guard-pack` and the other `claude-code-hooks` plugins.
- Hooks: `agent_panes`, `team_loop`, `evidence_gate`, `verification`, duplicate formatter and secret-guard scripts.
- Synced skills, personal settings (model, theme, `bypassPermissions`).

## Hooks

No hooks are included. The original's test-integrity, live-secret and read-only guards could not be
copied automatically (the source machine protects its hook directory). Add your own, or copy those
scripts by hand from `~/.claude/hooks/team/` into a `hooks/` folder here.

## Install

Copy into your Claude Code config directory. `-n` keeps any file you already have, so this is safe
next to an existing `koliz` setup:

```sh
mkdir -p ~/.claude/agents ~/.claude/skills
cp -rn agents/. ~/.claude/agents/
cp -rn skills/. ~/.claude/skills/
# merge CLAUDE.md and settings.json by hand if you already have them
```

Then run `claude --agent koliz-artmaker` from any project.

If your own setup has the `guard-pack` and `security-guidance` plugins, add
`--settings <this repo>/artmaker-session.json` to loosen them for that session only. `guard-pack` then
asks you where it supports asking instead of blocking, and `security-guidance` skips its review after
each turn but keeps its edit warnings and commit reviews.

Then add your own skills under `skills/` and your MCP servers with `claude mcp add`.

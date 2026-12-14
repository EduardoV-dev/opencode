# OpenCode configuration

My OpenCode v2 setup: Build for making changes, Plan for read-only research, and a shared set of skills for coding, review, and project setup.

## Install

Install [OpenCode v2](https://opencode.ai/docs/) and make sure Node.js and npm are on your `PATH`. If `~/.config/opencode` already exists, back it up before cloning.

```sh
git clone https://github.com/EduardoV-dev/opencode.git ~/.config/opencode
npm --prefix ~/.config/opencode ci --legacy-peer-deps
```

Run `opencode` from a project directory. If you install this repo somewhere else, update the `skills` and `instructions` paths in `opencode.jsonc`.

## Agents and skills

- **Build** is the default. It can edit files and run commands; selected destructive commands require approval.
- **Plan** can inspect files, research, and discuss changes in chat. Switch to Build to apply them.

All bundled skills live in [`.agents/skills/`](.agents/skills/). Add a skill as `.agents/skills/<id>/SKILL.md`, with any scripts or reference files beside it. To invoke one in chat, mention its ID, for example `@grilling`. `AGENTS.md` describes the shared workflow, and `i-have-adhd` is loaded by default as a response style.

## Configuration

| File | What to change there |
| --- | --- |
| [`opencode.jsonc`](opencode.jsonc) | Agent permissions, skill discovery, default instructions, and MCP servers |
| [`cli.json`](cli.json) | OpenCode v2 terminal UI settings and the subagent statusline plugin |
| [`tui.json`](tui.json) | Legacy v1 TUI settings retained for reference |
| [`skills-lock.json`](skills-lock.json) | Source revisions for the `ev-*` skills |

## Local integrations

The MCP entries reflect my Linux setup. Engram and Headroom use local executable paths, CodeGraph runs from `PATH`, and Serena starts with `uvx`. Playwright uses `npx` and expects a Chrome DevTools endpoint on port `9222`. Context7 uses a remote endpoint. Adjust or disable the entries you don't use in `opencode.jsonc`.

The install command restores the pinned statusline plugin that `cli.json` loads from `node_modules`. Keep `service.json` and `.env` files local; they can contain credentials.

## Skill licenses

The `ev-*` skills come from [EduardoV-dev/skills](https://github.com/EduardoV-dev/skills) and are distributed under [Apache 2.0](.agents/skills/LICENSE-APACHE-2.0). License files supplied with individual skills are kept beside their `SKILL.md`.

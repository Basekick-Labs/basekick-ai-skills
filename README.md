# Basekick's agent skill

The [Basekick](https://basekick.ai) skill for coding agents: the safety rules your agent follows when it uses the `basekick` CLI or its MCP server, short. It is the same file the docs serve at https://basekick.ai/docs/agents/basekick/SKILL.md.

## Install

```sh
npx skills@1.11.0 add https://github.com/basekick-labs/basekick-ai-skills --skill basekick -g -y -a claude-code -a codex -a opencode
```

Run it from your home directory. It installs `skills/basekick` into your own skills folder, `~/.agents/skills/basekick`, which the installer uses for Codex, Cursor and other agents, and links it into `~/.claude/skills/basekick` for Claude Code. It needs Node.js 22.20 or later, and `git`. The `skills` installer reports installs to skills.sh unless `DISABLE_TELEMETRY=1` is set. Read [`skills/basekick/SKILL.md`](skills/basekick/SKILL.md) before you install it: your agent follows it.

To install it by hand, or for another agent, see https://basekick.ai/docs/agents#install-the-skill.

## About this repository

It is generated from Basekick's docs: a change made here is overwritten by the next sync. To report a problem, see https://basekick.ai/docs/support.

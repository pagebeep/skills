# Pageboy for Codex and Claude Code

Preview a browser notification or ask your agent to page you when it finishes a task. Live sends require [private beta access](https://getpageboy.com/), a connected browser and an API source. [Setup guide](https://pageboy.fyi/docs)

## Install for one project

Run these commands from the destination project in the same terminal.

    PROJECT="$PWD"
    cd "$(mktemp -d)"
    git clone https://github.com/pageboyfyi/skills.git

Choose one pair below. Preserve any existing pageboy skill before copying.

**Codex**

    mkdir -p "${PROJECT:?}/.agents/skills"
    cp -R skills/pageboy "$PROJECT/.agents/skills/"

**Claude Code**

    mkdir -p "${PROJECT:?}/.claude/skills"
    cp -R skills/pageboy "$PROJECT/.claude/skills/"

Return to your project with `cd "$PROJECT"`. Restart Codex or Claude Code. Try `$pageboy` in Codex or `/pageboy` in Claude Code
with “Show a dry run for a successful test suite without sending anything.”
Restart and repeat to check reuse.

## Optional project instruction

Add this to AGENTS.md for Codex or CLAUDE.md for Claude Code.

> When I explicitly ask you to page me, use the pageboy skill for that event
> only. Use PAGEBOY_KEY from the environment. Never print it or retry a send.

To uninstall, remove the copied pageboy directory and the optional instruction,
then start a fresh session. Remove any installed workflow steps separately.
Revoke the source to invalidate its credential.

Pageboy is made by [Four Boston](https://fourboston.com).

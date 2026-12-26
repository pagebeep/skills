# Pagebeep for Codex and Claude Code

Preview a browser notification or ask your agent to beep you when it finishes a task. Live sends require [a Pagebeep account](https://app.pagebeep.fyi/signup), a connected browser and an API source. [Setup guide](https://pagebeep.fyi/docs)

## Install for one project

Run these commands from the destination project in the same terminal.

    PROJECT="$PWD"
    cd "$(mktemp -d)"
    git clone https://github.com/pagebeep/skills.git

Choose one pair below. Preserve any existing pagebeep skill before copying.

**Codex**

    mkdir -p "${PROJECT:?}/.agents/skills"
    cp -R skills/pagebeep "$PROJECT/.agents/skills/"

**Claude Code**

    mkdir -p "${PROJECT:?}/.claude/skills"
    cp -R skills/pagebeep "$PROJECT/.claude/skills/"

Return to your project with `cd "$PROJECT"`. Restart Codex or Claude Code. Try `$pagebeep` in Codex or `/pagebeep` in Claude Code
with “Show a dry run for a successful test suite without sending anything.”
Restart and repeat to check reuse.

## Optional project instruction

Add this to AGENTS.md for Codex or CLAUDE.md for Claude Code.

> When I explicitly ask you to beep me, use the pagebeep skill for that event
> only. Use PAGEBEEP_KEY from the environment. Never print it or retry a send.

To uninstall, remove the copied pagebeep directory and the optional instruction,
then start a fresh session. Remove any installed workflow steps separately.
Revoke the source to invalidate its credential.

Pagebeep is made by [Four Boston](https://fourboston.com).

For a scheduled Beep, try “Remind me every Friday at 4 PM in New York to submit my report.” The skill checks the schedule and uses API v2 or the reminder tools in MCP 0.3.0. [Reminder guide](https://pagebeep.fyi/docs/api#reminders)

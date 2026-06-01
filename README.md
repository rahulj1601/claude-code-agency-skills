# Claude Code Agency Skills

Copy-paste [Claude Code](https://www.anthropic.com/claude-code) skills for running an AI agency. From the AI Agency OS program.

Build a skill once, reuse it on every client.

## Install

Clone, then copy the skills into your Claude Code skills folder:

```bash
git clone https://github.com/rahulj1601/claude-code-agency-skills.git
# global (all projects)
cp claude-code-agency-skills/skills/*.md ~/.claude/skills/
# or per project
cp claude-code-agency-skills/skills/*.md .claude/skills/
```

Restart Claude Code, then run any skill as a slash command.

## Skills

| Skill | What it does | Run |
|-------|--------------|-----|
| caption | Caption short-form video + update Trello | `/caption <video>` |
| proposal | Sales call to proposal + Stripe link + PDF | `/proposal <fireflies-id>` |
| meeting-prep | One-page brief before a call | `/meeting-prep <name>` |
| mass-email | Personalise a cold opener for every lead in a CSV | `/mass-email <leads.csv>` |
| onboard-client | Spin up a new client from their intake form | `/onboard-client <form>` |
| weekly-content | One asset to a week of content in Trello | `/weekly-content <asset>` |
| ai-audit | Discovery inputs to a ranked automation roadmap + PDF | `/ai-audit <folder>` |

## CLAUDE.md

`CLAUDE.md.template` is a starter project briefing. Drop a filled-in `CLAUDE.md` in any project root so Claude reads your stack, voice, and rules every session.

## Notes

- Most skills assume the matching MCP server is connected (Fireflies, Stripe, Notion, Trello, Google Calendar). See the MCP & Skills Library in the program.
- Never put secrets in a skill file. Keep them in environment variables.

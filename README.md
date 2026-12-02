# PermitClash MCP skill

An open-source agent skill in the open **Agent Skills** format (a `SKILL.md` file with name/description frontmatter) that teaches MCP clients such as Claude.ai, Claude Code and other agents how to use the **PermitClash** Atlassian MCP server well.

PermitClash is a permit-to-work interlock for Jira. It blocks a permit from being approved when it clashes with another live permit, for example hot work next to an open flammable-gas permit. Its Forge app exposes five **read-only** MCP tools:

| Tool | Answers |
|---|---|
| `check-issue-permit` | Is permit PTW-14 safe to approve? Why is it blocked? |
| `check-permit` | Is a proposed job (zone, hazards, time, contractor) safe before it goes into Jira? |
| `next-safe-slot` | When is the earliest clash-free time? |
| `site-topology` | Which zones, neighbours, rules, contractors and site conditions does this site have? |
| `permit-holder-check` | Is the responsible person double-booked (via Atlassian Teamwork Graph), and who in their team could cover? |

## The rule the skill enforces

**AI explains, rules decide.** The PermitClash rules engine makes every safety decision. The skill tells the agent never to call a permit safe unless a tool said so, never to suggest a way around a block, and never to claim it changed anything in Jira.

PermitClash enforces administrative permit clash rules in Jira. It never replaces physical lockout/tagout, a gas detector, or the person in authority on site.

## Example prompts

- "Is PTW-14 safe to approve? If not, why, and when is the next safe slot?"
- "Can weld-brothers do hot work in B-Workshop tomorrow 13:00–15:00?"
- "Who is responsible for FAC-279, are they double-booked, and who could cover?"

## Use it

1. Have a Jira admin install PermitClash and switch on "Expose tools to MCP-compatible apps" for it.
2. Add the app's Forge MCP URL (`https://mcp.atlassian.com/forge/<app-id>`) as a custom connector in your MCP client and sign in with your own Atlassian account.
3. Add this skill to your client:
   - **Claude Code:** copy this folder to `~/.claude/skills/permitclash-mcp/` (or `.claude/skills/permitclash-mcp/` in a project).
   - **Claude.ai:** upload the folder as a skill (Settings → Capabilities → Skills).
   - **Other agents:** put the contents of `SKILL.md` in the system prompt or instructions.

All examples use invented demo data. The skill contains no secrets, tokens, account names or site URLs.

## Contact

support@permitclash.com

## License

MIT. See [LICENSE](LICENSE).

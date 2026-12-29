# Noux for Claude

Use your Noux digital sales rooms in Claude, Cowork, and Claude Code. Prepare for customer meetings, draft follow-ups, spot deals that need attention, and turn next steps into mutual action plans with your buyers.

## What's included

| Skill | What it does |
| --- | --- |
| Meeting prep and follow-up | Builds a briefing from past calls, room activity, buyer comments, and open action items. After a recorded call, it summarizes the discussion and drafts a comment for the room. |
| Deal health review | Shows which deals are hot, steady, stalled, or at risk. It explains each assessment using visits, comments, plan progress, and e-signature status. This skill is read-only. |
| Mutual action plans | Highlights overdue and upcoming items, turns a call or written notes into tasks, and updates owners, due dates, and status. |

## Getting started

You need a Noux account in an organization that uses Noux. Your room permissions still apply in Claude.

1. Install the Noux plugin from the Claude directory.
2. When Claude prompts you to connect, sign in at [noux.app](https://noux.app) and review the requested access.
3. Ask Claude about a customer or deal. Replace Acme in these examples with a customer in your rooms.

- “Prepare me for my next meeting with Acme.”
- “Which of my deals have stalled, and why?”
- “Turn yesterday’s call with Acme into action items with owners and due dates.”

## What this plugin runs, reads, and sends

The plugin provides skill instructions and a connection to the Noux MCP server at `https://mcp.noux.app/mcp`, operated by Noux. It runs no local scripts and has no data store of its own. Sign-in uses OAuth at [noux.app](https://noux.app).

**Reading data.** Claude sends tool requests to Noux and receives the results needed to answer your question. Depending on your request and permissions, results can include rooms, members, visitors, invitations, comments, conversations, room activity, mutual action plans, and e-signature status. Noux Notetaker results can include meeting transcripts, summaries, and coaching notes.

**Making changes.** The meeting and action plan skills show you the exact comment or proposed plan changes first. They post a room comment or create or update a plan and its items only after you confirm in chat. Noux may then email the people assigned to or following a changed plan item, and send them due date reminders. With read-only access, you can still review drafts and proposed changes.

**Other Noux actions.** The connection also gives Claude the other Noux tools. When you ask, and your permissions allow it, Claude can create rooms, send invitations and update emails, add, move, or delete materials, use Quick Send, and connect rooms to deals in your CRM. The three skills don't use these tools. Whether Claude asks before each action depends on your tool permission settings in Claude.

## Privacy and support

Read the [Noux privacy policy](https://nouxdigital.com/privacy-policy) and [MCP documentation](https://docs.nouxdigital.com/mcp/overview). For help, visit [Noux support](https://noux.app/support) or email [support@nouxdigital.com](mailto:support@nouxdigital.com).

## License

[MIT](LICENSE)

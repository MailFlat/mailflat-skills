---
name: mailflat-mcp
description: Run the MailFlat MCP server so an MCP client (Claude Desktop, Cursor, or any other) can open inboxes and read codes as tools. Use when the agent works through MCP rather than an SDK.
---

# MailFlat over MCP

The same API as the SDKs, exposed as MCP tools by the `mailflat-mcp` server.

MailFlat addresses are permanent; only the messages inside them expire. Nothing here is a throwaway address.

## Run it

```bash
# zero-install, isolated (recommended)
MAILFLAT_API_KEY=mf_live_... uvx mailflat-mcp

# or install it once
pipx install mailflat-mcp
MAILFLAT_API_KEY=mf_live_... mailflat-mcp
```

## Point a client at it

```json
{
  "mcpServers": {
    "mailflat": {
      "command": "uvx",
      "args": ["mailflat-mcp"],
      "env": { "MAILFLAT_API_KEY": "mf_live_..." }
    }
  }
}
```

## Tools

| Tool | Arguments | What it does |
| --- | --- | --- |
| create_inbox | prefix? · label? · retention_hours? · subdomain? · domain? | Opens a real inbox and returns its address. Pass domain to open it on one of your verified domains. |
| list_inboxes | none | Every inbox this API key can see. |
| read_messages | address · direction? | Messages in an inbox, newest first. Received mail unless you ask for 'out' or 'all'. |
| wait_for_otp | address · timeout? | Polls until a one-time code arrives, then returns it. |
| wait_for_message | address · timeout? | Polls until a new message ARRIVES. Ignores mail the agent itself sent. |
| send_email | address · to · subject? · body? · html? · cc? · bcc? | Sends a DKIM-signed email from the inbox. Accepted for delivery (202); the queue does the sending. |
| reply | address · message_id · body? · html? · cc? · bcc? | Answers a message in the SAME conversation. Recipient, Re: subject and threading headers are filled in. |
| wait_until_sent | address · message_id · timeout? | Answers 'did that mail actually go out?'. delivered:true once it did; a timeout means STILL QUEUED, not lost, so don't resend. |
| mark_read | address · message_id | Marks one message read, so the next poll can skip it. |
| burn_inbox | address | Deletes every message but KEEPS the address. |
| delete_inbox | address | Deletes the inbox and every message in it. |
| delete_message | address · message_id | Deletes one message; the inbox itself stays. |
| list_calendar_events | address · include_cancelled? | Meetings from calendar invitations the inbox received, soonest first, with this inbox's answer (my_status). |
| rsvp_to_invite | address · event_id · response · comment? | Accepts, declines or tentatively accepts an invitation. The organizer's Google or Outlook calendar shows the answer. |
| create_calendar_event | address · title · start · attendees · end? · duration_minutes? · timezone? · all_day? · location? · description? · optional_attendees? · message? | Schedules a meeting with the inbox as organizer and emails the invitations. Attendees see Yes / No / Maybe in Gmail, Outlook or Apple Calendar; their answers show up in list_calendar_events. |
| update_calendar_event | address · event_id · title? · start? · end? · duration_minutes? · timezone? · location? · description? · message? | Moves or edits a meeting the inbox organized. The same event updates in every calendar, and a new time asks everyone again. |
| cancel_calendar_event | address · event_id · message? | Cancels a meeting the inbox organized. It disappears from the attendees' calendars. |
| get_calendar_feed | address | Read-only subscribe link for the inbox's calendar, for a person to add in Google Calendar, Apple Calendar or Outlook. The same link comes back on every call. |
| rotate_calendar_feed | address | Replaces the subscribe link. The old one stops working at once; use it when the link leaked. |

Everything the server can do. The Vercel AI SDK suite and the LangChain toolkit expose the same nineteen. send_email and reply take cc and bcc but NOT attachments. File bytes would have to travel through the model's context, which is expensive for a small file and impossible for a large one. Attach files from an SDK instead; the tools are the model's surface, the SDK is your code's.

## Core rules

- The server authenticates with `MAILFLAT_API_KEY` from the environment. It never takes a key as a tool argument.
- Getting a key needs a human once: sign-up is open and free at https://mailflat.net/signup, no card needed. Create the key under Agents -> API keys. Tick "Read messages" (`inbox:read`, on by default) and "Create and delete inboxes" (`inbox:manage`); a key that only reads cannot open an inbox and the first call fails with 403. An agent cannot issue itself a key today, whatever permissions it holds.
- The address comes from `prefix`; `label` is a display name.
- When a tool call fails, check the key first: the same key against the REST API tells you in one request whether the problem is auth or the tool.
- Encrypted inboxes return no body and no code through MCP either. Use plain-text agent inboxes.

## References

- [MailFlat MCP server: an inbox for any AI client](https://mailflat.net/docs/ai/mcp)
- [Using MailFlat with Claude Desktop](https://mailflat.net/docs/ai/claude-desktop)
- [Using MailFlat with Cursor](https://mailflat.net/docs/ai/cursor)
- [Agent API and MCP reference](https://mailflat.net/docs/api/agent-api)
- [Full documentation as one file](https://mailflat.net/llms-full.txt) - every page as plain markdown
- Any documentation page also serves raw markdown: add `.md` to its URL

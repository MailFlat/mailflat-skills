# MailFlat agent skills

Skills that teach an AI agent how to use [MailFlat](https://mailflat.net): real, permanent
email inboxes it can open from code, read one-time codes from, and send mail through.

## Install

```bash
npx skills add MailFlat/mailflat-skills
```

That installs every skill below into your agent's skills directory. To install just one,
point at its folder:

```bash
npx skills add MailFlat/mailflat-skills/skills/mailflat-otp
```

## What is in here

| Skill | Use it when |
| --- | --- |
| `mailflat` | The agent needs its own email address, or an end-to-end test of a signup flow. Start here. |
| `mailflat-otp` | A signup, login or 2FA flow sends a code the agent has to read back. |
| `mailflat-send` | The agent has to send, reply, notify, or test an inbound pipeline. |
| `mailflat-inboxes` | The agent manages addresses: per test, per task, or per customer. |
| `mailflat-mcp` | The agent works through MCP rather than an SDK. |

## Before an agent can use any of this

MailFlat is in invited early access, so public sign-up is not open yet. A human requests
access at [mailflat.net/signup](https://mailflat.net/signup), creates an account key under
**Agents -> API keys**, and hands it to the agent as `MAILFLAT_API_KEY`. An agent cannot
issue itself a key today.

## Also machine-readable

- [llms.txt](https://mailflat.net/llms.txt) - documentation index written for models
- [llms-full.txt](https://mailflat.net/llms-full.txt) - the entire documentation site as one file
- Any documentation page serves raw markdown: add `.md` to its URL
- [/agent/skill.md](https://mailflat.net/agent/skill.md) - the core skill, hosted

## Generated, not hand-written

Every file under `skills/` is generated from the MailFlat source tree, where the code
examples, the endpoint tables and the install commands already live. Nothing here is a
second copy maintained by hand, so a skill cannot quietly drift away from the SDK it
describes. Corrections belong upstream: open an issue at
[mailflat.net/support](https://mailflat.net/docs/troubleshooting) or email
support@mailflat.net.

## Licence

MIT.

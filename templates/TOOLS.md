# TOOLS.md — Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Environment-specific details:
- API endpoints and account IDs
- Calendar IDs (you WILL forget these)
- Discord server/channel IDs
- SSH hosts and aliases
- Preferred voices for TTS
- Any gotchas specific to your setup

## Email

```
# Example
- **Provider:** himalaya (IMAP/SMTP)
- **Account:** [your-agent-email]
- **Signature file:** `email-signature.html`
- **Gotcha:** himalaya doesn't auto-append Gmail signatures — must embed in HTML body
```

## Calendar

```
# Example — list ALL calendars the agent should check
- **Primary:** your-email@gmail.com
- **Work:** your-email@company.com
- **Script:** scripts/calendar.mjs
- ⚠️ ALWAYS check BOTH calendars for availability
```

## Discord

```
# Example
- **Personal server:** guild ID [xxx]
  - #general: channel ID [xxx]
  - #scheduling: channel ID [xxx]
- **Agent bot ID:** [xxx]
- **Your user ID:** [xxx]
```

## Notion

```
# Example
- **Database ID:** [xxx]
- **API token:** stored in .env as NOTION_API_KEY
```

## Other Integrations

Add sections as you add integrations. This is your cheat sheet.

---

_Keep this updated. Future-you will thank present-you._

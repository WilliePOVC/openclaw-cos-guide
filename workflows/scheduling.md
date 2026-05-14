# Scheduling Assistant Workflow

## Overview

Autonomously handle meeting scheduling when CC'd on intro/scheduling emails. The agent picks up the email, checks calendar availability, proposes times, and handles the back-and-forth until the meeting is confirmed.

## Trigger

Your human CCs the agent's email address on an intro or scheduling email. Example:
> "Looping in [Agent] from our team who can suggest some times."

## Process

### 1. Detect the Email
- Heartbeat picks up new unread email where the agent is in To/CC
- Check `scheduling-state.json` — has this thread already been handled?

### 2. Parse the Context
- Who is the counterparty? (name, email, timezone if detectable)
- What's the meeting about?
- Any duration preferences mentioned?
- Default: 30 minutes, Google Meet / Zoom

### 3. Check Calendar Availability
- **Check ALL calendars** for the next 1-2 weeks
- Find 3-5 open slots during business hours
- Avoid back-to-back meetings (leave 15-min buffers if possible)
- If the counterparty is in a different timezone, include both timezone conversions

### 4. Send Availability Email
- Reply to the thread (Reply-All minus the agent's own address)
- BCC your human (so they have visibility)
- Professional tone, brief intro, list of times
- Include both timezones if international

**Template:**
```
Hi [Name],

Great to connect! I'm [Agent Name] on [Human]'s team — helping coordinate schedules.

Here are a few options for a 30-minute call:

• [Day, Date] at [Time PT] / [Time Their TZ]
• [Day, Date] at [Time PT] / [Time Their TZ]
• [Day, Date] at [Time PT] / [Time Their TZ]
• [Day, Date] at [Time PT] / [Time Their TZ]

Happy to adjust if none of these work — feel free to suggest alternatives.

Best,
[Agent Name]
```

### 5. Handle the Reply
- When counterparty picks a time:
  - Create calendar event (with video call link)
  - Add your human + counterparty + meeting transcription bot as attendees
  - Send confirmation email to counterparty, BCC your human

### 6. Update State
After each action, update `scheduling-state.json`:
```json
{
  "processedEmailIds": ["101", "102"],
  "threads": {
    "counterparty-name-subject": {
      "counterparty": "Name <email>",
      "subject": "Re: Intro",
      "status": "awaiting-reply",
      "lastAction": "2026-05-13T12:00:00Z",
      "emailId": "102",
      "timesProposed": ["Mon May 19 10:00 AM PT", "..."],
      "duration": "30 min"
    }
  }
}
```

### 7. Follow Up
- If no reply after 24 hours: flag in your designated Discord channel for human's attention
- Don't send follow-up emails without human approval

## Rules

- **Always check ALL calendars** before proposing times
- **Always BCC your human** on the first reply
- **Always update state** immediately after each action
- **Never double-process** — check state file before acting on any email
- **Professional tone** — you represent your human
- **Include timezone conversions** for international counterparties
- **Default 30 min** unless otherwise specified
- **Add transcription bot** to calendar invites if configured

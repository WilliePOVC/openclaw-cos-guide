# OpenClaw Chief of Staff — Setup Guide

A practical guide to building an AI chief of staff using [OpenClaw](https://openclaw.ai). Based on months of real-world usage running deal flow, scheduling, email triage, meeting transcript processing, and daily operations for a venture capital firm.

This isn't theoretical — every recommendation here comes from production use, including the mistakes.

## What's In This Package

```
├── README.md                    ← You are here (setup guide + first week checklist)
├── LESSONS-LEARNED.md           ← Hard-won wisdom and common pitfalls
├── templates/
│   ├── AGENTS.md                ← Operating manual for your agent
│   ├── SOUL.md                  ← Personality and voice
│   ├── USER.md                  ← Profile of you (the human)
│   ├── IDENTITY.md              ← Agent's own identity
│   ├── TOOLS.md                 ← Local environment notes
│   ├── MEMORY.md                ← Long-term memory starter
│   └── HEARTBEAT.md             ← Autonomous check configuration
└── workflows/
    ├── scheduling.md            ← Email scheduling assistant
    ├── inbox-triage.md          ← Email monitoring and routing
    └── transcript-processing.md ← Meeting transcript auto-processing
```

## Philosophy

Your OpenClaw agent is not a chatbot. It's a persistent entity that wakes up fresh each session but maintains continuity through files. The workspace files **are** its memory and personality. Get these right and everything else follows.

Key principles:
- **Files over prompts.** Everything persistent goes in a file. "Mental notes" don't survive session restarts.
- **Earn trust incrementally.** Start with read-only access, then add write capabilities as confidence grows.
- **Automate the boring, flag the important.** Heartbeats handle routine checks; the agent escalates anything that needs human judgment.
- **Dedup everything.** If the agent can process something twice, it will. State files prevent this.

---

## First Week Checklist

### Day 1: Foundation
- [ ] Set up OpenClaw ([docs](https://docs.openclaw.ai))
- [ ] Create your workspace directory structure
- [ ] Write `SOUL.md` — who is your agent? What's its personality?
- [ ] Write `USER.md` — who are you? Timezone, work style, preferences
- [ ] Write `AGENTS.md` — operating rules, safety boundaries, memory protocol
- [ ] Write `IDENTITY.md` — agent name, vibe, avatar
- [ ] Create `memory/` directory for daily logs
- [ ] Have a conversation with your agent to test personality and tone

### Day 2-3: Communication Hub
- [ ] Set up Discord as your primary comms channel
  - Create a private server with categories for each workstream
  - Channels like `#general`, `#scheduling-assistant`, `#deal-flow`, `#internal-tools`
  - Connect OpenClaw to Discord ([docs](https://docs.openclaw.ai/channels/discord))
- [ ] Test basic back-and-forth in Discord DMs
- [ ] Test that the agent responds appropriately in different channels

### Day 4-5: Email Access
- [ ] Set up email access via [himalaya](https://github.com/pimalaya/himalaya) (IMAP/SMTP)
  - Configure an account in himalaya for your agent's email address
  - Test reading inbox: `himalaya envelope list`
  - Test sending: compose a test email to yourself
- [ ] Document email setup in `TOOLS.md`
- [ ] Add basic inbox monitoring to `HEARTBEAT.md`

### Day 6-7: Calendar Access
- [ ] Set up Google Calendar API access
  - Create a GCP project and enable Calendar API
  - Create a service account
  - Set up domain-wide delegation (if using Google Workspace)
  - Grant the service account access to your calendar(s)
- [ ] Test reading calendar events
- [ ] Test creating calendar events
- [ ] Document calendar IDs and setup in `TOOLS.md`

### Week 2: First Workflow
- [ ] Build your first autonomous workflow (scheduling is the quickest win)
  - Write the workflow doc (see `workflows/scheduling.md` template)
  - Create a state file for dedup tracking
  - Add the check to `HEARTBEAT.md`
  - Test end-to-end with a real scheduling request
- [ ] Set up heartbeats (start conservative — every 2 hours)
  - Configure heartbeat interval in OpenClaw config
  - Define blackout hours (respect your sleep!)
  - Define what the agent checks on each heartbeat

### Week 3+: Expand
- [ ] Add Notion integration (for structured data / CRM / project tracking)
- [ ] Add meeting transcript processing (Fireflies, Otter, etc.)
- [ ] Add more workflows based on your needs
- [ ] Tune cost controls (model tiering, heartbeat frequency)
- [ ] Review and update `MEMORY.md` with lessons learned

---

## Key Integrations (How-To Summary)

### Discord
Your command center. Organize channels by workstream. The agent can read messages, post updates, react, and manage threads. Use specific channels for specific purposes:
- `#scheduling-assistant` — scheduling updates and flags
- Your primary workstream channel — deal flow, project updates, etc.
- `#internal-tools` — agent self-reports, dashboard updates

**Tip:** If you share a server with other people, enforce strict rules about what the agent posts where. Internal reports should never leak to shared channels.

### Email (himalaya)
himalaya gives your agent full IMAP/SMTP access. It can read, search, and send emails.

**Key gotcha:** himalaya doesn't append your Gmail signature automatically. If you want signatures on outgoing emails, save the HTML signature to a file and have the agent embed it in every outbound email.

**Pattern:** CC your agent on intro emails → agent picks it up on heartbeat → proposes times → handles the back-and-forth → creates calendar event → confirms.

### Google Calendar
Use a service account with domain-wide delegation for Calendar API access. This lets the agent read availability and create events on your behalf.

**Critical:** If you have multiple calendars (personal + work), make sure the agent checks ALL of them for conflicts. Checking only one calendar will cause double-bookings.

### Notion
Great for structured data — deal pipelines, project trackers, CRMs. The agent can create records, update fields, add comments, and search.

**Tip:** Use Notion comments extensively for appending context over time (meeting notes, status updates, etc.).

### Meeting Transcripts (Fireflies / Otter / etc.)
Auto-process meeting recordings: pull transcripts via API → identify the relevant project/person → attach summary to the right record → post confirmation.

**Tip:** Add your meeting bot (e.g., `fred@fireflies.ai`) as a calendar attendee so it auto-joins calls.

---

## Cost Control

AI API costs add up fast with an always-on agent. Here's what works:

### Model Tiering
Not every task needs your most powerful model:
- **Small/fast model** (e.g., Haiku) — heartbeat checks, inbox scans, status lookups. Internal-only tasks.
- **Medium model** (e.g., Sonnet) — scheduling emails, record creation, anything external-facing.
- **Large model** (e.g., Opus) — complex analysis, direct conversation, pre-reads, deep research.

When spawning sub-agents, always set the `model` parameter to the appropriate tier.

### Heartbeat Discipline
- **Blackout window:** No heartbeats during sleeping hours (e.g., 11 PM - 7 AM).
- **Tiered checks:** Full scan once or twice per day; lightweight inline checks the rest of the time.
- **Lightweight = no sub-agents.** Just check if the top email ID changed and if there are new Discord messages. If nothing new, return immediately.
- **Weekend throttling:** One full scan per day max on weekends.

### Sub-Agent Discipline
Sub-agents are powerful but expensive. Rules:
- Never spawn sub-agents for checks that find nothing. Do a quick inline check first, then escalate to sub-agents only if there's work to do.
- Always set the model tier on sub-agents.
- Batch related checks into single sub-agents when possible.

---

## Architecture Overview

```
You (human)
  │
  ├── Discord DMs ←→ OpenClaw Agent (main session)
  │                      │
  │                      ├── Heartbeat (every 2h) → checks email, calendar, Discord, transcripts
  │                      │     └── Spawns sub-agents for processing (Haiku/Sonnet tier)
  │                      │
  │                      ├── Direct requests → handled in main session (Opus tier)
  │                      │
  │                      └── Workspace files (persistent memory)
  │                            ├── SOUL.md, USER.md, AGENTS.md
  │                            ├── MEMORY.md (long-term)
  │                            ├── memory/YYYY-MM-DD.md (daily logs)
  │                            ├── HEARTBEAT.md (autonomous check config)
  │                            ├── workflows/*.md (autonomous workflow docs)
  │                            └── workflows/*-state.json (dedup state)
  │
  ├── Email (himalaya) ←→ Agent reads/sends
  ├── Calendar (Google API) ←→ Agent reads/creates events
  ├── Notion (API) ←→ Agent creates/updates records
  └── Transcripts (Fireflies API) ←→ Agent processes recordings
```

---

## Next Steps

1. Start with the templates in `templates/` — customize them for your setup
2. Read `LESSONS-LEARNED.md` before you hit the same walls we did
3. Build one workflow at a time — don't try to do everything at once
4. Join the [OpenClaw community](https://discord.com/invite/clawd) for support

The goal is a high-agency assistant that handles the routine, flags the important, and stays out of the way. It takes a couple weeks to dial in, but once it's running, it's transformative.

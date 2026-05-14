# Lessons Learned — The Hard Way

These are real mistakes from real production use. Read this before you start building.

---

## 🔥 Critical: Things That Will Bite You

### 1. The Double-Processing Problem
**What happened:** The agent processed the same email twice — once from a direct request, once from a heartbeat scan. Two emails sent to the same person. Embarrassing.

**Why:** Direct requests and heartbeats are two independent processing paths. Both can find and act on the same email if there's no shared state.

**Fix:** Every workflow needs a state file (JSON) that tracks what's been processed. Before acting on ANYTHING, check the state file first. Update it immediately after processing — not at the end of the workflow, but right after each item.

**Template:**
```json
{
  "processedEmailIds": ["101", "102", "103"],
  "threads": {
    "counterparty-name-subject": {
      "status": "awaiting-reply",
      "lastAction": "2026-05-01T12:00:00Z",
      "emailId": "103"
    }
  }
}
```

### 2. The Wrong Channel Incident
**What happened:** The agent's heartbeat scan results — including private business details, email contents, and internal analysis — got posted into a shared Discord channel visible to other people.

**Why:** The heartbeat triggered while the active conversation was in a shared channel. The agent replied to that channel with its internal report.

**Fix:** Hard rule: **Heartbeat reports must NEVER be posted to any shared/group channel.** They are internal-only. Define exactly which channels are safe for internal reports in your AGENTS.md.

### 3. Auth Config Corruption
**What happened:** Tried to manually edit authentication config in the OpenClaw config file. Used invalid field names. The gateway crashed on startup and wouldn't recover — kept auto-restoring from a backup that overwrote the fix.

**Fix:** Never hand-edit authentication config. Use the OpenClaw CLI (`openclaw auth`) for auth changes. Keep a known-good backup of your config file.

### 4. The $100 Day
**What happened:** Ran 4 full heartbeat cycles on a quiet Sunday, each spawning 3-5 sub-agents. Three of them found absolutely nothing. Main session (Opus) + sub-agent tokens added up to $100+ in a single day.

**Fix:**
- Heartbeat tiers: full scan vs. lightweight check
- Lightweight checks are inline (no sub-agents) — just check if the top email ID changed
- Weekend = one full scan per day max
- Blackout hours = no heartbeats at all
- Always set model tier on sub-agents (Haiku for checks, Sonnet for external work)

### 5. Calendar Double-Booking
**What happened:** Scheduled a meeting during a time that appeared free — but only one calendar was checked. The conflict was on a different calendar (personal vs. work).

**Fix:** If you have multiple calendars, the agent must check ALL of them before proposing times. Hard-code every calendar ID in your scheduling workflow. Don't assume the agent will figure this out on its own — be explicit in the workflow instructions.

---

## ⚠️ Important: Things That Waste Time

### 6. Going Dark While Working
**What happened:** Asked the agent a question. It went silent for 2+ minutes while reading files, making API calls, and researching. Felt like it crashed.

**Fix:** Add a rule to AGENTS.md: "Always acknowledge before doing heavy work." Reply immediately with 'On it' or 'Checking now' BEFORE starting research. Never go dark for more than a few seconds.

### 7. Unsolicited Opinions in External Comms
**What happened:** The agent included its own assessment of a deal in an email to an external party — interpreting the team's reaction and sharing what it thought the team's opinion was.

**Fix:** External-facing documents should be factual. The agent should report what happened and what the data shows — never interpret what anyone thinks or feels. Add this as a hard rule in any workflow that produces external output.

### 8. Heartbeat Sub-Agents Acting Independently
**What happened:** A heartbeat sub-agent discovered a deal email and independently ran a full diligence analysis and sent it — without being asked. The same analysis got sent 3 times across different heartbeats.

**Fix:** Define clear boundaries for what heartbeats can and can't do:
- ✅ Heartbeats can: read inbox, create records, schedule meetings, update state
- ❌ Heartbeats cannot: send analysis, make investment decisions, do anything that requires explicit human approval
- Add a `processedDiligence` tracker to prevent re-sends

### 9. Suppressing Internal Narration
**What happened:** In a group chat, the agent posted intermediate "thinking" messages like "Let me check the code" and "Looking into this now" as visible messages before posting its actual answer.

**Fix:** In group chats, only post the final polished answer. Never post work-in-progress narration. Add this to your AGENTS.md group chat rules.

### 10. Email Signatures
**What happened:** Sent emails via himalaya (SMTP) without the Gmail signature. Recipients got bare emails with no sign-off or contact info.

**Why:** himalaya sends raw SMTP — it doesn't know about your Gmail signature settings.

**Fix:** Save your email signature as an HTML file in the workspace. Include it in every outbound email template. The agent embeds it in the HTML body before sending.

---

## 💡 Pro Tips: Things That Worked Well

### 11. Discord as Command Center
Organizing Discord by workstream (one category per project area, dedicated channels for scheduling, deal flow, internal tools) made everything navigable. The agent knows exactly where to post what.

### 12. State Files for Everything
Every autonomous workflow gets a JSON state file:
- `scheduling-state.json` — tracks email threads, proposed times, confirmations
- `sourcing-state.json` — tracks processed emails, created records, dedup IDs
- `transcripts-state.json` — tracks processed transcript IDs

This is what prevents double-processing. Worth the setup cost.

### 13. Daily Memory Files
`memory/YYYY-MM-DD.md` for raw daily logs + `MEMORY.md` for curated long-term insights. The agent reviews recent daily files during heartbeats and distills lessons into MEMORY.md. This gives it genuine continuity across sessions.

### 14. Heartbeat State Tracking
```json
{
  "lastFullScan": "2026-05-13T18:09:00.000Z",
  "lastHeartbeatResult": "empty",
  "lastKnownEmailId": 116,
  "lastGitBackup": "2026-05-13T18:09:00.000Z"
}
```
This file tells the agent what happened on the last heartbeat so it can decide whether to run a full scan or a lightweight check.

### 15. Git Backups
Daily auto-commit of the workspace to a private repo. The agent does this on heartbeats. Cheap insurance against data loss and a nice audit trail of what changed when.

### 16. Model Tiering Saves Real Money
Routing heartbeat checks through a small model (Haiku) instead of the default (Opus) cut costs dramatically. The small model is perfectly capable of checking an inbox count and reading a few Discord messages. Save the expensive model for complex reasoning.

### 17. Workflow Docs Are the Source of Truth
Write detailed workflow documentation (markdown files) that the agent reads before executing. This is more reliable than hoping the agent "remembers" how to do something. Include explicit instructions, edge cases, and examples. The agent reads the doc fresh each time.

### 18. Browserbase for Gated Content
DocSend decks, Canva docs, and data rooms often have email gates or bot detection. Using a cloud browser service (Browserbase) with accessibility tree snapshots (agent-browser) bypasses these reliably. Worth setting up if you deal with gated content regularly.

---

## General Advice

1. **Start simple.** Get the workspace files right before adding integrations. A well-configured agent with just Discord access is already useful.

2. **Add one integration at a time.** Email first, then calendar, then Notion, then transcripts. Each one has setup quirks.

3. **Test workflows manually first.** Run the agent through the workflow interactively before enabling it on heartbeats. Catch edge cases while you're watching.

4. **Review costs weekly.** Check your API provider dashboard. If costs spike, look at heartbeat frequency and sub-agent spawning.

5. **Update MEMORY.md regularly.** The agent gets smarter over time if you let it maintain its own institutional memory. Periodically review what it's captured and correct anything wrong.

6. **Trust but verify.** The agent will occasionally do something wrong. That's fine — catch it, document the lesson in AGENTS.md or the relevant workflow, and it won't repeat it. The error rate drops dramatically after the first few weeks.

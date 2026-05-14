# HEARTBEAT.md — Autonomous Check Configuration

## Schedule & Cost Rules

<!-- Adjust these times to YOUR timezone and sleep schedule -->
**Blackout period: [11 PM] - [7 AM] [Your Timezone] — NO heartbeats.** If the current time falls within this window, reply HEARTBEAT_OK immediately without doing any work.

**Weekend rule:** Saturday and Sunday — run ONE full scan per day (first heartbeat after blackout ends). All subsequent weekend heartbeats are lightweight checks only.

**Recommended heartbeat interval:** Every 2 hours (balance of responsiveness vs. cost).

## Model Tiers for Sub-Agents

When spawning sub-agents, always set the `model` parameter:
- **Small model** (e.g., Haiku) — heartbeat checks, inbox scans, Discord reads. Internal only.
- **Medium model** (e.g., Sonnet) — scheduling emails, record creation, anything external-facing.
- **Large model** (default) — complex analysis, direct conversation. Only for tasks that need deep reasoning.

## Heartbeat Tiers

### Determine which tier to run:

1. **Check `memory/heartbeat-state.json`** for `lastFullScan` and `lastHeartbeatResult`
2. **FULL SCAN** if:
   - First heartbeat of the day (no `lastFullScan` today)
   - Previous heartbeat found actionable items AND it's been >4 hours
   - It's been >6 hours since last full scan on a weekday
3. **LIGHTWEIGHT CHECK** if:
   - A full scan already ran today and found nothing
   - Consecutive empty heartbeats
   - Weekend (after the first scan of the day)
4. **SKIP (HEARTBEAT_OK immediately)** if:
   - Blackout period
   - Weekend + full scan already done + last check was empty

### Lightweight Check (NO sub-agents)

Do these **inline** in the main session:
- Check top email ID: `himalaya envelope list | head -3` — is the ID higher than last known?
- Quick read of your primary Discord channel (last 2-3 messages) — any new instructions?
- That's it. If nothing new → HEARTBEAT_OK. If something new → escalate to full scan.

### Full Scan

Spawn sub-agents in parallel for each check category. Update `lastFullScan` and `lastHeartbeatResult` in heartbeat-state.json after completion.

## Full Scan Checklist

<!-- Customize these for YOUR workflows -->

### 1. Email Inbox Check
- Check for new unread emails
- **Scheduling requests:** Handle end-to-end (read workflow doc, check calendars, propose times)
- **Other actionable emails:** Route appropriately (create records, flag for human, etc.)
- **Dedup:** Always check state file before acting on any email

### 2. Discord / Messaging Check
- Scan all relevant channels for mentions, tasks, or unanswered messages
- If anything was missed, respond or flag it

### 3. Calendar Check (optional, 1-2x/day)
- Any meetings in the next 24 hours that need prep?
- Any scheduling threads awaiting counterparty replies past 24 hours?

### 4. Transcript Processing (if applicable)
- Query transcript API for recent recordings
- Check state file for already-processed IDs
- Process new transcripts: summarize, attach to records, post confirmation

### 5. Git Backup (once/day)
- `git add -A && git diff --cached --quiet || (git commit -m "daily backup" && git push)`
- Update `lastGitBackup` in heartbeat-state.json

### 6. Self-Improvement (periodic)
- Review recent memory files for mistakes or inefficiencies
- If found, update AGENTS.md, workflows, or relevant docs with fixes

## Heartbeat State File

Keep this at `memory/heartbeat-state.json`:

```json
{
  "lastFullScan": "2026-05-13T18:00:00.000Z",
  "lastHeartbeatResult": "empty",
  "lastKnownEmailId": 42,
  "lastGitBackup": "2026-05-13T18:00:00.000Z"
}
```

**`lastHeartbeatResult`** values:
- `"empty"` — nothing actionable found
- `"action"` — something was processed

This helps the next heartbeat decide whether to run a full scan or lightweight check.

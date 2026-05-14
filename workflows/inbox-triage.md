# Inbox Triage Workflow

## Overview

Monitor an email inbox on heartbeats and route emails to the right workflow or flag them for human attention. This is the routing layer — it decides what to do with each email.

## Trigger

Heartbeat detects new email(s) with an ID higher than `lastKnownEmailId` in heartbeat state.

## Process

### 1. Read New Emails
- List envelopes and identify any with ID > `lastKnownEmailId`
- Read each new email's headers and body

### 2. Classify Each Email

| Pattern | Action |
|---------|--------|
| Scheduling request (human CC'd agent) | Route to **Scheduling Workflow** |
| Deal/lead submission (to pipeline alias) | Route to **Sourcing Workflow** |
| Portfolio update from existing company | Add update to existing record |
| Reply to active scheduling thread | Route to **Scheduling Workflow** |
| Newsletter / marketing / spam | Ignore |
| Something unclear | Flag in Discord for human review |

### 3. Route to Appropriate Workflow
- Each workflow has its own state file for dedup
- Check the relevant state file before processing
- Spawn a sub-agent for each actionable email (set model tier appropriately)

### 4. Update State
- Update `lastKnownEmailId` in `heartbeat-state.json`
- Each sub-workflow updates its own state file

## Dedup Rules

Before acting on ANY email:
1. Check `scheduling-state.json` processedEmailIds
2. Check `sourcing-state.json` processedEmails (by envelope ID AND company name)
3. If found in either → skip entirely

This prevents the double-processing problem where both a direct request and a heartbeat act on the same email.

## Classification Tips

**Scheduling signals:**
- Human wrote "looping in [agent]" or "CC'ing [agent] to schedule"
- Subject contains "intro", "scheduling", "connect", "meet"
- Agent email in CC (not To)

**Deal submission signals:**
- Sent to a pipeline/deals alias email
- Contains company pitch, deck links, or intro to a startup
- From team members forwarding inbound deals

**Portfolio update signals:**
- From a known portfolio company contact
- Contains quarterly update, investor update, metrics
- Team member forwards with "add to notes" or similar

**Ignore signals:**
- Marketing/newsletter from a service
- Automated notifications
- Agent's own sent emails (from the agent itself)

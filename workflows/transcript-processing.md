# Meeting Transcript Processing Workflow

## Overview

Automatically process meeting recordings/transcripts: pull the transcript from your transcription service, identify the relevant company/person/project, summarize key points, attach to the right record, and post confirmation.

## Trigger

Heartbeat polls the transcription API for new recordings. Can also be triggered by email notifications from the transcription service.

## Prerequisites

- **Transcription service:** Fireflies.ai, Otter.ai, Fathom, etc. — needs API access
- **Meeting bot:** Add your transcription bot (e.g., `fred@fireflies.ai`) as an attendee on calendar invites so it auto-joins calls
- **State file:** `transcripts-state.json` to track processed transcript IDs

## Process

### 1. Check for New Transcripts
- Query the transcription API for recent transcripts (last 7 days)
- Check `transcripts-state.json` — skip any already-processed IDs

### 2. Identify the Context
For each new transcript:
- **Title** — often contains the company/person name
- **Attendees** — filter out your team's email addresses to find the external party
- **Date and duration**

**Team emails to exclude from identification:**
<!-- List all your team's email addresses here -->
- your-email@company.com
- partner@company.com
- [etc.]

### 3. Pull the Full Transcript
- Get the full transcript text or summary from the API
- Extract:
  - **Overview** — what was discussed
  - **Key discussion points** — main topics covered
  - **Action items** — follow-ups committed to
  - **Notable details** — metrics mentioned, concerns raised, decisions made

### 4. Match or Create a Record
- Search your CRM/database (Notion, Airtable, etc.) for the company/person
- If found: add transcript summary as a comment/note
- If not found: create a new record with the transcript as initial context
- Update the record status if appropriate (e.g., "Source" → "Meeting Completed")

### 5. Post Confirmation
- Post a summary in your designated channel (e.g., #deal-flow)
- Include: company name, date, key takeaways, link to full transcript, link to record

### 6. Update State
```json
{
  "processedTranscriptIds": ["abc123", "def456"],
  "lastCheck": "2026-05-13T18:00:00.000Z"
}
```

## Rules

- **Only process transcripts from the last 7 days** — don't reprocess old ones
- **Always check state file first** — dedup is critical
- **Update state immediately** after processing each transcript
- **Don't fabricate details** — if the transcript is unclear, say so
- **Team emails are noise** — filter them out when identifying the external party
- **Status progression:** Only upgrade record status, never downgrade
  - Example: "Source" → "Initial Meeting" ✓ | "Diligence" → "Source" ✗

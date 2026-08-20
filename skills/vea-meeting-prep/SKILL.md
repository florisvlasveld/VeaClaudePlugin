---
name: vea-meeting-prep
description: Prepare the user for an upcoming meeting by gathering attendee context from the Knowledge Graph, recent activity across Slack/Jira/Confluence, and calendar details, then compile a concise briefing. Use when the user asks to prepare for, brief on, or get ready for a meeting, standup, or 1:1.
---

# Skill: Meeting Preparation

Compile a briefing document for an upcoming meeting by gathering context from the Knowledge Graph, connected sources, and calendar.

## When to use

The user wants to prepare for a meeting. They may say:
- "Prepare me for my meeting with John"
- "What should I know before the standup?"
- "Brief me on the Product Review meeting tomorrow"
- "What's the context for my 1:1 with Trudy?"

## Step 0: Resolve the context

Call `vea-active-context` first and use the result throughout — Vea is
multi-context and the context is rarely literally `work`.

## Pipeline approach

If the user has a specific meeting event name:

```
vea-run-pipeline
  pipeline: "meeting-prep"
  inputs:
    event: "<meeting title or search term>"
    context: "<the resolved context>"
```

> The pipeline declares exactly two inputs — `event` (required) and `context`.
> It saves a Logseq page named `Prep: <event>` in that context's graph; there is
> no separate graph parameter.

## Manual step-by-step

### Step 1: Find the meeting

```
vea-search
  query: "<meeting title or person name>"
  context: "<the resolved context>"
  sources: ["gcal"]
  limit: 5
```

Identify the meeting, its time, and attendees.

### Step 2: Query KG for each attendee

For each attendee identified in step 1:

```
vea-kg-query
  name: "<attendee name>"
  include_details: true
  context: "<the resolved context>"
```

Gather: their role, team, relationships to other entities, recent observations. If no KG entity exists, note that — it may indicate a new contact.

### Step 3: Search for recent activity

```
vea-search
  query: "<attendee names and likely meeting topics>"
  context: "<the resolved context>"
  sources: ["slack", "jira", "confluence"]
  dateFrom: "2w"
  limit: 15
```

`dateFrom: "2w"` scopes the search to activity in the last two weeks, which is the relevant window for meeting prep. Drop or widen it (e.g. `"1m"`) if the attendees don't come up in the narrower window.

### Step 4: Compile the briefing

Synthesize findings into a structured briefing:

```
vea-summarize
  content: "<compiled search results and KG data>"
  prompt: "Create a meeting preparation briefing. Include: 1) Attendee context (role, recent work), 2) Relevant open items (tickets, discussions), 3) Suggested talking points, 4) Open questions from previous interactions. Format as concise bullet points."
  context: "<the resolved context>"
```

### Step 5 (optional): Enrich and save

```
vea-enrich
  content: "<briefing from step 4>"
  context: "<the resolved context>"
  logseq_graph: "<graph-name>"
  jira: true
```

## Presenting results

Present the briefing with clear sections:
1. **Meeting** — title, time, attendees
2. **Attendee context** — who they are, what they work on (from KG)
3. **Recent activity** — relevant Slack threads, Jira tickets, docs
4. **Suggested talking points** — based on open items and recent activity
5. **Open questions** — unresolved items from previous interactions

If an attendee has no KG data, mention that — the user may want to add them after the meeting.

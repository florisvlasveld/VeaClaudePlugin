---
name: process-transcript
description: Turn a meeting transcript — pasted text, a file, a Granola meeting or a Google Meet notes doc — into a name-checked, linked meeting summary with action items, saved to the user's Logseq journal on the meeting's date. Use when the user wants a transcript or meeting notes processed, journaled or saved. For a summary that shouldn't be saved anywhere, use vea-summarize directly instead.
argument-hint: "[transcript text, a file path, or a Granola meeting / Meet notes link]"
---

# Skill: Process Transcript

Run the user's transcript pipeline, which normalizes the transcript, resolves
date, title and participants from the calendar, summarizes it with action items
per owner, checks and repairs names, adds `[[wiki-links]]` and Jira links, and
appends the result to the Logseq journal. This writes to the user's journal, so
use it only when they want the meeting saved.

## When to use

- "Process this transcript" / "Journal this meeting"
- "Save my notes from the vendor call"
- "Process my Granola meeting from this morning"

Just "summarize this" is not this skill: call `vea-summarize` and save nothing.

## Step 0: Context

Call `vea-active-context` and use the returned context, unless the meeting
belongs to another one the user names.

## Step 1: Pick the pipeline

```
vea-pipelines-list
```

Users customise this pipeline by cloning it. If the list has a KG-stored
pipeline (`source: "kg"`) whose name starts with `process-transcript` (for
example `process-transcript-v2`), use that: it's the user's version, and their
automatic Granola and Meet processing uses it too. Otherwise use the template
`process-transcript`.

## Step 2: Pick the input

Pass exactly one source:

| The user has | Input |
|---|---|
| Pasted text | `text` |
| A file path | `file` |
| A Granola meeting | `granola_note`: the note's `not_…` id (from its URL) |
| A Google Meet "Notes by Gemini" doc | `gworkspace_doc`: the Doc's id or URL, plus `gworkspace_tab` if they name the transcript tab |

Add what you know, all optional: `title`, `date` (YYYY-MM-DD), and
`calendar_title` (the exact calendar event title; it makes the participant
lookup and the duplicate check land on the right event).

**It may already be in the journal.** If the user has automatic Granola or Meet
processing, their recent meetings are journaled without asking. The pipeline
checks this itself by calendar event and skips a meeting that's already there,
so don't search the journal first; just read the result (Step 3).

## Step 3: Run it

```
vea-run-pipeline
  pipeline: "process-transcript"   # or the user's clone from Step 1
  inputs:
    text: "<transcript>"          # or file / granola_note / gworkspace_doc
    context: "<context>"
    title: "<if known>"
    date: "<if known>"
```

Relay any `readiness` block: it names a connector, scope or setting the user
needs to fix.

The journal step's `action` says what happened:

- `created`, `appended` or `updated`: saved. The user's own notes under the
  meeting heading are kept; only placeholder bullets are replaced.
- `skipped_duplicate`: this meeting was already journaled (`deduped_by` says
  how). Tell the user and stop. Run again with `force_journal: true` only if
  they deleted the entry and want it back.

## Step 4: Report

Tell the user, briefly: the meeting title and date it was filed under, the
journal page it went to, the summary's decisions and action items by owner, and
any names the pipeline flagged as ambiguous.

## Follow-ups, only when asked

The pipeline does neither of these:

- **Knowledge Graph.** Add the people, projects and relationships the meeting
  mentions (block below).
- **Topic pages.** `vea-topic-detect` for topic labels, then `vea-page-update`
  with them to update Logseq auto-update pages; `dry_run: true` first, and show
  the user the changes.

```
vea-kg-extract
  content: "<transcript>"
  source_type: "meeting_notes"
  source_title: "<meeting title> (<date>)"
  context: "<context>"
  persist: true
```

## When the user wants to see it before it's saved

Build a draft without writing anything: `vea-summarize` (a prompt asking for
decisions, and action items with owners), then `vea-enrich` for links, then
`vea-validate-summary` with the transcript to catch invented full names and
wrong roles. Fix what it flags, and show the draft. If the user then wants it
saved, run the pipeline (Step 3): it writes its own summary, so the saved
version won't match the draft word for word.

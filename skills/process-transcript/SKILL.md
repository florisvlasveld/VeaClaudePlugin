---
name: process-transcript
description: Process a meeting transcript or substantial text into structured knowledge (a name-checked summary with wiki-links and Jira links, saved to the Logseq journal). Use when the user shares a transcript, standup notes, or meeting minutes and wants them processed or summarized.
---

# Skill: Process Transcript

Process a meeting transcript or text into structured knowledge: a name-checked summary, enriched with links, appended to the Logseq journal.

## When to use

The user shares a meeting transcript, standup notes, or any substantial text and wants it processed. They may say things like:
- "Process this transcript"
- "Here are my meeting notes, clean them up"
- "Summarize and save this meeting"

## Step 0: Resolve the context

Call `vea-active-context` first and use the result throughout — Vea is
multi-context and the context is rarely literally `work`.

## Preferred approach: Use the pipeline

Use the `process-transcript` pipeline for both file and text inputs — pass
whichever you have:

```
vea-run-pipeline
  pipeline: "process-transcript"
  inputs:
    file: "<path-to-file>"          # OR
    text: "<the transcript text>"
    context: "<the resolved context>"
    title: "<meeting title if known>"  # optional — extracted from content when omitted
    date: "<YYYY-MM-DD if known>"      # optional — extracted from content when omitted
```

Exactly one of `file` or `text` is required. `title`/`date` are extracted
from the transcript when not supplied.

The pipeline handles the full workflow: normalize the transcript, resolve the
date, title and participants (consulting the calendar), summarize, name-check
and repair the summary, enrich it with `[[wiki-links]]` and Jira links, and
append it to the Logseq journal.

Two things the pipeline does **not** do, each a separate follow-up call:

- **Knowledge-graph entities** — call `vea-kg-extract` if the user wants
  entities and relationships pushed into the KG.
- **Topic detection** — call `vea-topic-detect` if the user wants topic labels
  (for reporting, or to feed `vea-page-update`). There is no topic step in the
  pipeline, so its output never contains topics.

## Manual step-by-step (when pipelines aren't available or you need fine control)

Use this approach when the pipeline runner isn't running, when you need to customize individual steps, or when the user only wants some of the steps.

### Step 1: Detect topics

```
vea-topic-detect
  content: "<transcript text>"
  context: "<work|personal|…>"
  max_topics: 5
```

Save the returned topic labels (`.topic` field on each result) — you'll need them for page updates.

### Step 2: Summarize

```
vea-summarize
  content: "<transcript text>"
  prompt: "Summarize this meeting transcript. Focus on: 1) Key decisions made, 2) Action items with owners, 3) Important discussion points. Use concise bullet points."
  context: "<the resolved context>"
```

For executive audiences, add `tone: "executive"`. For technical meetings, use `tone: "technical"`.

### Step 3: Enrich with links

```
vea-enrich
  content: "<summary from step 2>"
  context: "<the resolved context>"
  logseq_graph: "<graph-name>"
  jira: true
```

This adds `[[wiki-links]]` for known Logseq pages and `[PROJ-123](url)` links for Jira tickets mentioned in the text.

### Step 4 (optional): Update Logseq auto-update pages

```
vea-page-update
  content: "<enriched content from step 3>"
  topics: ["<topic-labels-from-step-1>"]
  graph: "<graph-name>"
  dry_run: false
```

Only call this if the user uses Logseq and has auto-update pages configured.

## Presenting results

After processing, report to the user:

1. **Summary** — the enriched summary text (with links)
2. **Saved** — where the content was saved (journal entry, page, or not saved)
3. **Topics** — only if you ran `vea-topic-detect` (the manual path's step 1, or
   a follow-up call). The pipeline returns none, so don't report any after a
   pipeline run.

Keep it concise. The user can ask follow-up questions about specific entities or topics.

---
description: Process a meeting transcript or substantial text into structured knowledge (summary, extracted entities, detected topics, enriched content, optionally saved to Logseq). Use when the user shares a transcript, standup notes, or meeting minutes and wants them processed, summarized, or added to the knowledge graph.
---

# Skill: Process Transcript

Process a meeting transcript or text into structured knowledge: summary, extracted entities, detected topics, enriched content, and optionally saved to Logseq.

## When to use

The user shares a meeting transcript, standup notes, or any substantial text and wants it processed. They may say things like:
- "Process this transcript"
- "Here are my meeting notes, extract the important stuff"
- "Summarize and save this meeting"
- "Add this to my knowledge graph"

## Preferred approach: Use the pipeline

If the user has a transcript **file**, use the `meeting-processing` pipeline:

```
vea-run-pipeline
  pipeline: "meeting-processing"
  inputs:
    file: "<path-to-file>"
    graph: "<logseq-graph-name>"
    context: "work"
    source_title: "<meeting title if known>"
```

If the user has **pasted text** (no file), use the `process-transcript` pipeline:

```
vea-run-pipeline
  pipeline: "process-transcript"
  inputs:
    text: "<the transcript text>"
    context: "work"
    graph: "<logseq-graph-name>"
```

The pipeline handles the full workflow: extract date/title, summarize, extract KG entities, detect topics, enrich with links, and save to Logseq.

## Manual step-by-step (when pipelines aren't available or you need fine control)

Use this approach when the pipeline runner isn't running, when you need to customize individual steps, or when the user only wants some of the steps.

### Step 1: Extract entities and relationships

```
vea-kg-extract
  content: "<transcript text>"
  source_type: "meeting_notes"
  source_title: "<meeting title or date>"
  context: "work"
  persist: true
```

Note the returned counts: `entities_created`, `entities_reinforced`, `relationships_created`.

### Step 2: Detect topics

```
vea-topic-detect
  content: "<transcript text>"
  mode: "full"
  max_topics: 5
```

Save the returned topic IDs — you'll need them for page updates.

### Step 3: Summarize

```
vea-summarize
  content: "<transcript text>"
  prompt: "Summarize this meeting transcript. Focus on: 1) Key decisions made, 2) Action items with owners, 3) Important discussion points. Use concise bullet points."
  context: "work"
```

For executive audiences, add `tone: "executive"`. For technical meetings, use `tone: "technical"`.

### Step 4: Enrich with links

```
vea-enrich
  content: "<summary from step 3>"
  context: "work"
  logseq_graph: "<graph-name>"
  jira: true
  confluence: false
```

This adds `[[wiki-links]]` for known Logseq pages and `[PROJ-123](url)` links for Jira tickets mentioned in the text.

### Step 5 (optional): Update Logseq auto-update pages

```
vea-page-update
  content: "<enriched content from step 4>"
  topics: ["<topic-ids-from-step-2>"]
  graph: "<graph-name>"
  dry_run: false
```

Only call this if the user uses Logseq and has auto-update pages configured.

## Presenting results

After processing, report to the user:

1. **Summary** — the enriched summary text (with links)
2. **Entities** — how many were created vs. reinforced, notable new entities
3. **Topics** — detected topics with confidence scores
4. **Saved** — where the content was saved (journal entry, page, or not saved)

Keep it concise. The user can ask follow-up questions about specific entities or topics.

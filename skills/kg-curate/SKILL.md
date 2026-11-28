---
name: kg-curate
description: Review and clean up the user's Knowledge Graph with them, one item at a time — duplicate entities, an alias on several entities, implausible facts, and low-confidence, stale or orphaned items — using Vea's own cleanup queues, then merge, fix or confirm each on the user's say-so. Use when the user wants to clean up, curate, de-duplicate, audit or check the health of their knowledge graph. Not for answering questions about what the graph contains.
argument-hint: "[optional: a queue or context, e.g. duplicates, or personal]"
---

# Skill: Curate the Knowledge Graph

Walk the user through Vea's cleanup queues and act on each item only with their
answer. The queues are the same ones the Inspector's Maintenance hub and
`vea kg validate` show, so a verdict recorded here holds there too.

## When to use

- "Clean up my knowledge graph" / "Find duplicate entities"
- "Are there wrong facts in my KG?" / "How healthy is my KG?"
- "Let's go through the low-confidence stuff"

A question *about* the graph ("who is on the data team?") is not curation:
answer it with `vea-kg-query` and `vea-kg-entity-get` as the guide describes.

## Step 0: Context

Call `vea-active-context` and use the returned context throughout, unless the
user names another. Queues are per context.

## Step 1: Size up (optional)

`vea-kg-stats` with the context gives counts and the lifecycle mix. Mention it
only when the user asked about health.

## Step 2: Pick a queue

Ask which kind of cleanup the user wants, or start with duplicates, which pay
off most:

| Queue | What it holds | Usual fix |
|---|---|---|
| `duplicate_entities` | Likely-duplicate entity pairs, best first, with why they look alike and what a merge would move | `vea-kg-entity-merge` |
| `duplicate_aliases` | One alias owned by several entities, which pollutes search expansion | merge the owners, or `vea-kg-alias-remove` the wrong one |
| `anomalies` | Facts that are valid but unlikely: self-loops, mutual management, a person at two employers, edges between the wrong kinds of entity | `vea-kg-relationship-rewire` / `-update` / `-delete`, `vea-kg-entity-update` |
| `validate` | Items sampled for a yes/no check. Choose `buckets`, e.g. `low_confidence_recent`, `stale_entities`, `orphans`, `single_source`, `type_flip_flops`; omit for the standard mix | agree, fix, or delete |

```
vea-kg-review-queue
  queue: "duplicate_entities"
  context: "<context>"
  limit: 5
```

Each response has a `total` and a `how_to_act` line. Tell the user how many
items the queue holds, then go through the returned ones.

Never build a cleanup list from `vea-kg-query` yourself: it is ordered by name,
so sorting a listing by confidence finds the weakest of an arbitrary slice, not
of the graph.

## Step 3: One item at a time

For each item, show the evidence and ask what to do. Don't batch-apply.

**Duplicate pair.** Show both names, types, aliases and confidence, the
`similarity_reason`, and the merge preview counts. If the user says they're the
same:

Choose the winner by which name is canonical (what the user calls it), not by
confidence alone; the scan's proposed `winner` is a suggestion. Preview the
merge and show the user what would move:

```
vea-kg-entity-merge
  loser_id: "<the duplicate>"
  winner_id: "<the one to keep>"
  dry_run: true
```

On a yes, run it again with `dry_run: false`.

Merging keeps the loser's aliases, observations and relationships; deleting
throws them away. Use `vea-kg-entity-delete` only for genuine junk.

If they're different things:

```
vea-kg-review-verdict
  queue: "duplicate_entities"
  verdict: "not_duplicate"
  entity_ids: ["<winner.id>", "<loser.id>"]
  context: "<context>"
```

**Alias collision.** Show the alias and every owner. Same thing → merge the
owners as above. One owner is wrong → `vea-kg-alias-remove` on that entity. The
name is genuinely shared (two people called Sam) → verdict `not_duplicate` with
the item's `verdict_key` as `key`.

**Anomaly.** Show the `title` and `detail`; `detail` names the usual fix. Wrong
→ apply that fix with the relationship or entity write tools (`rewire` keeps a
relationship's history; prefer it to delete-and-recreate for a reversed
direction or wrong type). Actually correct → verdict `correct` with the item's
`key` and `code`.

**Validate item.** Show the name, type, confidence, description and
`surfaced_why`. Fetch more with `vea-kg-entity-get` if the user wants it.

- Right → verdict `agree`, which raises its confidence (see below).
- Wrong → fix it (`vea-kg-entity-update`, a relationship tool) or delete it.
- Unsure → verdict `skip`; it rests for 30 days.
- An item with `pair_with` is a possible duplicate: handle it like a duplicate
  pair.

```
vea-kg-review-verdict
  queue: "validate"
  verdict: "agree"
  kind: "<item kind>"
  id: "<item id>"
  bucket: "<item bucket>"
  context: "<context>"
```

Record only a verdict the user gave. A fix is not a verdict, so don't record one
after merging, updating or deleting.

## Step 4: Wrap up

After a handful of items, say what changed (merged, fixed, confirmed, skipped)
and how many remain, and offer to continue or switch queues.

Every KG write returns `history.undo_event_id`. If the user regrets one,
`vea-kg-revert` with that id undoes it.

For a long session, the Inspector's Maintenance hub (Duplicate entities,
Duplicate aliases, Anomalies) shows the same queues with one-click actions.

## When a tool isn't available

Some clients show only part of Vea's tools. Check what you have before starting,
and don't pretend a step happened.

- **No `vea-kg-review-queue`:** you can't read the queues. Say so, and point the
  user to Inspector → Maintenance (Duplicate entities, Duplicate aliases,
  Anomalies) or `vea kg validate --context <context>` in a terminal. You can
  still look up and fix an entity the user names.
- **The queue but not a fix tool** (merge, delete, rewire, revert) **or
  `vea-kg-review-verdict`:** still walk the queue with the user. For each item
  that needs the missing tool, say what to do and where: a merge or dismissal
  under Inspector → Maintenance → Duplicate entities, an alias under Duplicate
  aliases, an implausible fact under Anomalies, a validate item with
  `vea kg validate`. Name the entities and ids so the user can find them.

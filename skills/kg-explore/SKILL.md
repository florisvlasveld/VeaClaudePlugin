---
name: kg-explore
description: Explore, audit, and curate the Knowledge Graph — find entities, identify duplicates, low-confidence stale facts, orphans, or type mismatches, and guide the user through maintenance decisions. Use when the user wants to browse, clean up, or check the health of their knowledge graph.
---

# Skill: Knowledge Graph Exploration and Curation

Explore, audit, and curate the Knowledge Graph — find entities, identify issues, and guide the user through maintenance decisions.

## When to use

The user wants to explore or maintain their KG. They may say:
- "Show me what's in my knowledge graph"
- "Who are the people in my KG?"
- "Find duplicate entities"
- "Clean up low-confidence entities"
- "What do we know about the engineering team?"
- "How healthy is my KG?"

## Step-by-step

### Step 0: Resolve the context

```
vea-active-context
```

Vea is multi-context (`work`, `personal`, whatever the user named theirs). Use
the returned context for every call below — don't assume `work`. If the user
names a context, use that instead.

### Step 1: Get the overview

```
vea-kg-stats
```

Report: total entities, relationships, observations, sources. Note entity counts by context and type. This gives the user a sense of KG size and health.

### Step 2: Explore by type or context

Query entities by type to examine specific categories:

```
vea-kg-query
  type: "person"
  context: "<the resolved context>"
  include_details: false
  limit: 50
```

Repeat for relevant types: `team`, `project`, `technology`, `organization`.

### Step 3: Identify issues

Look for these common problems:

**Low-confidence entities** — may be stale or from unreliable sources.

`vea-kg-query` can't find these for you: it orders by name and has no
*maximum*-confidence filter, so any listing you get back is an alphabetical
slice in which the weakest entities are statistically absent. Sorting that slice
"mentally" surfaces the weakest of an arbitrary 20, not the weakest of the
graph — and offering deletions from it is worse than offering none.

Point the user at the CLI instead, which samples the graph for exactly this:

```sh
vea kg validate --bucket low_confidence_recent --context <ctx>
```

Other buckets worth naming when relevant: `stale_entities`, `orphans`,
`single_source`, `over_aliased`, `high_degree_hubs`. The command is interactive
and records a cooldown per verdict, so items don't re-surface.

When the user names a specific entity they suspect is weak, check it directly
with `vea-kg-entity-get` (step 5) and report its confidence.

**Potential duplicates** — entities with similar names that might refer to the same thing:
Query entities of the same type and look for overlapping names. For example, "John Smith" and "J. Smith" or "Product Team" and "Product".

**Orphan entities** — entities with no relationships:
Check entities where `include_details: true` returns empty relationships arrays.
Note that `include_details` hydrates at most 10 entities per call, so this
samples rather than enumerates; `vea kg validate --bucket orphans` covers the
graph.

### Step 4: Guide curation decisions

For each issue found, present options to the user:

**For duplicates — merge, never delete:**
- "I found 'John Smith' (confidence 0.8) and 'J. Smith' (confidence 0.3). These look like the same person. Shall I merge 'J. Smith' into 'John Smith'?"
- Preview first — `vea-kg-entity-merge` with `dry_run: true`, `loser_id` the duplicate and `winner_id` the one to keep — then show the user what would move.
- If confirmed, run the same call with `dry_run: false`.
- **Merging keeps the loser's observations, aliases and relationships**; deleting throws them away. Use `vea-kg-entity-delete` only for genuine junk with nothing worth keeping.
- Pick the winner by which name is canonical, not just by confidence — the merge records a tombstone so the pair won't be re-suggested.

**For low-confidence entities:**
- Only offer this for entities you actually looked up (step 5) or that the user
  named — never for a listing you sorted yourself, which isn't a ranking.
- Context matters: a low-confidence entity that's still accurate should be kept.
  A low-confidence entity that's wrong should be deleted.
- For a sweep, hand it to `vea kg validate` rather than proposing a batch: it
  reinforces on agreement, which a delete-or-keep prompt can't do.

**For orphan entities:**
- "These entities have no relationships: [list]. They may be isolated facts. Want to keep them, connect them to other entities, or delete them?"

**For type mismatches:**
- "'Sprint Planning' is typed as 'event' but might be better as 'process'. Should I update it?"
- If confirmed: `vea-kg-entity-update` with new type.

### Step 5: Deep dive on a specific entity

`vea-kg-query` is a *finder* — its `include_details` returns a 10-item preview
of relationships, and no observations at all unless you also pass
`include_observations: true`. For the full picture use `vea-kg-entity-get`,
which is the authoritative, paged view. Take the `id` from the query result:

```
vea-kg-entity-get
  id: "<entity UUID from step 2 or 3>"
  observation_limit: 0
  relationship_limit: 0
```

`0` means "all"; drop those two keys to get the ranked defaults (20 each) when
you only need the shape. The response reports `observationCount` /
`relationshipCount` and flags truncation, and includes `inboundObservations` —
facts recorded on edges pointing *at* this entity, which for a project or
product are often most of what the KG knows.

Present: name, type, confidence, context, aliases, relationships (with target
entities), and observations (with sources and timestamps).

## Presenting results

Structure exploration results clearly:

1. **Overview** — total counts, growth since last check if known
2. **By type** — entity counts per type (person: N, project: N, etc.)
3. **Health issues** — duplicates, low-confidence, orphans
4. **Recommendations** — specific actions with entity names and IDs

Never bulk-delete without explicit user confirmation for each entity or group.

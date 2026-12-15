---
name: meeting-prep
description: Prepare the user for an upcoming meeting — who the attendees are, what happened last time and which actions are still open, recent related activity across Slack, email, Jira and Confluence, and the documents linked from the invite — compiled into a short, cited briefing in the conversation. Use when the user asks to prepare for, brief on, or get ready for a meeting, standup, interview or 1:1.
argument-hint: "[which meeting, e.g. tomorrow's 1:1 with Sam]"
---

# Skill: Meeting Preparation

Build a briefing for one meeting from the calendar, the Knowledge Graph, the
journal notes of earlier meetings, and recent activity, and present it in the
conversation with links to the sources. This skill writes nothing.

## When to use

- "Prepare me for my meeting with Alex"
- "What should I know before the standup?"
- "Brief me on tomorrow's product review"
- "Get me ready for the interview at 3"

## Step 0: Context

Call `vea-active-context` and use the returned context throughout. Pass the
user's request as `userPrompt` on `vea-search` and `vea-kg-query`.

## Step 1: Find the meeting

```
vea-calendar-events
  context: "<context>"
  from: "<now, ISO 8601 with offset>"
  to: "<the end of the day the user means, or 7 days out>"
```

Pick the event by title, time or attendee (the user may name a person, not a
meeting: take the next event with them). If two could match, ask. Note its
time, `location`, `organizer` and `attendees` (display names, or addresses
where there's no name; at most 20). The listing carries no description. An event
marked `sensitive` comes without title or attendees: ask the user who and what
it's about.

## Step 2: Who's coming

For each attendee other than the user (for a large meeting, the handful that
matter most: the organizer, people the user works with, anyone external):

```
vea-kg-query
  name: "<email or name>"
  include_details: true
  context: "<context>"
```

Note role, team, organization and relationships to the user's projects, and
the `email` alias, which Step 4 needs. No entity means a new contact: say so.
Use `vea-kg-entity-get` when one person is central and you need more than the
preview.

## Step 3: What happened last time

Earlier meetings are in the user's Logseq journal (processed transcripts land
there under the meeting's title, each ending in an `Actions:` list with owners).

```
vea-search
  query: "<meeting title, or the other person's name for a 1:1>"
  sources: ["logseq"]
  dateFrom: "3mo"
  mode: "recent"
  limit: 5
```

From the most recent entries, pull what was decided and the action items that
are still open, by owner. This is usually the most useful part of the briefing.

## Step 4: Recent activity

Search by person, not by stuffing names into the query (words in a query are
ANDed, so names plus topics usually match nothing):

```
vea-search
  query: "*"
  authors: ["<attendee email>", "..."]
  sources: ["slack", "gmail", "jira", "confluence"]
  dateFrom: "2w"
  limit: 10
```

Then one topical search with 2–4 strong terms from the title or agenda, no
names, over the same sources and window. Read `warnings`: a `source_timeout`
means that source is unknown, not empty.

## Step 5: Documents and trackers

- **Agenda and documents.** When the user names an agenda, or Step 4 turned up
  a doc, page or ticket made for this meeting, read it with `vea-document-get`
  on the result's `id` (`gworkspace_doc:…`, `confluence_page:…`,
  `jira_ticket:…`) and summarize what's on it.
- **Monitors.** `vea-monitor-list`; if one follows an attendee or the meeting's
  project, read its last two weeks (block below).
- **Team goals.** When Step 2 placed attendees in teams, list the Atlassian
  goals (OKRs) those teams own, with their latest updates. Skip it for an
  interview or an external meeting.

  ```
  vea-search
    query: "*"
    sources: ["goals"]
    scopes: { "jira": ["goal-team:<team name>", "..."] }
    mode: "recent"
    limit: 5
  ```

  Each result carries the goal's status, target date and owner, and its
  folded `updates`. A `vea-scopes` call on `jira` lists the exact team names.
- **Interviews.** If the meeting is with a candidate, find them with
  `vea-search` (`sources: ["recruitee"]`) and read the profile and CV with
  `vea-document-get` on the `recruitee:` id. Some fields are withheld on
  purpose; don't infer them.

```
vea-monitor-timeline
  monitor: "<monitor id or name>"
  context: "<context>"
  from_date: "<YYYY-MM-DD, two weeks ago>"
```

## Step 6: Write the briefing

Write it yourself, concisely, and link each point to its source (`url`):

1. **Meeting:** title, time, where, who.
2. **People:** one line each — role, what they're working on, how they relate
   to the user.
3. **Last time:** decisions, and open action items by owner.
4. **Since then:** the relevant threads, tickets and docs, and the status of
   the attendees' team goals (flag any at risk or off track).
5. **Talking points:** what the user may want to raise or follow up on.
6. **Open questions:** anything unresolved or unclear.

Leave out a section with nothing in it. If an attendee has no KG entity, say so;
the user may want one added after the meeting.

This skill doesn't save. If the user wants the briefing in Logseq, they can
paste it there. The `meeting-prep` pipeline writes a `Prep: <event>` page on its
own, but from a single search, so it's thinner than this briefing.

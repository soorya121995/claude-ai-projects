# Job Search Agent

An AI assistant that automates the repetitive parts of a job search while keeping every decision that matters with me.

## Problem

Finding relevant, *current* openings across LinkedIn, StepStone, Indeed, Xing, the Arbeitsagentur and company career pages is slow. Postings are duplicated across sources, many are already closed, and every application needs a tailored cover letter and a lot of repeated form filling.

## How it works

```
Search  ->  Score  ->  Shortlist  ->  [ I approve ]  ->  Draft  ->  Apply  ->  Track
```

1. **Search** across several sources in German and English, then deduplicate against the tracker.
2. **Verify** that each posting is still live before it is shortlisted (closed postings are skipped, and only jobs posted today or yesterday are kept, on Mondays since Friday; missing details are marked "not stated").
3. **Score** 1 to 5 with a fixed weighting: skills overlap 40%, seniority fit 20%, location and work model 15%, industry and employer 15%, language 10%. Each score has a one-line justification, two matching points and one honest gap.
4. **Approve:** I approve jobs in chat or by marking them in the tracker. The agent never applies to anything I have not approved.
5. **Draft** a one-page tailored cover letter in the posting's language, using only facts from my own CV and reference documents.
6. **Apply** through the portal, filling forms from a list of standing answers. If a question is not covered, a login, CAPTCHA or payment is required, or the posting changed, the agent stops and asks me.
7. **Track** every job in a spreadsheet with a status dropdown, and sort application emails into one Gmail label.

Full details: [docs/workflow.md](docs/workflow.md) and [how it is built with Claude Code](docs/claude-code-build.md).

## Safety rules built into the agent

- Never apply without approval.
- Never invent or stretch skills, tools, dates or employers; real gaps are named in the cover letter.
- Never include a job in a shortlist without opening the posting and confirming it is live.
- Cite the source URL for every job.
- Never send, reply to, forward or delete email outside an approved application.
- The tracker status is always a dropdown with a fixed set of labels, and it is verified at the end of every run.

## Tracker

One spreadsheet is the source of truth. Columns and statuses are in [config/tracker-columns.md](config/tracker-columns.md).

## Scheduled routines

| Routine | Frequency | Does |
|---|---|---|
| Daily job search | Once a day | Searches, verifies, scores and shortlists the best 5 to 10 jobs. Never applies |
| Saved-jobs check | Several times a day | Adds jobs I saved on LinkedIn to the tracker as approved |
| Gmail sorting | Several times a day | Labels application emails and updates tracker statuses |

## Example configuration

[config/example-profile.md](config/example-profile.md) shows the structure of the profile and standing answers the agent works from. It contains placeholder values only.

## Tech

Claude and Claude Code (connectors, scheduled tasks, hooks), n8n, Node.js, browser automation, Google Sheets, Gmail, Python.

## Demo

> Add a screenshot or a 60-second screen recording here, for example `docs/demo.gif`, using sample data only.

## What I learned

- The approval gate matters more than the automation. A fast agent that applies to the wrong job is worse than no agent.
- Explicit "do not invent" rules plus a forced gap statement keep generated applications honest.
- Verifying data at the end of every run (live postings, tracker dropdowns) prevents quiet drift.

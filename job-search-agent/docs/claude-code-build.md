# How the system is built with Claude Code

## Work chain

```mermaid
flowchart LR
  S[Job Scout: search and score] --> T[(Tracker sheet)]
  L[Saved-jobs updater] --> T
  T --> H{Human approves}
  H --> N[n8n trigger]
  N --> B[Local helper script]
  B --> A[Apply Agent: one job, fresh session]
  A --> T
  M[Email sorting and mailbox watcher] --> T
  R[Reviewer: separate session] -. checks .-> A
```

## Agents

| Agent | Task | Started by |
| --- | --- | --- |
| Job Scout | Searches, verifies, scores and shortlists. Never applies | Scheduled task |
| Saved-jobs updater | Adds jobs saved on LinkedIn as approved | Scheduled task |
| Apply Agent | Fills and submits one approved application | n8n trigger |
| Email sorting | Labels application mail and updates statuses | Scheduled task |
| Reviewer | Tests work and changes, never fixes them itself | Daily check and after changes |

## Principles

- A person approves every job. Saving a job on LinkedIn also counts as approval.
- No invented skills, dates or employers. Gaps are stated.
- Least permission: each agent gets only the tools it needs.
- Nothing is reported as done without a read-back. Otherwise it says "not verified".
- An Apply Agent that gets stuck leaves the filled form open and sends a phone alert.

## CLAUDE.md files

- One shared file holds the rules for all agents.
- Each agent has its own short file with only its job.
- Longer details sit in rule files that are read only when needed.

## Skills (SKILL.md)

A skill named `token-lean-project-rules` holds reusable rules for new agents: fresh sessions, small reads, event triggers and batched calls. It loads only when a new project or agent is planned.

## Triggers

- **Scheduled tasks** start the search, saved-jobs and email agents.
- **n8n** watches the tracker. An approved row starts the Apply Agent. A second flow sends a phone alert for new shortlisted jobs without using a model.
- Replacing a model that checked every 10 minutes with a trigger removed that idle cost: 10.06 million tokens over 116 runs became zero.

## Guardrails

- A hook checks every tool call of the Apply Agent before it runs.
- A send gate blocks the final Send until there is proof the form is correct.
- Also: kill switch, daily limit, upload allow-list and audit log.
- Code changes get a review step, self-tests and a Git commit before going live.

## What I learned

- A short fresh session per job costs far less than one long thread.
- A script that works as built can still break a rule. Review against the rules.
- A manual test does not prove the automatic agent works. Test with its own tools.

## Current limits

- CAPTCHAs, logins and new accounts need a person.
- Some upload forms still fail.
- The mailbox watcher is new and not yet proven on a status change.

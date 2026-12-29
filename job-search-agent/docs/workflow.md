# Workflow

## 1. Search

Sources searched on every run:

1. LinkedIn Jobs (Germany, target titles, newest first)
2. LinkedIn job-alert emails
3. StepStone, Indeed DE, Xing
4. Arbeitsagentur Jobsuche, Arbeitnow
5. Company career pages

Search terms in German and English. Results are deduplicated across sources and against the tracker, and the source is recorded for each job. If the browser is not reachable (for example in a cloud run), the run continues with the other sources and says that LinkedIn was skipped.

## 2. Score (1 to 5)

| Criterion | Weight |
|---|---|
| Skills overlap | 40% |
| Seniority fit | 20% |
| Location and work model | 15% |
| Industry and employer | 15% |
| Language requirements | 10% |

Output per job: title, company, location, work model, contract, posted date, score, two matching points, one gap, source URL. Maximum 10 jobs per shortlist, best first and numbered so I can reply "apply to 1, 3, 4".

## 3. Approve

A job is approved when I say so in chat, mark it approved in the tracker, or save it in my LinkedIn job tracker. Approval covers the whole application, so there is no second confirmation unless the agent hits one of the stop conditions below.

## 4. Draft

- German posting: German resume and cover letter. English posting: English resume and cover letter.
- Cover-letter title and opening are rewritten for the role, with the most relevant project first.
- One page maximum. Real gaps are named in one short paragraph.
- Saved as a PDF.

## 5. Apply

Prefer LinkedIn Easy Apply, otherwise the company portal. Forms are filled from the standing answers, the review page is checked before submitting, and the agent attaches the files. I help if an upload fails.

**The agent stops and asks me when:**

- a form asks something not covered by the standing answers
- a login, CAPTCHA, ID verification, 2FA code or payment is required
- the posting is closed, changed, or no longer matches what I approved

## 6. Track

Every job is logged in the tracker as soon as it is found or applied to. Status values:

`Found`, `Shortlisted`, `Not applicable`, `Approved`, `Approved - waiting for browser`, `Applied`, `Confirmed`, `Interview`, `Offer`, `Rejected`, `No response`

At the end of every run the agent reads the status column back and confirms that every filled row has the dropdown applied.

## 7. Email sorting

Application emails (confirmations, rejections, interview invitations, document requests) go to one existing Gmail label, are marked read and archived, and update the tracker. Interview invitations and anything needing my answer stay unread in the inbox and are reported to me first. The agent never deletes, replies to, or forwards email.

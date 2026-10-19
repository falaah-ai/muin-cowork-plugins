---
name: grant-match
description: Find grants that fit a non-profit, save the good ones to its Muin pipeline, and triage the pipeline by status and age. Use when the user asks about grants, finding funding, grant proposals, applications in progress, or where a proposal has reached.
---

# Grant Match

Find grants that fit a non-profit, save the ones it wants, and give a clear read
on where each of its grant proposals stands.

## Finding new grants

1. `grants_search_grant_opportunities` returns the grants that fit this
   organization's profile. If the profile is empty, run
   `grants_suggest_org_profile` first; it drafts one from the EIN Muin has on file.
2. Show the top 5 with funder, amount, deadline and the one-line reason it fits.
3. Offer to save the ones the user picks with `nonprofit_track_grant` (title,
   funder, deadline, amount, source link, reason). It waits for their approval in
   Muin, then the grant joins the pipeline at "identified". Saving the same title
   twice returns the grant already saved.
4. If the answer says the free plan's saved-grant limit is reached, say so plainly
   and pass on the plans link it gives. Never retry.

## What to pull (read-only)

`nonprofit_list_grants` — returns the grant pipeline: `total` grants, `stages`
(the count at each status), `live_grant_count` and `pipeline_value_requested` (the
amount still in flight), and the newest `grants` (`id`, `name`, `status`,
`amount_requested`, `amount_awarded`, `created_at`) up to `limit` (default 20, max 50).

## How to read it

- **Group by status.** Read `stages` for the funnel (identified, submitted, under
  review, awarded, reporting, declined: whatever comes back) so the user sees it at a glance.
- **Triage by age.** Use `created_at` to spot proposals that have sat in one
  status too long (a draft that's been "in progress" for months needs a decision).
- **Surface what needs action now** — proposals to finish and submissions
  awaiting a response to follow up on.

## Gotchas

- **Pipeline vs. search.** `nonprofit_list_grants` lists only the grants the org
  already tracks. New opportunities come from `grants_search_grant_opportunities`
  (above). Never invent a match that neither tool returned.
- **No dates except `created_at`.** The tool returns no deadline, no reporting
  date and no award date. Never print one: a date invented beside a grant is a
  date the user will act on. Say Muin does not track grant dates here and point
  them at the award letter or funder portal.
- **Limit is capped at 50.** For a large pipeline, summarize by status rather
  than listing every row.
- **One write, approved in Muin.** The only change this skill makes is saving a
  grant with `nonprofit_track_grant`, and only after the user picks it. It never
  edits or submits a proposal.

## Tunable thresholds

- **"Stalled" age:** a proposal in the same non-terminal status for > 60 days is
  worth flagging (illustrative — adjust to the org's grant cadence).

## Output template

```
📋 Grant pipeline (<n> proposals)
  In progress: <n>  •  Submitted: <n>  •  Awarded: <n>  •  Declined: <n>

Needs action:
  • <name> — <status> since <created_at> (<stalled?>)
  • …
```

## Worked example

> 📋 Grant pipeline (6 proposals)
>   In progress: 2 • Submitted: 2 • Awarded: 1 • Declined: 1
>
> Needs action:
>   • "Youth Program Expansion" — in progress since Feb (≈4 months). This has
>     stalled; it needs a decision to finish or shelve it.
>   • "Community Reinvestment Fund" — awarded, and the only award this year.
>     Muin does not track its reporting dates, so check the award letter for what
>     the funder expects and when.

---
name: volunteers-analysis
description: Analyze a nonprofit's volunteers from Muin Volunteers - the roster and approved hours, the hours detail with one row per volunteer per shift or day, waiver and background-check status, who is due a background check, and the volunteering analytics. Read-only. Use when the user asks about volunteers, volunteer hours, shifts, waivers or background checks.
---

# Volunteers Analysis

Answer from the records the organization already keeps in Muin. This listing only reads:
it never changes a record.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Who are our top volunteers by hours this quarter?"
- "Which volunteers have a background check expiring or missing?"
- "Chart volunteer hours by program for the last 6 months."

## Steps

1. **Roster.** `volunteers_list` returns every volunteer by name, including those who did not serve in the range, with approved hours and entries in the range, lifetime hours, events attended and last active date.
2. **Hours detail.** `volunteers_hours_records` returns one approved-hours row per volunteer per shift or day, with program and event. `total_hours` covers every matching row.
3. **Compliance.** `volunteers_compliance` returns one row per volunteer per shift that needs a waiver, with whether it is signed and the background check's status and expiry.
4. **Due a check.** `volunteers_clearance_due` lists volunteers whose approved hours crossed the organization's background-check thresholds, with the rule and their clearance gap.
5. **Analytics.** `volunteers_analytics_summary` gives hours over time by program, new and returning volunteers, shift fill rates and the top volunteers.

## Gotchas

- **Paging.** The record tools return `total` and `next_offset`. Call again with `offset` set to `next_offset` until it is null before you analyze.
- **Windows.** The hours detail covers at most 93 days per call and other date ranges at most 366. Split a longer period and combine.
- **Plan.** The hours detail and the analytics need a Muin plan with advanced analytics; the tool says so when it is missing.
- **Compliance** shows statuses and dates only, never document contents.

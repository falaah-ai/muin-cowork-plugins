---
name: compliance-calendar
description: List an organization's federal and state filing deadlines from its legal form, home state and fiscal year end, and save them to a Muin calendar with reminders. Use when the user asks what they have to file, when an annual report, franchise tax, 990 or state registration is due, or wants reminders for filing deadlines.
---

# Compliance Tracker

Show the year's filing deadlines first, before anything is saved. Three facts are enough.

## Try first

Offer these when the person has not asked for anything specific yet:

- "What do we have to file this year? We're a nonprofit in Texas with a December year end."
- "When is our next state filing due?"
- "Save this calendar and remind me before each deadline."

## Steps

1. **Three facts.** Ask only for what is missing: the legal form (LLC, corporation,
   nonprofit or sole proprietorship), the home state, and the month the fiscal year ends.
   A nonprofit: ask which 990 it files if they know; "not sure" is fine.
2. **Preview.** Call `compliance_preview_deadlines`. List the deadlines by date with who
   they are filed with, and any late penalty. Name anything in `not_covered` and
   `needs_formation_date` so a gap never reads as "nothing is due".
3. **Disclaimer.** Say in one line that the dates come from published rules and are not
   advice; they should confirm with their own advisor.
4. **Save.** Offer to keep the calendar with reminders 30, 7 and 1 days before each
   deadline. Call `compliance_save_calendar` with the same facts and their legal name.
   Tell them it waits for their approval in Muin, in their Inbox, and do not call it
   again to make it run.
5. **Later.** `compliance_list_deadlines` shows the saved calendar, what is overdue and
   how many days remain; pass `within_days` for only what is due soon. Each deadline
   carries its `deadline_id` and `can_mark_filed` (with `mark_filed_opens_on` or
   `waiting_on` when it cannot be marked yet).
6. **Mark filed.** When they say a filing is done, call `compliance_mark_filed` with its
   `deadline_id` and the date it was filed (YYYY-MM-DD), plus notes if they give any. Only a
   deadline with `can_mark_filed` true is accepted. It returns a preview; tell them to
   approve it in their Muin Inbox, and do not call it again to make it run.

## Gotchas

- **Never invent a deadline.** Only dates a tool returned.
- **Other states.** If they are registered in other states, pass them as
  `operating_states`: each state's filings are owed too.
- **This listing is filing deadlines only.** For anything else in Muin, the person uses
  Muin itself or connects the full Muin connector; say so if they ask.

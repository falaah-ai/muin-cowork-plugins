---
name: events-analysis
description: Analyze an organization's events from Muin Events - the events in a date range, each event's registrations, check-in records with one row per person per event day, and each event's attendance, ticket and fundraising totals. Read-only. Use when the user asks about events, sign-ups, RSVPs, tickets, check-ins or event attendance.
---

# Events Analysis

Answer from the records the organization already keeps in Muin. This listing only reads:
it never changes a record.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Which events this quarter had the most check-ins?"
- "Compare registrations with check-ins for last month's events."
- "How much did each event raise in tickets and donations this year?"

## Steps

1. **Events in a range.** `events_list` returns one row per event date (each date of a recurring series is its own row) with type, status, location, capacity, registered and attended.
2. **Registrations.** `events_registrations` lists one event date's RSVPs, tickets and volunteer sign-ups with status, party size and payment status.
3. **Check-in records.** `events_checkin_records` returns one row per person per event day, with whether and when they checked in. Use it to slice and chart attendance.
4. **Totals.** `events_event_totals` gives one event date's attendance, ticket sales by ticket type and fundraising.
5. **Coming up.** `nonprofit_upcoming_events` lists the events coming up next.

## Gotchas

- **Paging.** The record tools return `total` and `next_offset`. Call again with `offset` set to `next_offset` until it is null before you analyze.
- **Windows.** One call covers at most 93 days. Split a year into quarters and combine.
- **Dates** are each event's local dates.
- **Money** in ticket totals is in minor units (cents) of the currency named beside it.
- **Running events** happens in Muin itself, not here.

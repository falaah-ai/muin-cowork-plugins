---
name: rentals-analysis
description: Analyze an organization's facility rentals from Muin Facility Rentals - bookings with one row per booking per day, how much each space was used, and whether a space is free on a date. Read-only. Use when the user asks about rentals, bookings, rooms, halls or space availability.
---

# Facility Rentals Analysis

Answer from the records the organization already keeps in Muin. This listing only reads:
it never changes a record.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Which spaces were booked the most last quarter?"
- "Is the main hall free next Saturday?"
- "Show rental income by month for this year."

## Steps

1. **Bookings by day.** `rentals_booking_days` returns one row per booking per day it covers, with the space, times, status and booking total.
2. **Utilization.** `rentals_utilization_summary` gives how much each rentable space was used over a date range, and the totals.
3. **Availability.** `rentals_check_availability` says whether a space is free on a date.

## Gotchas

- **Paging.** The daily records return `total` and `next_offset`. Call again with `offset` set to `next_offset` until it is null before you analyze.
- **Totals.** A booking that spans several days repeats its `booking_total` on each day; add it only over rows where `is_first_day` is true.
- **Windows.** The daily records cover at most 93 days per call. Split a longer period and combine.
- **Dates** are local to each booking.
- **Booking** happens in Muin itself, not here.

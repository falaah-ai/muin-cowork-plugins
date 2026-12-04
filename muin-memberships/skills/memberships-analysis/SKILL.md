---
name: memberships-analysis
description: Analyze an organization's members from Muin Memberships - the roster with each member's tier, status and expiry, renewals due in the next days (up to 90), lapsed members, and a summary by status and tier. Read-only. Use when the user asks about members, memberships, renewals, dues tiers or lapsed members.
---

# Memberships Analysis

Answer from the records the organization already keeps in Muin. This listing only reads:
it never changes a record.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Who is due to renew in the next 30 days?"
- "Which members lapsed this year, and in which tiers?"
- "How many active members do we have in each tier?"

## Steps

1. **Roster.** `memberships_list` returns one row per membership: member, number, tier, status, start and expiry dates, days until expiry, auto-renew, billing period, payment status and family size.
2. **Renewals due.** `memberships_renewals_due` lists active memberships that expire within `within_days` days (1 to 90), soonest first.
3. **Lapsed.** `memberships_lapsed` lists expired memberships by default, most recently lapsed first; it also reads grace, cancelled and suspended ones.
4. **Summary.** `memberships_summary` gives counts by status, active members by tier with dues and caps, and renewals due in the next 30 days.

## Gotchas

- **Paging.** The list tools return `total` and `next_offset`. Call again with `offset` set to `next_offset` until it is null before you analyze.
- **Days** are the organization's own calendar days.
- **Managing memberships** happens in Muin itself, not here.

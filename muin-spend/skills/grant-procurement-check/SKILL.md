---
name: grant-procurement-check
description: Check what a purchase charged to a federal award needs under 2 CFR 200 before buying - the procurement band, the method, how many quotes, the contract clauses, and whether bonds apply. Use when the user asks how to buy something with grant money, how many quotes they need, which clauses a contract needs, or whether a purchase is a micro-purchase.
---

# Grant Procurement Check

The 2 CFR 200 rules for one purchase on one federal award, before anyone buys. Muin reads
the award's own rules and the organization's thresholds on file; Claude explains them.

## Try first

- "We want to buy a $20,000 van on our workforce grant. What do we need?"
- "Is a $9,000 laptop order a micro-purchase on our federal award?"
- "Which contract clauses does a $400,000 construction job on this award need?"

## Steps

1. **The award.** Call `nonprofit_list_grants` and take the `id` of the awarded grant the
   person named. If more than one could match, ask which. Never invent an ID.
2. **The check.** Call `finance_grant_procurement_check` with `received_grant_id`, `amount`
   (the full purchase total, all lines together), `is_construction` when it is building or
   renovation work, and `as_of` when they ask about a past or planned date.
3. **The answer, in this order:** the band (micro, small or formal), the method, how many
   quotes, bids or proposals to keep on file, the thresholds and where they come from (the
   federal default or the organization's self-certified micro-purchase threshold), then each
   required clause by title and reference, then bonds if required.
4. **Next step.** Tell them the purchase order in Muin runs the same check again when it is
   submitted, and keeps the quotes and decision on the record.

## Gotchas

- **"Not assessed" is not a pass.** When the tool answers `assessed: false`, the award has
  no federal procurement rules on that date. Say that, and that nothing was checked.
- **Never split to dodge a band.** The band is set by the whole purchase. If the person
  asks about splitting an order to stay under a threshold, say 2 CFR 200 does not allow it.
- **"Grant procurement checks come with Grant Compliance"?** The organization does not
  have Grant Compliance and the Spend module yet. Pass on the message; do not retry.
- **This is guidance from the award's rules, not legal advice.** For a noncompetitive
  purchase, point them to their grants officer.

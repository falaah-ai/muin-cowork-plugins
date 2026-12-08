---
name: vendor-bills
description: Answer what the organization owes from its Muin records. Use when the user asks which vendor bills are due or overdue, what they owe a vendor, for one bill's detail, or about open purchase orders and vendor quotes.
---

# Vendor Bills

What the organization owes, read from Muin. Every answer comes from a tool; nothing here
pays, approves or changes a bill.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Which vendor bills are due this week?"
- "What do we owe Acme Supplies?"
- "Show our open purchase orders."

## Steps

1. **Bills.** Call `finance_list_bills`; it lists the Vendor Bills page, soonest due first.
   Pass `status` for what they asked ("open" for unpaid, "overdue", "pending", "approved",
   "paid", "rejected") and `vendor` when they named one. Show bill number, vendor, amount,
   status and due date with each bill's `open_in_muin` link, and the `total` the tool gives
   (it counts every matching bill, not only those shown).
2. **One bill.** When they ask about a bill, call `finance_list_bills` with the `bill_id`
   from the list. Never guess an ID; list first when you do not have one.
3. **Orders and quotes.** `finance_list_purchase_orders` for purchase orders,
   `finance_list_quotes` for vendor quotes, with the same `status` and `vendor` filters.
4. **Federal award?** If a purchase will be charged to a federal award, offer the
   `grant-procurement-check` skill before they buy.
5. **Paid twice?** If they ask whether a bill was paid twice or overpaid, offer the
   `money-back-scan` skill.
6. **Contract dues.** For what the organization owes under its contracts (deliverables,
   payments, reports due), call `contracts_list_obligations` with `within_days`.

## Gotchas

- **Reads only.** Paying a bill, approving it or starting a purchase request happens in
  Muin. Say so and give no workaround.
- **Refused for vendor bills?** The signed-in person's Muin role does not include vendor
  bills. An owner or admin adds it in Muin; do not retry.
- **Amounts are in each bill's own currency.** Never add amounts in different currencies
  together; use the totals the tool returns.

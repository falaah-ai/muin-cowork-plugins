---
name: purchase-request
description: Start a purchase request in Muin as a draft and follow it. Use when the user wants to buy something for the organization, asks to request a purchase, or asks where a request they made stands.
---

# Purchase Request

Draft a purchase request in Muin for the signed-in person. The draft is saved only after they
approve it in Muin, and they submit it for approval there. Nothing here submits, approves or
buys anything.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Request two laptops for the youth program, about $600 each."
- "Where is my purchase request for folding chairs?"
- "Which purchase requests are waiting on me?"

## Steps

1. **Gather the request.** Ask for what is needed (a short title), why, the currency, and
   each line: description, quantity and unit amount. A needed-by date, fund, program or grant
   is optional; ask only if they mention one. Never invent an amount.
2. **Draft it.** Call `finance_draft_requisition` with `title`, `currency` and `lines`
   (plus `description`, `needed_by`, `fund_id`, `program_id` or `received_grant_id` when
   given). It is a write: Muin shows the person a preview and the draft waits in their Muin
   Inbox until they approve it there. Tell them that, in one sentence.
3. **After approval.** Once approved, calling the tool again returns the draft's number and
   total. Say that the draft is in Muin under Purchase requests, and that they review it and
   submit it there, where the budget and fund checks run and it goes to the approver.
4. **Status.** For where a request stands, call `workflows_pending_tasks` (the requests,
   purchase orders and bills waiting on the person's approval) and
   `finance_list_purchase_orders` once a request has become a purchase order.
5. **Federal award?** If the purchase will be charged to a federal award, offer the
   `grant-procurement-check` skill before they submit.

## Gotchas

- **Draft only.** Submitting, approving and awarding happen in Muin. Say so and give no
  workaround; never call the draft tool twice to "resubmit".
- **Refused for purchase requests?** The signed-in person's Muin role cannot create purchase
  requests. An owner or admin adds it in Muin; do not retry.
- **Totals.** The draft's total is the sum of quantity times unit amount; repeat the total
  the tool returns, in the request's currency.

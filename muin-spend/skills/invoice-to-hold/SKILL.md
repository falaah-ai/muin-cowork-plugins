---
name: invoice-to-hold
description: Walk a vendor invoice from arrival to an approved bill held for payment, with every write done by a person in Muin. Use when the user has a vendor invoice to process, asks whether an invoice was entered, matched or approved, or what is holding a bill.
---

# Invoice to Hold

Follow a vendor invoice through Muin: recorded as a bill, matched to the purchase order and
receipt, approved by the named approver, posted to the ledger, then held until a payment run.
Claude reads where it stands. Recording, matching, approving and posting a bill are done by
finance staff in Muin, and nothing here ever pays.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Was the Acme Supplies invoice entered yet?"
- "Which bills are waiting for approval?"
- "What is holding bill 1042?"

## Steps

1. **Find the invoice.** If they uploaded it to Muin already, call `documents_search` with
   the vendor or invoice number, or `documents_list_recent`. Claude cannot upload a file;
   if it is not in Muin, say to upload it in Muin (Documents, or the bill form).
2. **Is it a bill yet?** Call `finance_list_bills` with `vendor` (a vendor name or bill
   number) and, for one bill, call it again with the `bill_id` from the list. Never guess an
   ID. No bill yet means finance has not recorded it; point them to Vendor bills in Muin.
3. **Read its stage.** Each bill carries the `status` the Vendor Bills page shows:
   - "draft": entered, not yet submitted.
   - "pending": recorded and waiting on review or the named approver.
   - "rejected": the approver sent it back; finance corrects or cancels it in Muin.
   - "approved": approved and held for the next payment run (a partly paid bill reads
     approved too).
   - "paid": past the hold.
   - "overdue": past its due date; open the bill in Muin (`open_in_muin`) to see whether it
     is still waiting on approval or already held for payment.
   Compare it with the order from `finance_list_purchase_orders` when they ask about the
   match; the three-way match itself is checked and shown in Muin.
4. **Waiting on them?** Call `workflows_pending_tasks`. A bill there is the person's own
   approval to make, in the Muin Inbox.
5. **Hand off.** For recording, matching, approving or posting, say what is next and that it
   happens in Muin, at Vendor bills or the Muin Inbox. Give no workaround.

## Gotchas

- **Never pays.** A payment run is a separate step in Muin by a person other than the bill's
  requester. Do not suggest one is happening.
- **Refused for vendor bills?** The signed-in person's Muin role does not include vendor
  bills. An owner or admin adds it in Muin; do not retry.
- **Amounts are in each bill's own currency.** Never add amounts in different currencies
  together; use the totals the tool returns.

---
name: money-back-scan
description: Find money the organization can get back from its own books - duplicate or overpaid bills, unused subscriptions, missed refunds - with the Muin Money Back Scan. Use when the user asks whether they paid anything twice, where money is leaking, to run the money back scan, or what the last scan found.
---

# Money Back Scan

Muin reads the organization's connected books and payments and lists money it can get
back. Claude starts the scan and explains the free summary; the full report, the unlock and
any recovery happen in Muin.

## Try first

- "Did we pay any vendor twice this year?"
- "Run the money back scan."
- "What did our last money back scan find?"

## Steps

1. **Last result.** Call `finance_scan_get_summary`. If `scan` is null, the organization has
   never scanned; offer step 2.
2. **Start a scan.** Call `finance_scan_run` only when the person asks for a new scan.
   It is a write: Muin shows the person a preview and the scan waits in their Muin Inbox
   until they approve it there. Tell them that, in one sentence. A scan already running is
   returned instead of a second one.
3. **Read it back.** A scan usually finishes within a few minutes. Call
   `finance_scan_get_summary` again and show: what it read (`records_read`), the total at
   risk, the totals per category, the finding count and the one `sample_finding`.
4. **The full report.** `report_access.full` false means the detail is locked. Say what
   `offer` says (its `kind` and `price_amount`) and give the `open_in_muin` link. Do not
   promise a refund; a finding is money to check, not money returned.

## Gotchas

- **Nothing is paid or changed.** The scan reads and records findings. Disputing a bill,
  asking a vendor for a refund or fixing a charge happens in Muin.
- **"Allow the Money Back Scan to read your books"** means the organization has not given
  the data-use consent. Give the link the tool returns; consent is given in Muin, never
  from chat.
- **The scan limit.** A refusal naming the 30-day limit is final for now; say when the
  next scan opens, if the message says, and do not retry.
- **Refused for the money back scan?** The signed-in person's Muin role does not include
  it. An owner or admin adds it in Muin.
- **Amounts are in the scan's currency.** Use the totals the tool returns; never add
  amounts across currencies.

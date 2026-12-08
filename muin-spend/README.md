# Muin Spend

Ask Claude about what your organization owes and what a purchase needs, from your Muin
records.

## Skills

| Skill | What it does |
|---|---|
| `vendor-bills` | Vendor bills due or overdue, one bill's detail, open purchase orders and vendor quotes. |
| `grant-procurement-check` | For a purchase charged to a federal award: the 2 CFR 200 band, method, quotes, contract clauses and bonds, before you buy. |
| `money-back-scan` | Duplicate or overpaid bills, unused subscriptions and missed refunds found in your books: start a scan and read its free summary. |
| `purchase-request` | Draft a purchase request for you; you approve the draft in Muin and submit it there, then follow its status. |
| `invoice-to-hold` | Where a vendor invoice stands: recorded, matched, approved and held for payment. Recording, matching, approving and posting happen in Muin; nothing is paid. |

`vendor-bills` and `grant-procurement-check` only read. `money-back-scan` can start a scan,
which waits in your Muin Inbox until you approve it there; a scan never pays or changes a
bill. `purchase-request` saves a draft only after you approve it in your Muin Inbox, and you submit it in Muin. Paying, approving or posting a bill happens in Muin.

## Connect

This plugin uses the full Muin connector (`https://muin-api.falaah.ai/api/v1/mcp`). Sign in
with your Muin account when Claude asks. What Claude can see follows your Muin role: vendor
bills need the vendor bills permission, grant procurement checks need Grant Compliance and
the Spend module, and the scan needs the Money Back Scan permission and the data-use consent
given in Muin.

## Tools used

- `finance_list_bills` (one bill's detail with `bill_id`)
- `finance_list_purchase_orders`, `finance_list_quotes`
- `finance_grant_procurement_check`, with `nonprofit_list_grants` to find the award
- `finance_scan_get_summary`, `finance_scan_run`
- `contracts_list_obligations`
- `finance_draft_requisition`, `workflows_pending_tasks`
- `documents_search`, `documents_list_recent`

## Support

developer@falaah.ai · https://falaah.ai

## License

Apache-2.0

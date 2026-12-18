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

## Children's data

Schools and organizations use Muin to keep their own records about children: students,
attendance, enrollment and the families who pay tuition. That data belongs to the school or
organization. Claude reads it only when one of its signed-in staff members asks, and only what that
person's Muin role already lets them see. Only that organization's staff can see it, within their
roles; Falaah AI does not share it with anyone else. It is used only to answer that staff member's
request, never for advertising, never to build profiles of children, and never to train AI models.

## What this plugin's server can change

This plugin uses the full Muin connector (https://muin-api.falaah.ai/api/v1/mcp). Most of its 115
tools only read. 16 can change something, and **every one of them waits for a person to approve it
in their Muin Inbox before anything happens**; calling a tool from Claude only creates that request.

- **Publishes:** `forms_create_form` builds an online form and, once approved, publishes it with a
  public link.
- **Sends outside Muin:** `trade_screen_party` sends a company or organization name to the U.S.
  Consolidated Screening List and other trade lists to check it.
- **Runs automations that may send or publish:** `agents_run` starts one of the organization's
  automations, and `workflows_transition` moves a workflow to its next step (for example
  approving a pending task). What follows, including any email an automation or workflow sends,
  is what the organization set that automation or workflow up to do.
- **Records and changes data:** `person_create` (adds a person), `list_add_members` (adds people
  to a list), `interaction_log` (logs a call, email or meeting), `nonprofit_record_contribution` and
  `nonprofit_import_contributions` (record gifts already received), `nonprofit_track_grant`,
  `compliance_save_calendar`, `compliance_mark_filed`, `support_ticket_update_status`,
  `finance_draft_requisition` (drafts a purchase request), `finance_scan_run` (starts a Money Back
  Scan) and `trade_classify` (saves a suggested trade classification).

**Never:** no tool deletes records, pays, moves or refunds money, or changes who has access to
anything. Recording a gift writes down a payment that already happened; it charges nothing.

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

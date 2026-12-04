---
name: document-capture
description: Find the invoices, receipts, W-9s and insurance certificates an organization has sent to Muin, read back the fields Muin pulled from each, and look up a vendor's details, compliance status and risk. Read-only. Use when the user asks about a captured document or a vendor.
---

# Document Capture

Answer from the documents Muin has already read. This listing only reads: it never uploads a
document, creates a bill or purchase order, or changes a vendor.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Which invoices did Muin read this week?"
- "What are the total and due date on the latest invoice from Acme Supply?"
- "Which of our vendors are high risk?"

## Steps

1. **Recent documents.** `documents_list_recent` lists the latest captured documents.
2. **Search.** `documents_search` finds documents by keyword; `grounding_document_search`
   searches indexed documents and knowledge articles by meaning.
3. **One document.** `documents_get` with a document id returns its file name, type,
   processing and business status, who uploaded it, how well it was read, any processing
   error, the fields Muin read from it and a link to open it in Muin.
4. **Vendors.** `vendors_list` finds a vendor by id or filters by name, status, type or risk
   level. `vendors_get_risk` gives one vendor's risk score, risk level and compliance status.
5. **Vendor paperwork.** `documents_w9_renewal_status` lists vendors whose W-9 is missing,
   expired or due for renewal; `documents_insurance_expiring` lists insurance certificates
   that have expired or expire soon; `documents_vendor_compliance_summary` gives both in one
   view.
6. **Review inbox.** `documents_inbox_summary` says what is waiting for review, by type and
   status.

## Gotchas

- **Sending documents.** Documents reach Muin by upload, the forwarding address or a vendor's
  request link, all in Muin itself. Say so if they ask Claude to add one.
- **Bills and purchase orders** are in the full Muin connector (the `muin` plugin), not here.

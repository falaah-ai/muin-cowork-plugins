---
name: online-giving
description: Answer questions about an organization's gifts, campaign progress and lapsed donors, draft tax receipt wording for a gift, and record or import gifts with the person's approval. Use when the user asks who gave, how much was raised, how a campaign is doing, or needs a donation receipt.
---

# Online Giving

Answer from the organization's own giving records in Muin. Ask only what you cannot infer.

## Try first

Offer these when the person has not asked for anything specific yet:

- "How much have we raised this year, and how close is each campaign to its goal?"
- "Show me the gifts we received last week."
- "Draft a tax receipt for the latest gift from Sarah Ahmed."

## Steps

1. **Totals and campaigns.** `nonprofit_fundraising_dashboard` gives total raised (every
   campaign, in the organization's currency), donor counts, and each active campaign's dates,
   goal and progress. `nonprofit_get_fund_balances` gives fund balances by restriction class,
   per currency.
2. **Donors.** `nonprofit_find_donors` finds donors by name, segment or giving history and
   gives each one's last gift, gift count and lifetime total. `nonprofit_donor_summary` with
   a donor shows that donor's history; without one it shows the at-risk donors by name.
3. **Gifts.** `nonprofit_list_contributions` lists gifts filtered by donor, fund, campaign,
   status, date or a search word, with the donor, fund and campaign names and the receipt
   state. Anonymous gifts read "Anonymous". Use `offset` for the next page.
4. **Lapsed donors.** `nonprofit_winback_overview` shows who lapsed and how the win-back
   playbooks are doing. Pass `group` (lybunt, sybunt, silent_90, one_time) to list that
   group's donors by name with their last gift and last year's total.
5. **Receipts.** `nonprofit_draft_donation_receipt` returns receipt wording only, signed with
   the organization's name. When the donor received goods or services, the wording states
   their value. Show it; it is never saved or sent.
6. **Record or import.** `nonprofit_record_contribution` records one gift received offline;
   `nonprofit_import_contributions` imports past gifts as CSV text. Each returns a preview and
   waits for the person's approval in their Muin Inbox. Tell them, and do not call it again.

## Gotchas

- **No donations from Claude.** Donors give on the giving pages and donate button set up in
  Muin. Claude cannot take a donation or charge a card.
- **Donor data is personal.** Show it to the person who asked, and never paste it elsewhere.
  The tools return names, never email addresses, phone numbers or postal addresses.
- **Links.** Every gift, donor and campaign row carries `open_in_muin`. Give it so the
  person can open the record in Muin.

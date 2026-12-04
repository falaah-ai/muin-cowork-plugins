---
name: grant-finder
description: Find grants that fit a nonprofit, show how it compares with its peers, and save the grants it picks to its Muin grant pipeline. Use when the user asks to find grants or funding, who funds work like theirs, whether they are ready to apply, or to save or track a grant.
---

# Grant Management

Find grants that fit this organization, and keep the ones it wants. Lead with what works
before anything is set up: public records, read by EIN.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Find grants that fit us."
- "How do our latest 990 numbers compare with similar nonprofits?"
- "Save the first two grants to our pipeline."

## Steps

1. **Profile.** Call `grants_suggest_org_profile`. It reads the EIN Muin has on file and
   drafts the profile from the public record. If it reports no EIN on file, ask for the
   organization's EIN (US) and say Muin checks it against IRS records when they add it
   during setup in Muin; grant matching uses it from then on.
2. **Proof Muin knows them.** Call `grants_lookup_org_filings` with the EIN and give their
   latest 990 numbers (revenue, expenses, tax year) in one line.
3. **Peers.** Call `grants_lookup_peer_benchmark` with the EIN and give one line on how
   they compare.
4. **Matches.** Call `grants_search_grant_opportunities` and show the top 5: funder, amount,
   deadline, and the one-line reason each fits. Give each one's link.
5. **Save.** Offer to save the ones they pick with `nonprofit_track_grant` (title, funder,
   deadline, amount, link, reason). Tell them it waits for their approval in Muin, in their
   Inbox, and do not call it again to make it run.
6. **Ready to apply?** For a grant they want to pursue, call
   `grants_check_apply_readiness` and list what is missing.
7. **Pipeline.** `nonprofit_list_grants` shows the grants they already track, by stage, each
   with its funder, application deadline, next report due date and link. Pass
   `sort="deadline"` for the soonest deadline first.

## Gotchas

- **Never invent a match.** Only grants a tool returned. Read the funder's own page before
  advising anyone to apply.
- **Free plan limit.** If saving answers that the free plan's saved-grant limit is reached,
  say so plainly and pass on the plans link it gives. Never retry.
- **This listing is grants only.** For donors, funds, receipts or the 990, the person
  connects the full Muin connector; say so if they ask.

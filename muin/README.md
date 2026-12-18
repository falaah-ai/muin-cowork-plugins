# Muin (Claude plugin)

Connect Claude (Cowork / Claude Code) to your non-profit's **Muin** system of
record. Claude can read your fundraising progress, fund balances, donor
stewardship signals, grant pipeline, and IRS Form 990 readiness; draft warm
donation receipts; and record contributions - always with you approving any
money or donor write.

> **Claude conducts the work. Muin keeps the authoritative record.**
> Claude for Small Business orchestrates the SaaS you already pay for, but it
> has no non-profit back office - no fund accounting, no 990, no donor
> stewardship, no restricted-fund compliance. This plugin fills that gap by
> giving Claude live, read-first access to Muin.

---

## What's inside

Nine skills, all backed by Muin's `nonprofit_*` MCP tools:

| Skill | What it does | Muin tool(s) |
|---|---|---|
| `muin-router` | Plain-English front door. Recommends one next action, says why in one sentence, confirms before acting, and names anything it can't reach. | (routes to the others) |
| `muin-onboard` | "Set me up." Tests the connection, lists available tools, captures your org context (NP type, fiscal year, funds), and sets a weekly cadence. | `nonprofit_fundraising_dashboard` |
| `nonprofit-pulse` | A weekly operating brief: cash & fund position, donor signals, grant pipeline, campaign progress. | dashboard · fund balances · donor summary · grants |
| `campaign-thermometer` | Per-campaign goal-vs-raised brief + a nudge plan. | `nonprofit_fundraising_dashboard` |
| `fund-compliance` | Restricted-fund balances vs. spend policy; flags overspend and over-policy spending. | `nonprofit_get_fund_balances` |
| `donor-lapse-watch` | Surfaces at-risk / lapsing donors and drafts re-engagement outreach. | `nonprofit_donor_summary` |
| `grant-match` | Finds grants that fit, saves the ones you pick **after you approve**, and triages the pipeline. | `grants_search_grant_opportunities` · `nonprofit_track_grant` · `nonprofit_list_grants` |
| `990-prep` | IRS Form 990 / 990-PF readiness snapshot and accountant hand-off (US orgs). | `nonprofit_990_summary` |
| `donation-receipt` | Drafts a warm, tax-compliant acknowledgment; can record a contribution **after you approve**. | `nonprofit_draft_donation_receipt` · `nonprofit_record_contribution` |

### Tool annotations

Each of the eleven tools below is declared to Claude with MCP `annotations` -
a human-readable `title`, a `readOnlyHint`, and a `destructiveHint` - so Claude
can tell you what it is about to do before it does it.

| Tool | Title | `readOnlyHint` | `destructiveHint` |
|---|---|---|---|
| `nonprofit_990_summary` | Get Form 990 Summary | true | false |
| `nonprofit_donor_summary` | Get Donor Summary | true | false |
| `nonprofit_draft_donation_receipt` | Draft Donation Receipt | true | false |
| `nonprofit_fundraising_dashboard` | Get Fundraising Dashboard | true | false |
| `nonprofit_get_fund_balances` | Get Fund Balances | true | false |
| `nonprofit_list_contributions` | List Contributions | true | false |
| `nonprofit_list_grants` | List Grants | true | false |
| **`nonprofit_import_contributions`** | Import Contributions | **false** | false |
| **`nonprofit_record_contribution`** | Record Contribution | **false** | false |
| **`nonprofit_track_grant`** | Track Grant | **false** | false |
| `nonprofit_upcoming_events` | List Upcoming Events | true | false |

These eleven are the non-profit slice. The same Muin MCP server also exposes
grant discovery (`grants_*`), document, finance, vendor, HR, workflow and automation
tools; the full tool inventory with its annotations is in the [marketplace README](../README.md#tool-inventory).

### The approval model (read this)

- **Reads are free.** Every skill above reads from Muin without changing
  anything by default.
- **Writes are gated - twice.** Recording a contribution
  (`nonprofit_record_contribution`) requires (1) your explicit approval in
  Claude, and (2) a signed-in person whose Muin role may record gifts. Muin's
  server refuses the write otherwise.
- **Receipts never auto-send.** `donation-receipt` returns *draft* text only.
  Muin issues exactly one warm receipt per donation through its normal flow -
  this plugin never sends a second email.

---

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
  automations, and `workflows_transition` moves a workflow to its next step (for example approving
  a pending task). What follows, including any email an automation or workflow sends, is what the
  organization set that automation or workflow up to do.
- **Records and changes data:** `person_create` (adds a person), `list_add_members` (adds people
  to a list), `interaction_log` (logs a call, email or meeting), `nonprofit_record_contribution` and
  `nonprofit_import_contributions` (record gifts already received), `nonprofit_track_grant`,
  `compliance_save_calendar`, `compliance_mark_filed`, `support_ticket_update_status`,
  `finance_draft_requisition` (drafts a purchase request), `finance_scan_run` (starts a Money Back
  Scan) and `trade_classify` (saves a suggested trade classification).

**Never:** no tool deletes records, pays, moves or refunds money, or changes who has access to
anything. Recording a gift writes down a payment that already happened; it charges nothing.

---

## Setup

Add the plugin, then connect **Muin** from the plugin's Connectors tab. You sign in to Muin (or
create an account) and approve the connection in your browser. The connection carries your own
Muin role, and you can remove it at any time from Muin. Signing in is what selects your
organization, so there is nothing to configure.

Connector URL: `https://muin-api.falaah.ai/api/v1/mcp`

Then ask Claude to "set me up" (the **`muin-onboard`** skill). It checks the connection, lists
the Muin tools it can see, notes your organization's basics, and proposes a weekly cadence.

---

## How it connects

Every call is scoped to **your** organization (no cross-organization reads),
rate-limited, and written to Muin's audit log.

## Privacy & data egress

The `nonprofit_*` tools return operational fields (amounts, fund names, donor
totals, readiness flags). They do **not** return payment card data or
government identifiers. Donor records are returned by internal ID and name only.
All access is logged in Muin.

Privacy policy: <https://falaah.ai/legal/privacy/>

## Changelog

- **0.3.7** (2026-12-17): plain-language connect section (sign in from the Connectors tab).
- **0.3.6** (2026-12-17): "Children's data": what it is used for and who can see it.
- **0.3.5** (2026-12-17): "What this plugin's server can change": the 16 tools that publish, send or record, all behind Muin Inbox approval.
- **0.3.4** (2026-12-17): smaller icon file (palette PNG).
- **0.3.3** (2026-12-17): directory icon and privacy policy link in the manifest.
- **0.3.2** (2026-12-17): fuller description: the whole Muin workspace, for nonprofits and businesses.
- **0.2.0** - Browser sign-in is the default connect path. The published MCP endpoint is
  corrected to `https://muin-api.falaah.ai/api/v1/mcp`. Tool annotations published.
- **0.1.0** - First internal build: nine skills over the `nonprofit_*` tools.

## License

Apache-2.0. See `LICENSE` at the marketplace root.

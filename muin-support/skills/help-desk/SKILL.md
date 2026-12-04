---
name: help-desk
description: Search an organization's Muin AI Help Desk tickets, read one ticket, show the help desk dashboard, search its help articles, and change a ticket's status after the person approves it in Muin. Use when the user asks about support tickets, the help desk, or help articles.
---

# Help Desk

Answer from the organization's Muin AI Help Desk. Reading is immediate. Changing a ticket's
status never runs on its own: it returns a preview and waits for the person's approval in
their Muin Inbox.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Which help desk tickets are still open?"
- "What did the customer ask in the latest escalated ticket?"
- "Do we have a help article about refunds?"

## Steps

1. **Find tickets.** `support_tickets_search` finds tickets by keyword, status, priority or
   category. Each ticket carries its full `ticket_id`, the requester and assignee by name,
   when it was opened, whether its SLA is breached and an `open_in_muin` link.
2. **One ticket.** `support_ticket_get` with that `ticket_id` returns the ticket's status,
   priority, requester and assignee, SLA, first response time, resolution notes and latest
   messages.
3. **Overview.** `support_dashboard` gives open, pending, escalated and resolved counts, how
   many unresolved tickets have breached their SLA, the average time to resolve and the
   share of questions the AI answered on its own.
4. **Help articles.** `support_articles_search` searches the public articles visitors see,
   or the internal staff notes with `visibility: "internal"`.
5. **Change a status.** `support_ticket_update_status` with the `ticket_id` from step 1 and the
   new status (open, pending, escalated, resolved or closed), plus resolution notes when
   resolving. It returns a preview; tell the person to approve it in their Muin Inbox, and do
   not call it again to make it run.

## Gotchas

- **Answering visitors.** Visitors are answered by the website widget set up in Muin, not
  from Claude. Say so if they ask Claude to reply to a visitor.
- **Writing articles.** Help articles are written and published in Muin's article editor.

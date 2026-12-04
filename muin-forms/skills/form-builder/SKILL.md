---
name: form-builder
description: Build an online form from a plain description, publish it with a public link, list the organization's forms and read their responses. Use when the user wants an RSVP, sign-up, registration, survey, request or contact form, or asks who has responded to one.
---

# Form Builder

Turn what the person describes into a form they can share. Ask only what you cannot infer.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Make an RSVP form for our gala on November 8: name, email, number of guests, meal choice."
- "Which forms do we have, and how many responses has each one had?"
- "Show me the latest responses to the volunteer sign-up form."

## Steps

1. **Draft the fields.** From the description, write a title and the fields in order:
   each with a label, a type (text, textarea, email, phone, number, date, time, select,
   multi_select, radio, checkbox, yes_no, rating), whether it is required, and the choices
   for select, multi_select, radio and checkbox. Show the draft in one short list.
   **Ask when the form closes** and never choose for them: on a date (`close_rule`
   `on_date` with `closes_at`, a future date and time with its UTC offset), after a number
   of responses (`after_responses` with `max_submissions`), a number of days after the last
   reminder (`days_after_last_reminder` with `close_after_reminder_days`), or no end
   (`no_end`, open until they close it in Muin).
2. **Create.** On a yes, call `forms_create_form` with the fields and the close rule they
   picked. Tell them it waits for their approval in Muin, in their Inbox, and do not call it
   again to make it run. The answer's `closes` says the rule in words; repeat it. Once
   approved, give them the `public_link`.
3. **Forms.** `forms_list_forms` lists the organization's forms with their links, response
   counts and when each last got a response; `total` is the exact number of forms.
4. **Responses.** `forms_list_responses` with a form's id shows the answers, newest first;
   `fields` maps each answer key to its question label. Narrow with `search`, `status`,
   `date_from` and `date_to`, and page with `page`. Say the total as well.
5. **Numbers.** For "how many", headcounts, slots left, money collected or a breakdown of one
   question's answers, call `forms_form_summary` with the form's id and a `metric` (count,
   headcount, status_breakdown, facet_slice with a `facet_key`, slot_fill or revenue). It
   counts every response, so use it rather than adding up a page of responses.

## Gotchas

- **Payments and tickets.** Forms that take money, and events with tickets, are built in Muin
  itself, where payments are set up. Say so if they ask.
- **Free plan limit.** If creating answers that the free plan's form limit is reached, say so
  plainly and pass on the plans link it gives. Never retry.
- **Closing a form.** `forms_list_forms` shows each form's status (published, closed,
  archived). Choosing when a form closes (on a date, after a number of responses, a number of
  days after the last reminder, or no end), Close now, Reopen and Archive are on the form's
  page in Muin. Point them there; there is no tool for it.
- **Answers are personal data.** Show responses to the person who asked, and never paste them
  anywhere else.

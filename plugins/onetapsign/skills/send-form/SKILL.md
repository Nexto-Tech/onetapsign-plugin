---
name: send-form
description: Send a OneTapSign form from a saved template to someone to fill in, such as an employment contract, onboarding form or customer agreement where the recipient supplies their own details before signing. Use when the user asks to send a form or template, onboard a new hire or customer with a contract template, or mentions a template by name.
---

# Send a form from a template

A form is a template the recipient fills in. After they submit, a reviewer in
the organization approves it, and the finished contract goes out for signing.
Use this when the recipient must supply details. To send a finished PDF, use
the send-for-signature skill instead.

## 1. Find the template

Call `list_organizations`, then `list_templates`. Match the user's words to a
template name. If more than one fits, or none does, show the names and ask.
Do not create a template as a substitute for one you could not find.

## 2. Read what the template needs

Call `get_template` and check three things:

- **Fields with `filledBy: "sender"`.** The sender supplies these (salary,
  start date, role). Get each value from the user and pass them in `prefill`
  as `{ fieldKey: value }`. Ask for any that are required and missing; never
  invent one. Value shapes: date `"YYYY-MM-DD"`, number, checkbox
  `true`/`false`, select and radio the option's `value`.
- **`settings.roles` with `source: "extra"`.** Each is an additional signer
  named at send time. Pass `extraSigners` as
  `{ roleKey: { name, email or phone } }` for every one.
- **`settings.requireOtp`.** If true, the recipient needs a phone number.

Fields with `filledBy: "recipient"` (the default) are for the recipient. Do
not ask the user for them and do not put them in `prefill`.

## 3. Get the recipient

Email, mobile number (E.164, `+4791234567`) or both. A name is optional: the
recipient confirms their own name on the form. Never guess contact details. If
the user only gives a name, `list_recipients` finds people the organization has
sent signature requests to before; ask when there is no single match.

## 4. Confirm, then send

> Send **Employment contract** to Ann Berg (ann@example.com) from Acme AS?
> Filled in by you: start date 1 March 2027, salary 650 000. Ann fills in the
> rest. Kari Nordmann reviews it before signing. Cost: 1 credit.

Wait for a yes, then call `send_form` with an `externalRef` (for example
`hire-ann-berg`) so a retry cannot send twice. The one credit also covers the
signing that follows.

## 5. Report

Say who received the form and what happens next: they fill it in, a reviewer
approves it, then it goes out for signing. Offer to check on it later with
`list_forms` or `get_form`. Do not print the form link unless asked.

## Errors

| Error | Meaning |
| --- | --- |
| `insufficient_credits` | Too few credits. Tell the user the balance; give the `checkoutUrl` if there is one. Send again only after they confirm. |
| `form_already_pending` | A form with this `externalRef` is already open (its id is returned). Nothing was sent. Show that form instead. |
| `extra_signer_required` | A role needs a person in `extraSigners`. Ask the user who. |
| An `issues` list | A `prefill` value is wrong (type, option or missing). Fix the named field and try again. |
| `not_found` | The template is not in this organization or is archived. |
| `email_required_sms_disabled` | This organization does not send SMS. Ask for an email address. |

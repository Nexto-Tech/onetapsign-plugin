---
name: chase-signer
description: Remind someone who has not yet signed a OneTapSign request, or fix the reason they have not: a wrong email address or phone number, or the wrong person. Use when the user asks to remind, nudge, chase or follow up with a signer, to resend the signing link, says a signer did not receive it, or wants to change or replace a signer on a request already sent.
---

# Chase a signer

A reminder is a real email or text message to a real person. Check first, then
ask, then send.

## 1. Find the request and the person

Call `list_organizations`, then `list_signature_requests` with the document or
person as `search`, then `get_signature_request`. If more than one request
matches, ask which.

Look at the request before doing anything:

- **Request not `pending`** (completed, declined, canceled, expired): there is
  nobody to remind. Tell the user what the status is.
- **Person already `signed`, `approved` or `declined`:** do not remind them.
  Say so.
- **Person has role `cc`:** they do not sign.
- **Signing in order** (people have different `order` values): only the
  earliest person still pending can sign now. If the user asks to chase
  someone whose turn has not come, explain who the request is waiting for and
  offer to remind that person instead.

## 2. Check what has already been sent

Call `get_request_events`. Look for when the request was created, the latest
`signatory.resent` for this person, and whether they have a
`signatory.viewed` entry.

- If they were reminded within the last 24 hours, tell the user when and ask
  whether to send another anyway.
- If the request has `reminderHours` set, automatic reminders are already
  going out at that interval. Mention it.
- If they have never opened it, raise the possibility that the address is
  wrong and read it back to the user.

## 3. Confirm and send

Say who will get the reminder and where, and wait for a yes:

> Send a reminder to Ola Hansen at ola@example.com for "Mutual NDA"? He was
> invited on Monday and has not opened it.

Then call `resend_signatory`. If the user asked to remind everyone
outstanding, list them all in one confirmation, then call it once per person.

Skip the confirmation only when the user has named the person and the
document and told you to go ahead.

## The address is wrong

Call `update_signatory` with the corrected `email` or `phone` (E.164 form,
`+4791234567`). The signing link is sent to the new address at once, so do not
also send a reminder. Confirm the new address with the user before the call,
and never guess it.

The link already sent to the old address keeps working. If that address belongs
to someone else, follow the next section instead.

## The wrong person was invited

While they have not signed: confirm with the user, and say that it costs one
credit. Call `add_signatory` with the right person's name and address and the
old person's `role` and `order`. Only when that succeeds, call
`remove_signatory` for the old person, which stops their link. The new person is
invited at once. A signature position set for the old person is not carried
over.

## The whole request is wrong

A document cannot be swapped on a request already sent. Offer to cancel it
with `cancel_signature_request` and send a new one. Cancelling cannot be
undone, every link stops working, and the credits are not returned, so confirm
first.

## Errors

| Error | Meaning |
| --- | --- |
| `insufficient_credits` | No credits left to add a person. Nothing was changed; do not remove the old one. Tell the user to add credits first. |
| `signatory_locked` | The person has already signed or declined. Nothing to do. |
| `request_not_editable` | The request is no longer pending. |
| `not_found` | The request or person is not in this organization. Re-check the ids from `get_signature_request`. |
| `send_unavailable`, `send_failed` | The message could not be sent. Tell the user and try once more later; do not loop. |

Report what was done in one line: who was reminded and by which channel.

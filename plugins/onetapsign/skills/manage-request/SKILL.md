---
name: manage-request
description: Change a OneTapSign signature request that has already been sent: rename it, set or remove its expiry, turn automatic reminders on or off, cancel it, or send the same document again to the same people. Use when the user asks to edit, rename, extend, postpone, withdraw, cancel, resend or duplicate a request. To fix a signer's address or swap a signer, use chase-signer.
---

# Change a request already sent

## 1. Find it

Call `list_organizations`, then `list_signature_requests` with the document or
person as `search`, then `get_signature_request`. If more than one matches, ask
which. Only a `pending` request can be edited or cancelled.

## 2. Pick the right change

| The user wants to | Do this |
| --- | --- |
| Rename it, or change the reference | `update_signature_request` with `title` or `externalRef` |
| Give people more time, or set a deadline | `update_signature_request` with `expiresAt`, an exact UTC time; `null` removes the expiry |
| Remind people automatically, or stop | `update_signature_request` with `reminderHours`, for example `48`; `null` turns reminders off |
| Add a signer | `add_signatory`: one credit, invited at once |
| Fix an address, or replace a signer | Follow the chase-signer skill |
| Stop it | `cancel_signature_request` |
| Send the same thing again | `duplicate_signature_request` |
| Change the document itself | Not possible. Cancel it and send the corrected document as a new request |

For a deadline in plain words ("Friday"), work out the date, use the end of
that day in the user's time zone, and say which date you set.

## 3. Confirm when it matters

**Editing** the title, reference, expiry or reminders notifies nobody. If the
user asked for that exact change, make it and report the result.

**Cancelling** cannot be undone. Every signing link stops working and the
credits are not returned. Name the request and wait for a yes. Pass the user's
`reason` if they gave one.

**Sending again** emails or texts everyone on it at once and costs one credit
per person. List who will get it and wait for a yes:

> Send "Consulting agreement" again to Liv Dahl (liv@example.com)? Cost: 1
> credit.

If the original is still pending, say that both would be open, and offer to
send a reminder or cancel the first one instead. If anyone on the list is
wrong, do not duplicate; send a new request with the right people.

## 4. Report

Say what changed, using the title and not the id.

## Errors

| Error | Meaning |
| --- | --- |
| `request_not_editable` | The request is no longer pending. Tell the user its status. |
| `document_unavailable` | The original document is no longer kept, so it cannot be sent again. Ask for the PDF and send a new request. |
| `insufficient_credits` | Too few credits. Nothing was sent. Tell the user the balance; give the `checkoutUrl` if there is one. |
| `not_found` | The request is not in this organization. |

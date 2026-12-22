---
name: signature-status
description: Check where OneTapSign signature requests stand: who has signed, who has not, what is still open, and what happened when. Use when the user asks "has X signed?", "what is the status of the contract?", "what am I waiting on?", "what is still out for signature?", or wants an overview or history of requests.
---

# Check signature status

Everything here only reads. No confirmation is needed.

## Find the request

1. Call `list_organizations`. With one organization use it; with several, ask
   which one, or check each if the user wants a full overview.
2. Find the request with `list_signature_requests`:
   - The user names a document or a person: pass that as `search`. It matches
     the title, the reference, and signers' names, emails and phone numbers.
   - The user wants what is open: pass `status: "pending"`.
   - Otherwise list the most recent.
3. If several requests match and the user meant one, show the candidates
   (title, date, how many have signed) and ask which. Do not pick silently.
4. If nothing matches, say so and offer to list recent requests. Do not report
   on a different request as if it were the one asked about.

## Read it

Call `get_signature_request` for the details. Request status:

| Status | Meaning |
| --- | --- |
| `pending` | Sent, still waiting for at least one person |
| `completed` | Everyone has signed; the signed PDF is ready |
| `declined` | A signer declined; the request is closed |
| `canceled` | The sender cancelled it |
| `expired` | It passed its expiry before everyone signed |

Each person on the request has a status too: `pending` (has not acted),
`signed`, `approved` (approvers) or `declined`. A person with role `cc` never
signs.

Call `get_request_events` when the user asks what happened or when, or to tell
"not opened" from "opened but not signed". Useful entries:
`request.created`, `signatory.viewed`, `signatory.signed`,
`signatory.declined`, `signatory.resent` (a reminder), `request.completed`,
`request.canceled`, `request.expired`.

With signing in order, a later signer has not been invited until the earlier
ones have signed. Say "waiting for their turn", not "has not responded".

## Report

Answer the question first, then the detail. Use names and titles, never ids.
Give times in plain form.

> The NDA with Acme is still open. Kari Nordmann signed on Tuesday. Ola Hansen
> opened it yesterday but has not signed.

For an overview of several requests, use a short table: title, sent, signed
count (for example 1 of 2), who is outstanding.

Only state what the tools returned. If the log does not show whether someone
opened the document, say you cannot tell.

## What to offer next

- Pending, and someone is slow: offer to send a reminder.
- Completed: offer to fetch the signed PDF or email it to someone.
- Declined, canceled or expired: the request is closed. Offer to send the
  document again as a new request.

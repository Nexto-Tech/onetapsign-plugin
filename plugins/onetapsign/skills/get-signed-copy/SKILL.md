---
name: get-signed-copy
description: Get the finished, signed PDF of a completed OneTapSign request: download it, save it, or email it to someone. Use when the user asks for the signed copy, the signed contract, the final PDF, "download the signed document", or to send the signed version to a person or an archive address.
---

# Get the signed copy

## 1. Find the request

Call `list_organizations`, then `list_signature_requests` with the document or
person as `search` (add `status: "completed"` when helpful), then
`get_signature_request`. If several match, ask which.

A signed copy exists only when the request status is `completed`. If it is
`pending`, say who has not signed yet and offer a reminder. If it is declined,
canceled or expired, there is no signed copy.

## 2. Deliver it the way the user asked

**The user wants the file.** Call `get_signed_document`. It returns a download
`url` that works for about five minutes.

- If you can fetch URLs and save files, download the PDF now and give the user
  the file, named after the request title (for example
  `Mutual NDA - signed.pdf`).
- If you cannot, give the user the link and tell them it expires in a few
  minutes. Ask for a fresh one with another call if it has lapsed; do not
  reuse an old link.

**The user wants it emailed to someone.** Call `send_signed_copy` with the
address. It sends the PDF as an attachment and nothing else. This is an email
to a real person, so read the address back and get a yes first, unless the
user typed that exact address in this request. Never guess an address. Signers
who gave an email already received the signed copy when the request
completed; this is for anyone else, such as a signer who only used SMS, a
colleague or an archive inbox.

## 3. Report

One line: what was delivered and to whom. Do not paste the document's contents
unless the user asks you to read it.

## Errors

| Error | Meaning |
| --- | --- |
| `not_found` from `get_signed_document` | The request is not completed yet, or is not in this organization. Check its status. |
| `document_unavailable` | Not completed, or the document was deleted when the organization's retention period ended. It cannot be recovered through this connection. |
| `invalid_email` | The address is not valid. Ask the user for it again. |
| `send_failed`, `send_unavailable` | The email could not be sent. Offer the download link instead. |

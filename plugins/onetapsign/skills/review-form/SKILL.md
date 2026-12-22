---
name: review-form
description: Review OneTapSign forms that recipients have filled in and submitted: check the answers, then approve the form so the contract goes out for signing, or send it back with a note. Use when the user asks what forms are waiting for review, whether someone has filled in their form, to check or approve a submitted form, to ask a recipient to correct something, to change the contract text for one person, or to delete the answers in a finished form.
---

# Review a submitted form

## Form statuses

| Status | Meaning |
| --- | --- |
| `sent` | Waiting for the recipient to fill it in |
| `submitted` | Filled in, waiting for a reviewer |
| `changes_requested` | Sent back to the recipient with a note |
| `approved` | Approved; the contract is out for signing |
| `completed` | Signed, or finished with no signature needed |
| `cancelled`, `declined`, `expired` | Closed |

## 1. Find what needs review

Call `list_organizations`, then `list_forms` with `status: "submitted"` (add
`templateId` to narrow it). If the user asked about one person, find their
form in the list by recipient. If more forms exist than fit, follow
`nextCursor`.

If nothing is submitted, say so. If the person's form is still `sent`, they
have not filled it in yet.

## 2. Read the answers

Call `get_form`. For field labels and which fields are required, call
`get_template` with the form's `templateId`.

Present the answers to the user as a short list of label and value. Point out
anything that looks wrong: a required field left empty, a date in the past
that should be in the future, a value that contradicts what the user told
you. Report what is there; do not correct or fill in answers yourself.

Some fields are marked sensitive (national identity numbers, bank accounts).
Do not repeat those values in your reply. Say that the field is filled in, and
show the value only if the user asks for that field specifically. A masked
value means the full answer is only visible in the OneTapSign dashboard.

## 3. Let the user decide

The decision to approve belongs to the user. Never approve because the
answers look fine to you.

**Approve.** Approval generates the contract and sends it for signing to real
people at once. Confirm first:

> Approve Ann Berg's employment contract? It will be sent to Ann and to Kari
> Nordmann for signing.

Then call `approve_form`. No extra credit is used. A template with no signers
completes the form instead of sending anything.

**Send back.** Call `request_form_changes` with a `note` that tells the
recipient exactly what to fix, in the recipient's language, written so it
makes sense on its own. Show the user the note before sending it; the
recipient is notified at once.

**Change the contract text for this form only.** When the answers are right but
the wording needs an exception, read the text with `get_form_contract`, show
the user the exact change, and after a yes call `update_form_contract` with a
`bodyPatch`. Then approve as above. The template is not changed.

**Withdraw.** `cancel_form` closes the form for good and the credit is not
returned. Confirm first.

## Delete someone's answers

For a privacy request on a form that is completed or cancelled,
`erase_form_answers` deletes the answers and the recipient's contact details for
good. A signed contract is kept; it is a separate document. Name the person and
the form, say that it cannot be undone, and wait for a yes.

## 4. Report

One line on what happened and what comes next: after approval, who must sign;
after sending back, that the recipient has been asked to correct it.

## Errors

| Error | Meaning |
| --- | --- |
| `not_reviewer` | The connected user is not a reviewer on this template. Someone listed as reviewer must do it, or an admin can add the user as reviewer in the template settings. |
| `duplicate_signer` | The same person holds two signing roles. The template or the extra signers need changing before approval. |
| `signer_not_member` | A signer set on the template has left the organization. The template needs updating. |
| `extra_signer_required` | The form was sent without a person for one of the signing roles. Cancel it and send a new form with that person. |
| `form_state` | The form is not in a status that allows this (for example, already approved). Fetch it again and tell the user its status. |

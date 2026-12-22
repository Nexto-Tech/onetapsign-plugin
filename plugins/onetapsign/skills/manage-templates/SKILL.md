---
name: manage-templates
description: Create, edit, preview or archive OneTapSign contract and form templates. Use when the user wants to turn a contract into a reusable template, build an onboarding or intake form, change the wording, fields, signers or reviewers of a template, see what a template looks like, or retire one.
---

# Work with templates

A template is contract text with fields. Someone fills in the fields, a
reviewer approves, and the finished contract goes out for signing. Creating or
editing a template sends nothing to anyone and costs nothing.

`create_template` documents the full syntax for text, fields and signer roles.
Read it before writing a template. Do not use syntax it does not list.

## Create one

1. Call `list_organizations`, then `list_templates`, in case it already exists.
2. Get the contract text from the user or their file. Keep their wording: do
   not add, drop or rewrite clauses unless asked. If they have no text, say
   that you can draft one and that someone qualified should read it before it
   is used.
3. Work out the fields: everything that changes from one person to the next.
   Decide for each who fills it in: the `recipient` (their address, their bank
   account) or the `sender` (salary, start date). Mark national identity
   numbers, bank accounts and health details `sensitive`.
4. Ask what you cannot know: who reviews submitted forms, and who signs and in
   what order. Find reviewers with `list_org_members`; match by name and
   confirm.
5. Call `preview_template` with the draft. Fix every error, read the warnings,
   and preview again until it is clean.
6. Show the user the preview link, the list of fields and who signs. When they
   are happy, call `create_template`.

## Edit one

1. Find it with `list_templates` and read it with `get_template`.
2. For wording, use `bodyPatch` in `update_template`: `find` is copied exactly
   from the current text and must occur once. Send only what changes. `fields`
   and `roles` replace the whole list, so include the ones that stay.
3. When you remove or rename a field, change every `{{placeholder}}` that uses
   it in the same call.
4. For anything beyond a small wording change, call `preview_template` with the
   complete changed draft first.

Each save makes a new version. Forms already sent keep the version they were
sent with; say so if the user expects them to change. To change the text of one
form that is already out, use the review-form skill.

## Archive one

`archive_template` stops a template from being sent. Forms already out are not
affected. It cannot be brought back from here, so confirm the name first.

## Report

Give the template's name and what changed, and offer to send it to someone
(the send-form skill). Do not paste the whole contract unless asked.

## Errors

| Error | Meaning |
| --- | --- |
| An `issues` list | Nothing was saved. Each entry says what is wrong and often on which line. Fix those and try again. |
| `template_archived` | The template is archived and cannot be edited. |
| `not_found` | The template is not in this organization. |

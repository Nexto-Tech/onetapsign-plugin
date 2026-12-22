---
name: send-for-signature
description: Send a PDF document to one or more people for electronic signature with OneTapSign. Use when the user wants a contract, agreement, NDA, offer, lease or any other document signed, asks to "send this for signing", or asks to add another signer to a document already sent.
---

# Send a document for signature

Sending emails or texts real people at once and cannot be unsent. Get it right
before the send, not after.

## 1. Pick the organization

Call `list_organizations`. With one organization, use it without asking. With
several, ask which one. With none, tell the user to reconnect OneTapSign and
grant an organization.

## 2. Collect what the send needs

- **The document.** It must be a PDF. If the user has another format, convert
  it to PDF first if you can, otherwise ask for a PDF.
- **A title.** Signers see it. Use the document's own title if it has one.
- **Each signer:** full name, and an email address, a mobile number or both.
  Phone numbers go in E.164 form (`+4791234567`). If the user gives a local
  number, ask for the country unless it is obvious from the conversation.

Never guess or make up a name, email address or phone number. If the user names
someone without contact details, look them up with `list_recipients`: it lists
people this organization has sent to before. Show the match in the
confirmation. If there is none, or more than one, ask.

Leave these out unless the user asks for them:

- `role`: everyone is a `signer` by default. `cc` only receives the signed
  copy, `approver` approves without signing, `witness` signs as a witness.
- `options.signingMode`: everyone is invited at once by default. Use
  `sequential` with an `order` per signer (0 first) only when the user wants
  people to sign one after another.
- `options.otpRequired`: an SMS code before signing. Each signer then needs a
  phone number.
- `fields`: signature positions on the page. Without them the signatures go on
  a signing page added at the end, which is what most people want. Do not
  invent coordinates.
- `expiresAt` and `reminderHours`: the organization's own defaults apply.

## 3. Confirm, then send

Show a short summary and wait for a clear yes:

> **Mutual NDA** (nda.pdf) from Acme AS
> Signers: Kari Nordmann (kari@example.com), Ola Hansen (+47 912 34 567)
> Everyone is invited at once. Cost: 2 credits.

The cost is one credit per person on the request. Skip the confirmation only
if the user has already stated every detail and told you to send without
asking.

## 4. Hand over the document

Use the first way that works where you are running:

1. **A file the user attached**, if `create_signature_request` has a `file`
   argument: pass the attached file there and leave `document` out.
2. **Upload.** Call `create_document_upload`, then send the raw PDF bytes to
   the returned `uploadUrl` with an HTTP `PUT` and the header
   `Content-Type: application/pdf`, for example
   `curl -X PUT -H "Content-Type: application/pdf" --data-binary @file.pdf "<uploadUrl>"`.
   Pass the returned `uploadId` as `document.uploadId`. The upload URL lasts 15
   minutes and takes files up to 25 MB.
3. **A link.** If the PDF is at a public HTTPS address, pass it as
   `document.url`.
4. **Inline.** For a small PDF only, pass it as `document.base64`.

If none of these is possible, say so and ask the user for a public link to the
PDF or to send it from the OneTapSign dashboard.

## 5. Send and report

Call `create_signature_request`. Pass an `externalRef` (a short reference such
as `nda-acme-2027`) so that a retry cannot send twice.

Then tell the user, in plain words: who was invited and how (email or SMS),
and that you can check status or send a reminder later. Do not print ids or
signing links unless the user asks; signers get their own link.

## Adding a signer afterwards

Find the request (see the signature-status skill), confirm the new person's
name and address with the user, then call `add_signatory`. It costs one credit
and they are invited at once. Only a request that is still pending can take
another signer.

## When it fails

| Error | What it means and what to do |
| --- | --- |
| `insufficient_credits` | The organization has too few credits. Tell the user the balance and how many are needed. If the error carries a `checkoutUrl`, give it to them. Send again only after they say the credits are added. |
| `request_already_pending` | A request with this `externalRef` is already out. Nothing was sent. Show the user that request instead of sending again. |
| `not_authorized_for_org` | This connection has no access to that organization. Ask the user to reconnect and grant it. |
| `document_url_*` | The link could not be fetched (not public, not HTTPS, or not a PDF). Use an upload instead. |
| `org_suspended` | The organization is suspended. The user must contact OneTapSign. |
| `email_required_sms_disabled` | This organization does not send SMS. Ask for an email address for each signer who has only a phone number. |

Do not retry a failed send unchanged, and never retry in a loop.

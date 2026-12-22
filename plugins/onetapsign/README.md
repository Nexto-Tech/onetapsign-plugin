# OneTapSign plugin

Send documents for e-signature from your AI assistant, and follow them until
they are signed. The plugin connects the assistant to your OneTapSign account
and teaches it the jobs people actually ask for.

## What it can do

| Ask for | Skill |
| --- | --- |
| "Send this NDA to kari@example.com for signature" | `send-for-signature` |
| "Has Ola signed the lease yet?" / "What am I still waiting on?" | `signature-status` |
| "Remind Ola" / "He never got it, his email is wrong" | `chase-signer` |
| "Give them until Friday" / "Cancel it" / "Send it again" | `manage-request` |
| "Get me the signed contract" / "Email the signed copy to our accountant" | `get-signed-copy` |
| "Make a template from this contract" / "Change the notice period" | `manage-templates` |
| "Send the employment contract template to our new hire" | `send-form` |
| "What forms are waiting for my review?" / "Approve Ann's form" | `review-form` |

The assistant asks before anything is sent: signing invitations, reminders and
signed copies go to real people and cannot be unsent.

## Install

In Claude Code:

```
/plugin install onetapsign --marketplace nexto-tech/onetapsign-plugin
```

Or add the marketplace first and install from it:

```
claude plugin marketplace add nexto-tech/onetapsign-plugin
claude plugin install onetapsign@onetapsign
```

## Connect your account

The plugin uses OneTapSign's hosted server at `https://api.onetapsign.com/mcp`.
There is nothing to install locally and no API key to paste. The first time a
OneTapSign tool is used, a browser window opens where you sign in to
OneTapSign and choose which of your organizations the assistant may act for.
You can change that choice by reconnecting.

You need a OneTapSign account: <https://onetapsign.com>.

## Cost

The plugin is free. Sending uses your organization's OneTapSign credits: one
per person on a signature request, one per form.

## What the assistant can reach

Only the organizations you grant at sign-in, and inside them: signature
requests and their signers, signed documents, templates, forms and the member
list. Every tool call is logged against your account.

- Privacy policy: <https://onetapsign.com/privacy>
- Support: <hello@onetapsign.com>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/images/hero-dark.png">
    <img src=".github/images/hero-light.png" alt="OneTapSign. Get it signed, right from the chat. A conversation where the user asks to send an NDA to Kari and Ola, approves it, and both have signed." width="100%">
  </picture>
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="#what-you-can-ask"><b>What you can ask</b></a> ·
  <a href="#you-stay-in-control"><b>Permissions</b></a> ·
  <a href="https://onetapsign.com"><b>onetapsign.com</b></a>
</p>

[OneTapSign](https://onetapsign.com) is simple e-signing. This plugin connects
it to Claude, so you can send a contract, see who has signed, change a request
and build templates by asking.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/flow-dark.png">
  <img src=".github/images/flow-light.png" alt="1. You ask, in your own words. 2. You approve: you see who gets what and what it costs before anything is sent. 3. They sign, on their phone or computer, and you get the signed PDF." width="100%">
</picture>

## Install

**Claude Code**

```
claude plugin install onetapsign --marketplace nexto-tech/onetapsign-plugin
```

**Claude on the web, desktop or mobile**

Add a custom connector in Claude's settings with this address. You get all the
tools; the skills come with the plugin.

```
https://api.onetapsign.com/mcp
```

The first time you use it, a browser window opens. Sign in to OneTapSign and
choose which organizations the assistant may use. There is no API key to paste
and nothing to run yourself. No account yet? [Create one](https://onetapsign.com).

Then try:

> Which of my documents are still waiting for a signature?

## What you can ask

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/examples-dark.png">
  <img src=".github/images/examples-light.png" alt="Three example conversations: asking what is still unsigned, giving signers until Friday with automatic reminders, and turning an employment contract into a template." width="100%">
</picture>

### Documents

| Say | What happens |
| --- | --- |
| "Send this NDA to kari@example.com" | Sends a PDF for signature by email or SMS, to one person or several, in order if you like |
| "Has Ola signed the lease?" | Shows who has signed, who has opened it and who is holding things up |
| "Remind Ola" · "That's the wrong address" | Sends a reminder, corrects an address or replaces a signer |
| "Give them until Friday" · "Rename it" · "Cancel it" | Changes the title, deadline or reminders, or withdraws the request |
| "Send it again to the same people" | Sends a fresh copy of an earlier request |
| "Email the signed copy to our accountant" | Fetches the signed PDF, or emails it to anyone |

### Templates and forms

| Say | What happens |
| --- | --- |
| "Make a template from this contract" | Builds a reusable template with fields, signers and reviewers, and shows a preview |
| "Change the notice period in our employment contract" | Edits the template; forms already sent keep their version |
| "Send the employment contract to our new hire" | The recipient fills in their own details before signing |
| "What's waiting for my review?" | Goes through the answers with you, then approves or sends back |
| "Change one clause, just for Ann" | Edits the contract for one form without touching the template |
| "Delete Ann's answers" | Erases personal data from a finished form |

## You stay in control

- **It asks first.** The skills tell the assistant to show you who will receive
  what, and wait for a yes, before anything goes to a real person.
- **It never has more access than you.** It acts as you, only in the
  organizations you pick when you sign in. If you leave an organization, access
  ends. Only a template's reviewers can approve its forms.
- **Everything is logged.** Each action is recorded on your account.
- **Sensitive answers stay quiet.** National ID and bank account numbers are not
  repeated in the chat unless you ask for them.

Team members, billing, branding, API keys and webhooks are managed in the
[OneTapSign dashboard](https://onetapsign.com).

## Cost

The plugin is free. Sending uses your organization's OneTapSign credits.

| Action | Credits |
| --- | --- |
| Send, or send again | 1 per person |
| Add a signer to a request already sent | 1 |
| Send a form, including the signing that follows | 1 |
| Everything else: reminders, edits, templates, signed copies | 0 |

## Questions

<details>
<summary><b>It says it has no access to my organization</b></summary><br>

Reconnect OneTapSign and tick the organization when you sign in. You can change
the choice the same way at any time.
</details>

<details>
<summary><b>Can it change the document after I have sent it?</b></summary><br>

No. What people are asked to sign cannot be swapped. Cancel the request and send
the corrected document.
</details>

<details>
<summary><b>Someone got a signing link by mistake</b></summary><br>

Ask to replace that signer. Removing a person stops their link at once. Only
correcting the address does not, so the earlier link keeps working.
</details>

<details>
<summary><b>Which languages does it work in?</b></summary><br>

Talk to the assistant in any language it knows. Signing pages and emails are in
English or Norwegian.
</details>

## Help and privacy

Write to [hello@onetapsign.com](mailto:hello@onetapsign.com). See the
[privacy policy](https://onetapsign.com/privacy) and
[terms of service](https://onetapsign.com/terms).

The plugin's skills and configuration are open source under the
[MIT licence](LICENSE).

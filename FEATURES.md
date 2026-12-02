# Baileys Gateway feature catalog

[Open the gateway](https://ww.innovorix.com/) · [Getting started](https://ww.innovorix.com/guides/getting-started) · [Developer reference](https://ww.innovorix.com/docs)

| Area | What you can do |
| --- | --- |
| Account | Verify an email, sign in, recover a password, and keep your own numbers and automations separate from shared inboxes. |
| Linked numbers | Connect more than one WhatsApp number by scanning a QR code. Manage link status, reconnect, unlink, set pace and choose per-number chat, webhook and read receipt settings. |
| Chats | View both sides of direct and group conversations, search, manage unread badges, block chats, open supported files and use voice note transcription when enabled. |
| Send | Send text to a contact or group, reuse recent recipients, personalize text, send later, or upload a comma-separated list for a campaign. |
| Queue and activity | See pending sends, estimated wait times, delivery failures and activity. Manage scheduled sends, cancel queued work, and pause or resume campaigns. Existing throttles and address checks apply. |
| Developer access | Integrate using HTTP, Swagger, Postman, and examples. Create keys scoped to a linked number, limit who a key can message or read, and rotate or revoke it. |
| Integrations | Provision verified accounts through an authorized service, link separate numbers for customers or institutes, and use the verification-code endpoints where available. |
| Webhooks | Receive signed direct incoming messages with number and sender filters, retry delivery and inspect the delivery report. |
| Super administration | Manage accounts and review usage and sign-in history. Optional authenticator codes protect the administrator portal. |

## Features on the development branch

| Area | What is ready for deployment |
| --- | --- |
| Shared inbox | Invite an existing or new account to view or reply to selected contacts or groups, manage invitations and revocation, and see who replied. Teammates mark chats read manually. |
| Escalation | Choose email or WhatsApp alerts for assigned chats left unanswered. Alerts are optional and support business days, overnight shifts, a time zone, or all hours. |
| CRM replies and history | Opt in to signed phone reply events on the same webhook. Import available linked-device history, with both directions and a cursor for older thread pages. |

The hosted service is free for now and has sending limits. It uses a linked-device implementation based on Baileys. It is independent of Meta's official WhatsApp Business Platform. Message people who expect to hear from you and respect opt-outs. See [the hosted guides](https://ww.innovorix.com/guides) for setup and integration examples.

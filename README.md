# Baileys Gateway

Connect WhatsApp numbers to your applications and team inboxes. Send and schedule messages, manage several numbers in one account, and give each application its own access.

[Open the gateway](https://ww.innovorix.com/) · [Get started](https://ww.innovorix.com/guides/getting-started) · [Developer reference](https://ww.innovorix.com/docs)

## Explore what it can do

| Workflow | How to start |
| --- | --- |
| Link a business or institute number | Sign up, verify your email, open **Numbers** and scan the pairing code in WhatsApp. |
| Send and schedule messages | Open **Send**. Choose a linked number, write or upload the messages, and review delivery in **Activity**. |
| Integrate an app | Open **Developers**, create a key scoped to the linked number, and use the Swagger reference or Postman collection. |
| Connect a CRM | Enable webhooks on the number, add your signed callback, and send a test event. |
| Share a number with teammates | In the upcoming Shared inbox, invite a teammate to chosen chats or groups and choose view or reply access. |

[Complete feature catalog](FEATURES.md) · [Shared inbox](SHARED-INBOX.md) · [CRM reply events and history](CRM-INTEGRATION.md) · [Self-hosting](SELF-HOSTING.md)

## Hosting and limits

The service runs on Node.js with PostgreSQL for durable records and Redis for the send queue. A self-managed installation requires the source checkout, private database and queue settings, and an application key. See the [developer reference](https://ww.innovorix.com/docs) for the hosted service and request formats.

The hosted service is free for now with sending limits. Baileys Gateway uses an unofficial linked-device connection and is independent of Meta's official WhatsApp Business Platform. Use it for recipients who expect your messages. Features marked for development become available after the hosted release deploys.

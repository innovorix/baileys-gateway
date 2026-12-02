# Sync a customer conversation with a CRM

Available on the development branch. The gateway keeps a record of the messages and returns older pages; the CRM decides how to display them or stop an automated follow-up.

## Receive phone replies

1. Sign in as the account owner. Under **Numbers**, allow webhooks on the linked number used for the CRM.
2. In **Developers**, open the CRM webhook. If possible, scope it to that linked number. Select **Include replies sent from the linked phone** and save. When using the webhook endpoint, pass `includeSent: true` in the subscription body.
3. Verify the signing headers using the subscription secret. Deduplicate retried deliveries by `x-webhook-id`. An existing subscription with the option off continues to receive only `message.received`.

`message.sent` applies to direct, live messages sent on the linked account from outside the gateway. The event has `sessionId` and `data` with `id`, `messageId`, `chatJid`, `phoneNumber`, `type`, `body`, `hasMedia` and `sentAt`. The customer phone can be null when WhatsApp provides only its internal chat address. A sender filter matches the customer on both event types.

The gateway excludes its own sends from `message.sent`. The send endpoint returns queue identifiers in `messageIds`; `data.id` is the gateway's chat-history row identifier and `data.messageId` is WhatsApp's identifier. A CRM should keep its own existing queue identifiers for sends it initiated. History replay does not produce incoming or sent webhook events.

## Backfill both sides of a chat

Enable Chats for the number and give the integrating application chat access on its key. Use `GET /v1/inbox/{sessionId}/conversations/{chatJid}?limit=100` with the same authorization. Each page is oldest first and contains `fromMe` and `sentVia` for direction and source. If `nextBefore` is present, call the same URL with `before=<nextBefore>`, then prepend the older page. Treat a null cursor as the end.

On link, WhatsApp can supply a history batch. The gateway imports available eligible messages within its retention period without marking customers' messages read on WhatsApp or triggering webhooks and overdue-chat alerts. An already linked number may need to relink before WhatsApp supplies history. The phone and WhatsApp determine how much can be transferred; an import may be partial.

## Manual verification

Send and answer a direct test conversation from a linked account. Enable the reply event and verify that one signed event arrives for a phone reply, while a reply sent through the gateway uses the CRM's existing send tracking. Link with available history, then fetch two successive cursor pages. Confirm both message directions are present, the pages do not overlap, and no history replay reaches the webhook.

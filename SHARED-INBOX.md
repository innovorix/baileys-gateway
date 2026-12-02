# Shared inbox

## Implementation plan

1. Store invitations and per-chat permissions separately from personal numbers and integration keys. Accept invitations only from the matching signed-in, verified email. Recheck assignments for every thread, file, manual read and reply, including replies already in the send queue.
2. Keep sender attribution in a durable reply record. Keep dashboard read state separate from WhatsApp read receipts. Owners can turn off opening-to-read, and teammates use an explicit Mark as read button.
3. Check unanswered assigned conversations against the owner's time zone and business days. Use the established mail transport or the paced WhatsApp queue for alerts. Start with escalation off and a 30-minute response window.
4. Put Shared, Numbers and Developers in the primary navigation. Keep the existing chat visual language: green for actions, neutral panels, existing type, chat list alongside the thread at desktop widths. Stack the panels on phones and keep row actions beside their labels.

## Ownership and access

Sign up or sign in with your own email. On **Shared**, select one of your linked numbers and invite a teammate by email. Choose existing chats, groups or type a phone number. View and reply start enabled. Clear Reply to make a chat read-only. Each invitation applies to one linked number. To share a route on a second number, send a separate invitation.

The invitation email opens Shared. Existing users sign in as usual. New users create and verify their own account first. Accept the invitation under **Invitations for you**. A matching verified email is required even if someone forwards the email. Your personal Chats, Numbers, Developer tools and automation stay available under your own account. Shared access does not let a teammate see other threads, connect a number, manage keys or change access.

Pending invitations expire after seven days. Owners can resend, edit assignments, cancel pending invitations or revoke accepted access. Revocation also stops delegated messages that have not yet reached WhatsApp. A message already handed to WhatsApp cannot be recalled here.

## Reading and replying

Opening a personal chat marks the displayed messages read by default. Change that under **Shared**, then use **Mark as read** in the thread. Teammates always mark shared chats read manually. This clears the shared dashboard unread count through the last displayed message. Viewing, marking read and sending a delegated reply do not send WhatsApp read receipts. Your existing WhatsApp receipt preferences still apply to personal sends.

The owner can see which teammate queued a reply and its delivery status in Shared, including when multiple teammates share the same group. Successfully sent replies also carry the teammate's email on the owner's chat bubble when WhatsApp's message identifier is available. The WhatsApp recipient sees the linked number, with no teammate label added to the message. Assignments stay bound to the actual linked WhatsApp number. If you replace it with a different number, revoke the old invitation and invite again. A WhatsApp contact with no known phone number can be shared for viewing.

## Unanswered chat alerts

Configure alerts per linked number under **Shared**. Alerts start disabled with a 30-minute response window. Choose email to the owning account or a WhatsApp destination. WhatsApp alerts use the selected linked number and the usual pacing. The alert contains the linked-number label and a shortcut to Shared, with no customer content.

Choose an IANA time zone (such as Asia/Karachi), a set of business days and a daily time window, or select all hours. Messages arriving outside the window are skipped. If an in-hours arrival is still unanswered when its response window ends after closing, the alert waits until the next business opening. A closing time earlier than opening means that shift continues past midnight. An accepted teammate must have reply access when the check runs. A successfully sent WhatsApp reply closes the unanswered period, including a reply from the owner or linked phone. A queued or failed reply does not close it. The worker checks about every 30 seconds and schedules one alert per unanswered period. Delivery failures can retry up to four attempts while the alert still applies. Recent alert status is visible under Inbox options. WhatsApp alerts also recheck the conversation before sending and expire after five minutes in the send queue.

## Manual verification

1. Use two verified accounts and a linked number with a direct chat and a group. Invite the second account to both. Give reply access only to the group. Confirm the invitation in the mailbox and accept it.
2. Open Shared on the second account. Confirm both assigned chats are visible, other chats are absent, and only the group can be answered. Open a thread, then mark it read explicitly and check the unread change on the owner's dashboard.
3. Reply to the group from both a delegated and an owner account. Confirm owner attribution, then revoke access and check that the shared chat and its files are no longer available.
4. Disable marking on open and confirm that the owner can still mark a chat read. Reopen the dashboard on desktop and phone and check that Numbers and Developers are visible in the header.
5. Enable a short response window and send a message during business hours. Check that an unanswered chat produces one alert, a successful reply suppresses it and an outside-hours arrival produces none. Repeat with the WhatsApp destination if a test number is available.

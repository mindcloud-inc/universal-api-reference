# <img src="https://images.mindcloud.co/apps/icons/agent-mail_1776453299056.png" alt="Agent Mail logo" width="28" height="28"> Agent Mail: Universal API

Send, receive, and manage agent email workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agentMail/latest
- **Category:** Communication / Email Communications
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://agentmail.to
- **Vendor API docs:** https://docs.agentmail.to/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Inboxes](actions/list-inboxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentMail/actions/list-inboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbox Draft Attachment](actions/get-inbox-draft-attachment.md) | read | Retrieves a draft attachment from a specific AgentMail inbox. |
| [Get Inbox Message Attachment](actions/get-inbox-message-attachment.md) | read | Retrieves a message attachment from a specific AgentMail inbox. |
| [Get Inbox Thread Attachment](actions/get-inbox-thread-attachment.md) | read | Retrieves a thread attachment from a specific AgentMail inbox. |

### Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Draft](actions/create-inbox-draft.md) | create | Creates a new draft in a specific AgentMail inbox. |
| [Delete Inbox Draft](actions/delete-inbox-draft.md) | delete | Deletes a draft from a specific AgentMail inbox. |
| [Get Inbox Draft](actions/get-inbox-draft.md) | read | Retrieves a draft from a specific AgentMail inbox. |
| [List Drafts](actions/list-drafts.md) | read | Retrieves drafts from AgentMail for the authenticated account. |
| [List Inbox Drafts](actions/list-inbox-drafts.md) | read | Retrieves drafts from a specific AgentMail inbox. |
| [Send Inbox Draft](actions/send-inbox-draft.md) | create | Sends a draft from a specific AgentMail inbox. |
| [Update Inbox Draft](actions/update-inbox-draft.md) | update | Updates a draft in a specific AgentMail inbox. |

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox](actions/create-inbox.md) | create | Creates a new inbox in AgentMail. |
| [Delete Inbox](actions/delete-inbox.md) | delete | Deletes an existing inbox from AgentMail. |
| [Get Inbox](actions/get-inbox.md) | read | Retrieves a specific inbox from AgentMail. |
| [List Inboxes](actions/list-inboxes.md) | read | Retrieves inboxes from AgentMail for the authenticated account. |
| [Update Inbox](actions/update-inbox.md) | update | Updates an existing inbox in AgentMail. |

### List Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox List Entry](actions/create-inbox-list-entry.md) | create | Creates an inbox list entry in a specific AgentMail inbox. |
| [Delete Inbox List Entry](actions/delete-inbox-list-entry.md) | delete | Deletes an inbox list entry from a specific AgentMail inbox. |
| [Get Inbox List Entry](actions/get-inbox-list-entry.md) | read | Retrieves an inbox list entry from a specific AgentMail inbox. |
| [List Inbox List Entries](actions/list-inbox-list-entries.md) | read | Retrieves inbox list entries from a specific AgentMail inbox. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Inbox Message](actions/delete-inbox-message.md) | delete | Permanently deletes a message from a specific AgentMail inbox. |
| [Forward Inbox Message](actions/forward-inbox-message.md) | create | Forwards a message from a specific AgentMail inbox. |
| [Get Inbox Message](actions/get-inbox-message.md) | read | Retrieves a message from a specific AgentMail inbox. |
| [List Inbox Messages](actions/list-inbox-messages.md) | read | Retrieves messages from a specific AgentMail inbox. |
| [Reply All To Inbox Message](actions/reply-all-to-inbox-message.md) | create | Replies to all recipients of an AgentMail message. |
| [Reply To Inbox Message](actions/reply-to-inbox-message.md) | create | Replies to a message from a specific AgentMail inbox. |
| [Send Inbox Message](actions/send-inbox-message.md) | create | Sends a new message from a specific AgentMail inbox. |
| [Update Inbox Message](actions/update-inbox-message.md) | update | Updates a message in a specific AgentMail inbox. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves the authenticated organization details from AgentMail. |

### Raw Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Raw Inbox Message](actions/get-raw-inbox-message.md) | read | Retrieves the raw message from a specific AgentMail inbox. |

### Thread

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Inbox Thread](actions/delete-inbox-thread.md) | delete | Deletes a thread from AgentMail, or permanently deletes trashed threads. |
| [Get Inbox Thread](actions/get-inbox-thread.md) | read | Retrieves a thread from a specific AgentMail inbox. |
| [Get Thread](actions/get-thread.md) | read | Retrieves a specific thread from AgentMail. |
| [List Inbox Threads](actions/list-inbox-threads.md) | read | Retrieves threads from a specific AgentMail inbox. |
| [List Threads](actions/list-threads.md) | read | Retrieves threads from AgentMail for the authenticated account. |
| [Update Inbox Thread](actions/update-inbox-thread.md) | update | Updates a thread in a specific AgentMail inbox. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in AgentMail. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from AgentMail. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a specific webhook from AgentMail. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from AgentMail for the authenticated account. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in AgentMail. |


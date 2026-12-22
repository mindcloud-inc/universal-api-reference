# <img src="https://images.mindcloud.co/apps/icons/quo_1773173316041.png" alt="Quo logo" width="28" height="28"> Quo: Universal API

Manage business calls, texts, contacts, and shared inboxes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quo/latest
- **Category:** Support / Contact Center
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.quo.com
- **Vendor API docs:** https://www.quo.com/docs/mdx/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Call By ID](actions/get-call-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quo/actions/get-call-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "callId": "string"
  }
}'
```

## Actions (27)

### Callrecording

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Recordings](actions/get-call-recordings.md) | read | Retrieves recordings for a Quo call. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call By ID](actions/get-call-by-id.md) | read | Retrieves a call from Quo by ID. |
| [List Calls](actions/list-calls.md) | read | Retrieves all existing calls from Quo. |

### Callsummary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Summary](actions/get-call-summary.md) | read | Retrieves a summary for a Quo call. |

### Calltranscript

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Transcript](actions/get-call-transcript.md) | read | Retrieves a transcription for a Quo call. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Quo. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Quo. |
| [Get Contact By ID](actions/get-contact-by-id.md) | read | Retrieves a contact from Quo by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all contacts from Quo. |
| [Update Contact By ID](actions/update-contact-by-id.md) | update | Updates an existing contact in Quo. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversations](actions/list-conversations.md) | read | Retrieves all existing conversations from Quo. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Custom Fields](actions/get-contact-custom-fields.md) | read | Retrieves contact custom fields from Quo. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message By ID](actions/get-message-by-id.md) | read | Retrieves a message from Quo by ID. |
| [Send Message](actions/send-message.md) | create | Sends a text message in Quo. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves all messages from Quo. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phone Number By ID](actions/get-phone-number-by-id.md) | read | Retrieves a phone number from Quo by ID. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves all phone numbers from Quo. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User By ID](actions/get-user-by-id.md) | read | Retrieves a user from Quo by ID. |
| [List Users](actions/list-users.md) | read | Retrieves all users from Quo. |

### Voicemail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Voicemail](actions/get-call-voicemail.md) | read | Retrieves a voicemail for a Quo call. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call Summary Webhook](actions/create-call-summary-webhook.md) | create | Creates a new webhook for Quo call summaries. |
| [Create Call Transcript Webhook](actions/create-call-transcript-webhook.md) | create | Creates a new webhook for Quo call transcripts. |
| [Create Call Webhook](actions/create-call-webhook.md) | create | Creates a new webhook for Quo calls. |
| [Create Message Webhook](actions/create-message-webhook.md) | create | Creates a new webhook for Quo messages. |
| [Delete Webhook By ID](actions/delete-webhook-by-id.md) | delete | Deletes an existing webhook from Quo. |
| [Get Webhook By ID](actions/get-webhook-by-id.md) | read | Retrieves a webhook from Quo by ID. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhooks from Quo. |


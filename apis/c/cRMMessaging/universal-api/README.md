# <img src="https://images.mindcloud.co/apps/icons/light-blue_1774298995829.jpeg" alt="CRM Messaging logo" width="28" height="28"> CRM Messaging: Universal API

Send SMS, WhatsApp, voice calls, and manage contacts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cRMMessaging/latest
- **Category:** Support / Contact Center
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crm-messaging.cloud
- **Vendor API docs:** https://crm-messaging.cloud/docs-category/api-documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cRMMessaging/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (7)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Make Voice Call](actions/make-voice-call.md) | create | Starts a voice call in CRM Messaging. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in CRM Messaging. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from CRM Messaging. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in CRM Messaging. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from CRM Messaging. |
| [Send SMS](actions/send-sms.md) | create | Sends an SMS from CRM Messaging. |
| [Send WhatsApp Template](actions/send-whats-app-template.md) | create | Sends a WhatsApp template from CRM Messaging. |


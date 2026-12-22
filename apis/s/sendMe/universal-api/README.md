# <img src="https://images.mindcloud.co/apps/icons/endme_1775142448428.png" alt="SendMe logo" width="28" height="28"> SendMe: Universal API

SendMe API wrapper for managing contacts and sending SMS or email campaigns.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendMe/latest
- **Category:** Marketing
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sendme123.com
- **Vendor API docs:** https://docs.sendme123.com/en/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendMe/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read |  |
| [Send Email by Tags](actions/send-email-by-tags.md) | create |  |
| [Send Email to All](actions/send-email-to-all.md) | create |  |
| [Send Email to Contacts](actions/send-email-to-contacts.md) | create |  |
| [Send SMS by Tags](actions/send-sms-by-tags.md) | create |  |
| [Send SMS to All](actions/send-sms-to-all.md) | create |  |
| [Send SMS to Contacts](actions/send-sms-to-contacts.md) | create |  |


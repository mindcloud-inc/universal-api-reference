# <img src="https://images.mindcloud.co/apps/icons/remindlo_1775834415724.png" alt="Remindlo logo" width="28" height="28"> Remindlo: Universal API

SMS reminder platform for managing reminder campaigns, contacts, one-time messages, and webhook endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/remindlo/latest
- **Category:** Support / Contact Center
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.remindlo.co.uk
- **Vendor API docs:** https://www.remindlo.co.uk/help/sms-reminder-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/remindlo/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Campaign Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Enroll Contact In Campaign](actions/enroll-contact-in-campaign.md) | create |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Upsert Contact](actions/upsert-contact.md) | create |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |


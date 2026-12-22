# <img src="https://images.mindcloud.co/apps/icons/cloud-contact-ai_1782741470340.png" alt="CloudContactAI logo" width="28" height="28"> CloudContactAI: Universal API

CloudContactAI lets you manage clients, contacts, campaigns, collection settings, and SMS messaging with bearer-token authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudContactAI/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudcontactai.com
- **Vendor API docs:** https://developer.cloudcontactai.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Create Client Campaign](actions/create-client-campaign.md) | create |  |
| [Create Collection Campaign](actions/create-collection-campaign.md) | create |  |
| [Create Direct Campaign](actions/create-direct-campaign.md) | create |  |
| [Delete Campaign by ID](actions/delete-campaign-by-id.md) | delete |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [List Client Campaigns](actions/list-client-campaigns.md) | read |  |
| [Requeue Campaign](actions/requeue-campaign.md) | update |  |
| [Send Campaign Messages](actions/send-campaign-messages.md) | create |  |
| [Update Client Campaign](actions/update-client-campaign.md) | update |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Delete Client by ID](actions/delete-client-by-id.md) | delete |  |
| [Get Client by ID](actions/get-client-by-id.md) | read |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Patch Client by ID](actions/patch-client-by-id.md) | update |  |
| [Update Client by ID](actions/update-client-by-id.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Create Contacts](actions/batch-create-contacts.md) | create |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact by ID](actions/delete-contact-by-id.md) | delete |  |
| [Get Contact by ID](actions/get-contact-by-id.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Contacts with Email](actions/list-contacts-with-email.md) | read |  |
| [List Contacts with Phone](actions/list-contacts-with-phone.md) | read |  |
| [List Contacts without Call Record](actions/list-contacts-without-call-record.md) | read |  |
| [Update Contact by ID](actions/update-contact-by-id.md) | update |  |

### Engagements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Contact Message](actions/get-campaign-contact-message.md) | read |  |
| [Get Message by ID](actions/get-message-by-id.md) | read |  |
| [List Incoming Messages](actions/list-incoming-messages.md) | read |  |
| [List Messages by Campaign](actions/list-messages-by-campaign.md) | read |  |
| [List Messages by Contact](actions/list-messages-by-contact.md) | read |  |
| [List Sent Messages](actions/list-sent-messages.md) | read |  |
| [Send Contact Message](actions/send-contact-message.md) | create |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Message Stats](actions/get-campaign-message-stats.md) | read |  |
| [Get Collection Client Settings](actions/get-collection-client-settings.md) | read |  |
| [Get Collection Debtor by Track ID](actions/get-collection-debtor-by-track-id.md) | read |  |
| [Get Contact Call Record](actions/get-contact-call-record.md) | read |  |
| [Update Collection Client Settings](actions/update-collection-client-settings.md) | update |  |


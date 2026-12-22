# <img src="https://images.mindcloud.co/apps/icons/send-x_1774552618266.png" alt="SendX logo" width="28" height="28"> SendX: Universal API

Manage SendX contacts, lists, campaigns, and email templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendX/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sendx.io/
- **Vendor API docs:** https://docs.sendx.io/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendX/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [Get Campaign Report](actions/get-campaign-report.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |
| [Identify Bulk Contacts](actions/identify-bulk-contacts.md) | create |  |
| [Identify Contact](actions/identify-contact.md) | create |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create |  |
| [Get Custom Field](actions/get-custom-field.md) | read |  |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |
| [Update Custom Field](actions/update-custom-field.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Template](actions/create-email-template.md) | create |  |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Get List](actions/get-list.md) | read |  |
| [List Lists](actions/list-lists.md) | read |  |
| [Update List](actions/update-list.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Update Tag](actions/update-tag.md) | update |  |


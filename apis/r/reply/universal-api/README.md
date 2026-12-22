# Reply: Universal API

Manage Reply campaigns, contacts, sequences, schedules, and outreach emails

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reply/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://reply.io/
- **Vendor API docs:** https://apidocs.reply.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get List of Campaigns](actions/get-list-of-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reply/actions/get-list-of-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Get Campaign By Id](actions/get-campaign-by-id.md) | read |  |
| [Get List of Campaigns](actions/get-list-of-campaigns.md) | read |  |
| [Pause Campaign](actions/pause-campaign.md) | update |  |
| [Start Campaign](actions/start-campaign.md) | update |  |
| [Update Campaign Settings](actions/update-campaign-settings.md) | update |  |

### Campaign Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Push Contact To Sequence](actions/push-contact-to-sequence.md) | update |  |
| [Remove Contact From Sequence](actions/remove-contact-from-sequence.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create New Contact](actions/create-new-contact.md) | create |  |
| [Delete Contact By Id](actions/delete-contact-by-id.md) | delete |  |
| [Get All Contacts](actions/get-all-contacts.md) | read |  |
| [Get Contact By Email](actions/get-contact-by-email.md) | read |  |
| [Get Contact By Id](actions/get-contact-by-id.md) | read |  |
| [Lookup Prospect Id](actions/lookup-prospect-id.md) | read |  |
| [Update Contact By Email](actions/update-contact-by-email.md) | update |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Fields](actions/get-custom-fields.md) | read |  |

### Direct Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Direct Email To Prospect](actions/send-direct-email-to-prospect.md) | create |  |

### Email Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Accounts](actions/get-email-accounts.md) | read |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Get All Lists](actions/get-all-lists.md) | read |  |
| [Get Contacts In List](actions/get-contacts-in-list.md) | read |  |

### List Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Move Contact To List](actions/move-contact-to-list.md) | update |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedules](actions/get-schedules.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Templates](actions/get-templates.md) | read |  |


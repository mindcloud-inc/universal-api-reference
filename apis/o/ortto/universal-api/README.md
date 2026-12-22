# <img src="https://images.mindcloud.co/apps/icons/icon_1773685460719.png" alt="Ortto logo" width="28" height="28"> Ortto: Universal API

Manage customer data, audiences, and marketing activity in Ortto

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ortto/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ortto.com
- **Vendor API docs:** https://help.ortto.com/c-49-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Export Campaign Data](actions/export-campaign-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ortto/actions/export-campaign-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Export Campaign Data](actions/export-campaign-data.md) | read |  |
| [List Sent Campaigns](actions/list-sent-campaigns.md) | read |  |

### Custom Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Activity Event](actions/create-custom-activity-event.md) | create |  |

### Custom Activity Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Custom Activity](actions/archive-custom-activity.md) | delete |  |
| [Create Custom Activity Definition](actions/create-custom-activity-definition.md) | create |  |
| [Modify Custom Activity Definition](actions/modify-custom-activity-definition.md) | update |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Custom Field](actions/create-account-custom-field.md) | create |  |
| [Create Person Custom Field](actions/create-person-custom-field.md) | create |  |
| [Delete Custom Field](actions/delete-custom-field.md) | delete |  |
| [List Account Custom Fields](actions/list-account-custom-fields.md) | read |  |
| [List Person Custom Fields](actions/list-person-custom-fields.md) | read |  |
| [Update Account Custom Field](actions/update-account-custom-field.md) | update |  |
| [Update Person Custom Field](actions/update-person-custom-field.md) | update |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Accounts](actions/archive-accounts.md) | update |  |
| [Archive People](actions/archive-people.md) | update |  |
| [Delete Accounts](actions/delete-accounts.md) | delete |  |
| [Delete People](actions/delete-people.md) | delete |  |
| [Get Accounts](actions/get-accounts.md) | read |  |
| [Get Email Suppression List](actions/get-email-suppression-list.md) | read |  |
| [Get People](actions/get-people.md) | read |  |
| [Get People Subscription Statuses](actions/get-people-subscription-statuses.md) | read |  |
| [List Audiences](actions/list-audiences.md) | read |  |
| [Remove Email Suppression List Entries](actions/remove-email-suppression-list-entries.md) | update |  |
| [Restore Accounts](actions/restore-accounts.md) | update |  |
| [Restore People](actions/restore-people.md) | update |  |
| [Subscribe Audience Members](actions/subscribe-audience-members.md) | update |  |
| [Unsubscribe Audience Members](actions/unsubscribe-audience-members.md) | update |  |
| [Upsert Accounts](actions/upsert-accounts.md) | create |  |
| [Upsert People](actions/upsert-people.md) | create |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |


# <img src="https://images.mindcloud.co/apps/icons/level-icon_1775828974507.png" alt="Level logo" width="28" height="28"> Level: Universal API

Level helps security teams manage devices, groups, tags, alerts, automations, and custom fields through the Level REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/level/latest
- **Category:** IT Operations / Observability
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://level.io/
- **Vendor API docs:** https://levelapi.readme.io/reference/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups](actions/list-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/level/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List Alerts](actions/list-alerts.md) | read | Retrieves a list of alerts from Level. |
| [Resolve Alert](actions/resolve-alert.md) | update | Resolves an active alert in Level. |
| [Show Alert](actions/show-alert.md) | read | Retrieves an existing alert from Level. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in Level. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes an existing custom field from Level. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves a list of custom fields from Level. |
| [Show Custom Field](actions/show-custom-field.md) | read | Retrieves an existing custom field from Level. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates an existing custom field in Level. |

### Custom Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Custom Field Value](actions/delete-custom-field-value.md) | delete | Deletes a custom field value from Level. |
| [List Custom Field Values](actions/list-custom-field-values.md) | read | Retrieves custom field values from Level. |
| [Update Custom Field Value](actions/update-custom-field-value.md) | update | Updates a custom field value in Level. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Device](actions/delete-device.md) | delete | Deletes an existing device from Level. |
| [List Devices](actions/list-devices.md) | read | Retrieves a list of devices from Level. |
| [Show Device](actions/show-device.md) | read | Retrieves an existing device from Level. |
| [Update Device](actions/update-device.md) | update | Updates an existing device in Level. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Devices to Group](actions/assign-devices-to-group.md) | update | Assigns devices to a group in Level. |
| [Create Group](actions/create-group.md) | create | Creates a new group in Level. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Level. |
| [List Groups](actions/list-groups.md) | read | Retrieves a list of groups from Level. |
| [Remove Devices from Group](actions/remove-devices-from-group.md) | delete | Removes devices from a group in Level. |
| [Show Group](actions/show-group.md) | read | Retrieves an existing group from Level. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Level. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Level. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Level. |
| [List Tags](actions/list-tags.md) | read | Retrieves a list of tags from Level. |
| [Remove Tag from Devices](actions/remove-tag-from-devices.md) | delete | Removes a tag from devices in Level. |
| [Show Tag](actions/show-tag.md) | read | Retrieves an existing tag from Level. |
| [Tag Devices](actions/tag-devices.md) | update | Applies a tag to devices in Level. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Level. |

### Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Webhook](actions/trigger-webhook.md) | update | Triggers an automation webhook in Level. |


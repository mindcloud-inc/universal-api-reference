# <img src="https://images.mindcloud.co/apps/icons/audienceful_1774359338423.png" alt="Audienceful logo" width="28" height="28"> Audienceful: Universal API

Manage people, custom fields, events, and send reports.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/audienceful/latest
- **Category:** Marketing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.audienceful.com
- **Vendor API docs:** https://developer.audienceful.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/audienceful/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Audienceful. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from Audienceful. |
| [List People](actions/list-people.md) | read | Retrieves a list of people from Audienceful. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Audienceful. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Event](actions/trigger-event.md) | create | Triggers Audienceful automations by event name. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field](actions/create-field.md) | create | Creates a new custom field in Audienceful. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing custom field from Audienceful. |
| [List Fields](actions/list-fields.md) | read | Retrieves a list of custom fields from Audienceful. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Send Reports](actions/list-send-reports.md) | read | Retrieves a list of send reports from Audienceful. |


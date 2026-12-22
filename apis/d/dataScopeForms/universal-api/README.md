# <img src="https://images.mindcloud.co/apps/icons/data-scope-forms_1773863218678.png" alt="DataScope Forms logo" width="28" height="28"> DataScope Forms: Universal API

Access DataScope form answers, metadata, locations, lists, task assignments, notifications, and generated files through the public DataScope API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataScopeForms/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mydatascope.com/
- **Vendor API docs:** https://dscope.github.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Answers](actions/list-answers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataScopeForms/actions/list-answers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in DataScope Forms. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from DataScope Forms. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in DataScope Forms. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from DataScope Forms. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Assignment](actions/create-task-assignment.md) | create | Creates a task assignment in DataScope Forms. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update List Elements](actions/bulk-update-list-elements.md) | update | Updates list elements in DataScope Forms by replacing the full list. |
| [Create List](actions/create-list.md) | create | Creates a new list in DataScope Forms. |
| [Create List Element](actions/create-list-element.md) | create | Creates a new list element in DataScope Forms. |
| [Get List Element](actions/get-list-element.md) | read | Retrieves a list element from DataScope Forms. |
| [List Answers](actions/list-answers.md) | read | Retrieves submitted answers from DataScope Forms. |
| [List Answers with Metadata](actions/list-answers-with-metadata.md) | read | Retrieves submitted answers with metadata from DataScope Forms. |
| [List Generated Files](actions/list-generated-files.md) | read | Retrieves generated files from DataScope Forms. |
| [List List Elements](actions/list-list-elements.md) | read | Retrieves list elements from DataScope Forms. |
| [Update List Element](actions/update-list-element.md) | update | Updates an existing list element in DataScope Forms. |


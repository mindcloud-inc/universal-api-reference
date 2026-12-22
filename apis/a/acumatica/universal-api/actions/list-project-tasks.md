# Acumatica: List Project Tasks



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-project-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-project-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-project-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated fields. For task dates, include Properties in select and set expand to Properties. Example: `ProjectID,ProjectTaskID,Properties`. |
| `expand` | string | no | Comma-separated linked entities. Expand Properties for PlannedEndDate (scheduled due date) and EndDate (actual finish). A task may have no planned end date. Example: `Properties`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `Status eq 'Active'`. |
| `custom` | string | no | Comma-separated custom fields to return. Example: `ProjectTaskID,Description`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "Default": {
        "value": true
      },
      "Description": {
        "value": "string"
      },
      "id": "string",
      "LastModifiedDateTime": {
        "value": "string"
      },
      "note": {
        "value": "string"
      },
      "ProjectID": {
        "value": "string"
      },
      "ProjectTaskID": {
        "value": "string"
      },
      "properties": {
        "endDate": {
          "value": "string"
        },
        "plannedEndDate": {
          "value": "string"
        }
      },
      "rowNumber": 1,
      "Status": {
        "value": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links.files:put` | string |  |
| `_links.self` | string |  |
| `Default.value` | boolean |  |
| `Description.value` | string |  |
| `id` | string |  |
| `LastModifiedDateTime.value` | string |  |
| `note.value` | string |  |
| `ProjectID.value` | string |  |
| `ProjectTaskID.value` | string |  |
| `properties.endDate.value` | string | Actual task finish, when set. Expand Properties. |
| `properties.plannedEndDate.value` | string | Scheduled task finish (due date), when set. Expand Properties. |
| `rowNumber` | number |  |
| `Status.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/ProjectTask` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-tasks.md) for the provider-specific parameters and requirements.


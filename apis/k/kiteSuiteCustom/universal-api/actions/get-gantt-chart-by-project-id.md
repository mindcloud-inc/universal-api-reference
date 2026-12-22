# Kite Suite: Get Gantt chart by project ID



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-gantt-chart-by-project-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-gantt-chart-by-project-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-gantt-chart-by-project-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the project associated with the Gantt chart |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "createdBy": "string",
      "end": "string",
      "isEnable": true,
      "isTrashed": true,
      "projectID": "string",
      "start": "string",
      "title": "string",
      "view": "string",
      "viewDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | ID of the Gantt entry |
| `createdBy` | string | ID of the user who created the Gantt entry |
| `end` | string | ID of the task custom field that represents the end |
| `isEnable` | boolean | Whether the Gantt entry is enabled or not |
| `isTrashed` | boolean | Whether the Gantt entry is trashed or not |
| `projectID` | string | ID of the associated project |
| `start` | string | ID of the task custom field that represents the start |
| `title` | string | Title of the Gantt entry |
| `view` | string | The view mode of the Gantt entry |
| `viewDate` | string | View date of the Gantt entry |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/gantt/project/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-gantt-chart-by-project-id.md) for the provider-specific parameters and requirements.


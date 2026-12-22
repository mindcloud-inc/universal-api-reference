# Datarobot: List Use Case Projects

Retrieves projects for a use case from Datarobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-use-case-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datarobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-use-case-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "useCaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-use-case-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "useCaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `useCaseId` | string | yes | The ID of the use case. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "datasetId": "string",
      "name": "Ava Chen",
      "projectId": "string",
      "stage": "string",
      "target": "string",
      "targetType": "string",
      "timeAware": true,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `datasetId` | string |  |
| `name` | string |  |
| `projectId` | string |  |
| `stage` | string |  |
| `target` | string |  |
| `targetType` | string |  |
| `timeAware` | boolean |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Datarobot API, this operation is `GET /useCases/:useCaseId/projects/` (base URL `https://app.datarobot.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-use-case-projects.md) for the provider-specific parameters and requirements.


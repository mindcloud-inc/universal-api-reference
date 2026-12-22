# Datarobot: Get Project

Retrieves details for a project from Datarobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datarobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "catalogId": "string",
      "catalogVersionId": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "fileName": "Ava Chen",
      "id": "string",
      "metric": "string",
      "projectName": "Ava Chen",
      "stage": "string",
      "target": "string",
      "targetType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `catalogId` | string |  |
| `catalogVersionId` | string |  |
| `created` | date |  |
| `fileName` | string |  |
| `id` | string |  |
| `metric` | string |  |
| `projectName` | string |  |
| `stage` | string |  |
| `target` | string |  |
| `targetType` | string |  |

## Native endpoint

Through the native Datarobot API, this operation is `GET /projects/:projectId/` (base URL `https://app.datarobot.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.


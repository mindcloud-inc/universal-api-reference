# Datarobot: List Project Models

Retrieves models for a project from Datarobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-project-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datarobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-project-models/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-project-models/run', {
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
      "featurelistName": "Ava Chen",
      "id": "string",
      "isFrozen": true,
      "isStarred": true,
      "modelCategory": "string",
      "modelFamily": "string",
      "modelNumber": 1,
      "modelType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `featurelistName` | string |  |
| `id` | string |  |
| `isFrozen` | boolean |  |
| `isStarred` | boolean |  |
| `modelCategory` | string |  |
| `modelFamily` | string |  |
| `modelNumber` | number |  |
| `modelType` | string |  |

## Native endpoint

Through the native Datarobot API, this operation is `GET /projects/:projectId/models/` (base URL `https://app.datarobot.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-models.md) for the provider-specific parameters and requirements.


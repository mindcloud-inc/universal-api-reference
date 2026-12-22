# Clarifai: List Models

Retrieves models from Clarifai.

```
POST https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clarifai `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-models/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    },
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
| `appId` | string | yes | Clarifai app ID. |
| `search` | string | no | Search term for model ID or name. |
| `modelTypeId` | string | no | Filter by model type ID. |
| `trainedOnly` | boolean | no | Return only trained models. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "billingType": 1,
      "createdAt": "string",
      "deployRestriction": 1,
      "id": "string",
      "modelTypeId": "string",
      "modifiedAt": "string",
      "name": "Ava Chen",
      "userId": "string",
      "visibility": {
        "gettable": 1
      },
      "workflowRecommended": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `billingType` | number |  |
| `createdAt` | string |  |
| `deployRestriction` | number |  |
| `id` | string |  |
| `modelTypeId` | string |  |
| `modifiedAt` | string |  |
| `name` | string |  |
| `userId` | string |  |
| `visibility.gettable` | number |  |
| `workflowRecommended` | boolean |  |

## Native endpoint

Through the native Clarifai API, this operation is `GET /v2/users/me/apps/:appId/models` (base URL `https://api.clarifai.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.


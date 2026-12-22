# Clarifai: List Workflows

Retrieves workflows from Clarifai.

```
POST https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clarifai `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-workflows/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/list-workflows/run', {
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
| `search` | string | no | Search term for workflow ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "createdAt": "string",
      "description": "string",
      "id": "string",
      "image": {
        "hosted": {
          "crossorigin": "string",
          "prefix": "string",
          "sizes": [
            "string"
          ],
          "suffix": "string"
        },
        "url": "https://example.com"
      },
      "modifiedAt": "string",
      "nodes": [
        {
          "id": "string",
          "model": {
            "appId": "string",
            "id": "string",
            "modelTypeId": "string",
            "modelVersion": {
              "id": "string"
            },
            "name": "Ava Chen",
            "userId": "string"
          }
        }
      ],
      "notes": "string",
      "userId": "string",
      "version": {
        "id": "string"
      },
      "visibility": {
        "gettable": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `id` | string |  |
| `image.hosted.crossorigin` | string |  |
| `image.hosted.prefix` | string |  |
| `image.hosted.sizes[]` | string |  |
| `image.hosted.suffix` | string |  |
| `image.url` | string |  |
| `modifiedAt` | string |  |
| `nodes[].id` | string |  |
| `nodes[].model.appId` | string |  |
| `nodes[].model.id` | string |  |
| `nodes[].model.modelTypeId` | string |  |
| `nodes[].model.modelVersion.id` | string |  |
| `nodes[].model.name` | string |  |
| `nodes[].model.userId` | string |  |
| `notes` | string |  |
| `userId` | string |  |
| `version.id` | string |  |
| `visibility.gettable` | number |  |

## Native endpoint

Through the native Clarifai API, this operation is `GET /v2/users/me/apps/:appId/workflows` (base URL `https://api.clarifai.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-workflows.md) for the provider-specific parameters and requirements.


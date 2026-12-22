# Clarifai: Get Workflow By ID

Retrieves a workflow from Clarifai.

```
POST https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/get-workflow-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clarifai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/get-workflow-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "workflowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/get-workflow-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "workflowId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Clarifai app ID. |
| `workflowId` | string | yes | Clarifai workflow ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "createdAt": "string",
      "id": "string",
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
| `id` | string |  |
| `modifiedAt` | string |  |
| `nodes[].id` | string |  |
| `nodes[].model.appId` | string |  |
| `nodes[].model.id` | string |  |
| `nodes[].model.modelTypeId` | string |  |
| `nodes[].model.modelVersion.id` | string |  |
| `nodes[].model.name` | string |  |
| `nodes[].model.userId` | string |  |
| `userId` | string |  |
| `version.id` | string |  |
| `visibility.gettable` | number |  |

## Native endpoint

Through the native Clarifai API, this operation is `GET /v2/users/me/apps/:appId/workflows/:workflowId` (base URL `https://api.clarifai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-by-id.md) for the provider-specific parameters and requirements.


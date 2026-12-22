# Clarifai: Update Dataset

Updates an existing dataset in Clarifai.

```
POST https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/update-dataset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clarifai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/update-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clarifai/actions/update-dataset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | no | Clarifai app ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "createdAt": "string",
      "defaultAnnotationFilter": {
        "appId": "string",
        "createdAt": "string",
        "id": "string",
        "modifiedAt": "string",
        "userId": "string"
      },
      "description": "string",
      "id": "string",
      "modifiedAt": "string",
      "userId": "string",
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
| `defaultAnnotationFilter.appId` | string |  |
| `defaultAnnotationFilter.createdAt` | string |  |
| `defaultAnnotationFilter.id` | string |  |
| `defaultAnnotationFilter.modifiedAt` | string |  |
| `defaultAnnotationFilter.userId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `modifiedAt` | string |  |
| `userId` | string |  |
| `visibility.gettable` | number |  |

## Native endpoint

Through the native Clarifai API, this operation is `PATCH /v2/users/{{credentials.userId}}/apps/{{appId}}/datasets` (base URL `https://api.clarifai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-dataset.md) for the provider-specific parameters and requirements.


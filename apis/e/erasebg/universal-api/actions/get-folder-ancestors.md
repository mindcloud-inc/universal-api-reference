# Erase.bg: Get Folder Ancestors

Retrieves folder ancestors from Erase.bg storage.

```
POST https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-folder-ancestors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Erase.bg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-folder-ancestors/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/get-folder-ancestors/run', {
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
| `id` | string | yes | Folder _id to inspect ancestors for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ancestors": [
        {
          "_id": "string",
          "name": "Ava Chen",
          "path": "string",
          "type": "string"
        }
      ],
      "folder": {
        "_id": "string",
        "name": "Ava Chen",
        "path": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ancestors` | array<object> |  |
| `ancestors[]._id` | string |  |
| `ancestors[].name` | string |  |
| `ancestors[].path` | string |  |
| `ancestors[].type` | string |  |
| `folder` | object |  |
| `folder._id` | string |  |
| `folder.name` | string |  |
| `folder.path` | string |  |
| `folder.type` | string |  |

## Native endpoint

Through the native Erase.bg API, this operation is `GET /service/platform/assets/v1.0/folders/:_id/ancestors` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-folder-ancestors.md) for the provider-specific parameters and requirements.


# Chatvolt AI: Delete/Toggle Artifact

Deletes an artifact from Chatvolt AI, or toggles its active status.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/artifacts-delete/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatvolt AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/artifacts-delete/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatvoltAI/actions/artifacts-delete/run', {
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
| `id` | string | yes |  |
| `action` | string | no | Action to perform: "delete" to remove, "toggle" to switch active status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": {},
      "categoryId": "string",
      "createdAt": "string",
      "customJson": {},
      "description": "string",
      "externalUrl": "https://example.com",
      "id": "string",
      "isActive": true,
      "media": [
        "string"
      ],
      "name": "Ava Chen",
      "price": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | object | Category. |
| `categoryId` | string | CategoryId. |
| `createdAt` | string | CreatedAt. |
| `customJson` | object | CustomJson. |
| `description` | string | Description. |
| `externalUrl` | string | ExternalUrl. |
| `id` | string | Id. |
| `isActive` | boolean | IsActive. |
| `media` | array | Media. |
| `name` | string | Name. |
| `price` | number | Price. |
| `updatedAt` | string | UpdatedAt. |

## Native endpoint

Through the native Chatvolt AI API, this operation is `DELETE /artifacts/{id}` (base URL `https://api.chatvolt.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/artifacts-delete.md) for the provider-specific parameters and requirements.


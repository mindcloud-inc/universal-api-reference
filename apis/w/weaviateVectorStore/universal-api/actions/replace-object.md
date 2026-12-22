# Weaviate Vector Store: Replace Object

Updates an object in Weaviate.

```
POST https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/replace-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weaviate Vector Store `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/replace-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "objectId": "string",
    "className": "Ava Chen",
    "properties.title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/replace-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "objectId": "string",
      "className": "Ava Chen",
      "properties.title": "string"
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
| `classFilter` | string | no |  |
| `objectId` | string | yes |  |
| `className` | string | yes |  |
| `properties.title` | string | yes |  |
| `properties.status` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "class": "string",
      "creationTimeUnix": 1,
      "id": "string",
      "lastUpdateTimeUnix": 1,
      "properties": {
        "status": "string",
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `class` | string |  |
| `creationTimeUnix` | number |  |
| `id` | string |  |
| `lastUpdateTimeUnix` | number |  |
| `properties.status` | string |  |
| `properties.title` | string |  |

## Native endpoint

Through the native Weaviate Vector Store API, this operation is `PUT /v1/objects/:id` (base URL `https://tl3apaxxsoiuwhpnsdv19a.c0.us-west3.gcp.weaviate.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-object.md) for the provider-specific parameters and requirements.


# Weaviate Vector Store: Delete an Object Reference with Class Name (Legacy Copy)

Deletes an object reference from Weaviate.

```
POST https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/delete-an-object-reference-with-class-name-legacy-copy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weaviate Vector Store `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/delete-an-object-reference-with-class-name-legacy-copy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "classname": "Ava Chen",
    "id": "string",
    "propertyname": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weaviateVectorStore/actions/delete-an-object-reference-with-class-name-legacy-copy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "classname": "Ava Chen",
      "id": "string",
      "propertyname": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `classname` | string | yes | Name of the collection (class) the source object belongs to. |
| `id` | string | yes | Unique UUID of the source object. |
| `propertyname` | string | yes | Unique name of the reference property of the source object. |
| `consistencyLevel` | string | no | Determines how many replicas must acknowledge a request before it is considered successful. |
| `tenant` | string | no | Specifies the tenant in a request targeting a multi-tenant collection (class). |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Weaviate Vector Store API returns.

## Native endpoint

Through the native Weaviate Vector Store API, this operation is `DELETE /objects/:className/:id/references/:propertyName` (base URL `https://tl3apaxxsoiuwhpnsdv19a.c0.us-west3.gcp.weaviate.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-an-object-reference-with-class-name-legacy-copy.md) for the provider-specific parameters and requirements.


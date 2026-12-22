# Pinecone: List Namespaces

Retrieves namespaces from a Pinecone index.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-namespaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinecone `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-namespaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinecone/actions/list-namespaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `prefix` | string | no | Only return namespaces that start with this prefix. Example: `prod-`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "namespaces": [
        {
          "name": "Ava Chen",
          "record_count": "Ava Chen"
        }
      ],
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `namespaces[].name` | string |  |
| `namespaces[].record_count` | string |  |
| `total_count` | number |  |

## Native endpoint

Through the native Pinecone API, this operation is `GET {{credentials.indexHost}}/namespaces` (base URL `https://api.pinecone.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-namespaces.md) for the provider-specific parameters and requirements.


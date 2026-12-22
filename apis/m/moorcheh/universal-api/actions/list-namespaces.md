# Moorcheh: List Namespaces

Retrieves all namespaces in your Moorcheh account.

```
POST https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/list-namespaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moorcheh `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/list-namespaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moorcheh/actions/list-namespaces/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "namespaces": [
        {
          "created_at": "2026-05-07T12:00:00.000Z",
          "item_count": 1,
          "namespace_name": "Ava Chen",
          "type": "Ava Chen",
          "vector_dimension": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `namespaces` | array<object> | Namespaces returned for the authenticated Moorcheh account. |
| `namespaces[].created_at` | date | Namespace creation timestamp. |
| `namespaces[].item_count` | number | Total item count in the namespace. |
| `namespaces[].namespace_name` | string | Unique namespace name. |
| `namespaces[].type` | string | Namespace type, either text or vector. |
| `namespaces[].vector_dimension` | number | Vector dimension, or null for text namespaces. |

## Native endpoint

Through the native Moorcheh API, this operation is `GET /namespaces` (base URL `https://api.moorcheh.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-namespaces.md) for the provider-specific parameters and requirements.


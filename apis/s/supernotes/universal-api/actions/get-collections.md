# Supernotes: Get Collections

Retrieves your saved collections from Supernotes.

```
POST https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supernotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/get-collections/run', {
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
      "createdWhen": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "modifiedWhen": "2026-05-07T12:00:00.000Z",
      "order": "string",
      "spec": {},
      "view": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdWhen` | date |  |
| `id` | string |  |
| `modifiedWhen` | date |  |
| `order` | string |  |
| `spec` | object |  |
| `view` | object |  |

## Native endpoint

Through the native Supernotes API, this operation is `GET /collections` (base URL `https://api.supernotes.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-collections.md) for the provider-specific parameters and requirements.


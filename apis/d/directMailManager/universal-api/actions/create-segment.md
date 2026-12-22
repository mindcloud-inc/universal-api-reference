# Direct Mail Manager: Create Segment



```
POST https://connect.mindcloud.co/v2/universal/apps/directMailManager/actions/create-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Direct Mail Manager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directMailManager/actions/create-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directMailManager/actions/create-segment/run', {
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
      "conditions": [
        {}
      ],
      "createdAt": "string",
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "total": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conditions` | array<object> |  |
| `createdAt` | string |  |
| `id` | string |  |
| `name` | string |  |
| `object` | string |  |
| `total` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Direct Mail Manager API, this operation is `POST /segments` (base URL `https://api.directmailmanager.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-segment.md) for the provider-specific parameters and requirements.


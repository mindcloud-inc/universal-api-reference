# ManyChat: List Flows

Retrieves page flows from ManyChat.

```
POST https://connect.mindcloud.co/v2/universal/apps/manyChat/actions/list-flows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ManyChat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/manyChat/actions/list-flows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/manyChat/actions/list-flows/run', {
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
      "flows": [
        {
          "folderId": 1,
          "name": "Ava Chen",
          "ns": "string"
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
| `flows[].folderId` | number |  |
| `flows[].name` | string |  |
| `flows[].ns` | string |  |

## Native endpoint

Through the native ManyChat API, this operation is `GET /fb/page/getFlows` (base URL `https://api.manychat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-flows.md) for the provider-specific parameters and requirements.


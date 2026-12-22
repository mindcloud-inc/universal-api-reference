# Claid AI: List Storages

Retrieves connected storages from Claid AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/list-storages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Claid AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/list-storages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/list-storages/run', {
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
      "id": 1,
      "name": "Ava Chen",
      "parameters": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Storage identifier. |
| `name` | string | Storage name in Claid. |
| `parameters` | object | Connector-specific storage parameters. |
| `type` | string | Storage connector type. |

## Native endpoint

Through the native Claid AI API, this operation is `GET storage/storages` (base URL `https://api.claid.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-storages.md) for the provider-specific parameters and requirements.


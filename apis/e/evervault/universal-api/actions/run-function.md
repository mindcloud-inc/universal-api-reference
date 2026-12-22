# Evervault: Run Function

Creates a function run in Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/run-function/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/run-function/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/run-function/run', {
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
      "createdAt": 1,
      "error": {},
      "id": "string",
      "result": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `error` | object |  |
| `id` | string |  |
| `result` | object |  |
| `status` | string |  |

## Native endpoint

Through the native Evervault API, this operation is `POST /functions/{function_name}/runs` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-function.md) for the provider-specific parameters and requirements.


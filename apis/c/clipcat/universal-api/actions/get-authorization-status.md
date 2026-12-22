# Clipcat: Get Authorization Status

Retrieves authorization status for the current Clipcat workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-authorization-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clipcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-authorization-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-authorization-status/run', {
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
      "message": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `workspace` | string |  |

## Native endpoint

Through the native Clipcat API, this operation is `GET /v1/auth` (base URL `https://api.clipcat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-authorization-status.md) for the provider-specific parameters and requirements.


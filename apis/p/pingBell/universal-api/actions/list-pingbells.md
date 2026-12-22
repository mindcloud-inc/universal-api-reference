# PingBell: List PingBells

Retrieves PingBells from your PingBell account.

```
POST https://connect.mindcloud.co/v2/universal/apps/pingBell/actions/list-pingbells/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PingBell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pingBell/actions/list-pingbells/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pingBell/actions/list-pingbells/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | The PingBell ID. |
| `name` | string | The PingBell name. |

## Native endpoint

Through the native PingBell API, this operation is `GET /userPingbells` (base URL `https://app.pingbell.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-pingbells.md) for the provider-specific parameters and requirements.


# Morningmate: List Bots

Retrieves notification bots from Morningmate.

```
POST https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/list-bots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Morningmate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morningmate/actions/list-bots/run', {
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
      "botId": "string",
      "botName": "Ava Chen",
      "botProperty": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | string | Notification bot ID. |
| `botName` | string | Notification bot name. |
| `botProperty` | string | Notification bot property. |

## Native endpoint

Through the native Morningmate API, this operation is `GET /v1/bots` (base URL `https://api.morningmate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bots.md) for the provider-specific parameters and requirements.


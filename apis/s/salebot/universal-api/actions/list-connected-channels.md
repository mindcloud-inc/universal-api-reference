# Salebot: List Connected Channels



```
POST https://connect.mindcloud.co/v2/universal/apps/salebot/actions/list-connected-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salebot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salebot/actions/list-connected-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salebot/actions/list-connected-channels/run', {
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
      "avito": [
        {}
      ],
      "email": [
        {}
      ],
      "facebook": [
        {}
      ],
      "instagram": [
        {}
      ],
      "ok": [
        {}
      ],
      "onlineChat": [
        {}
      ],
      "projectId": 1,
      "telegram": [
        {}
      ],
      "viber": [
        {}
      ],
      "vkontakte": [
        {}
      ],
      "whatsapp": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avito` | array<object> |  |
| `email` | array<object> |  |
| `facebook` | array<object> |  |
| `instagram` | array<object> |  |
| `ok` | array<object> |  |
| `onlineChat` | array<object> |  |
| `projectId` | number |  |
| `telegram` | array<object> |  |
| `viber` | array<object> |  |
| `vkontakte` | array<object> |  |
| `whatsapp` | array<object> |  |

## Native endpoint

Through the native Salebot API, this operation is `GET /connected_channels` (base URL `https://chatter.salebot.pro/api/{{credentials.apiKey}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-connected-channels.md) for the provider-specific parameters and requirements.


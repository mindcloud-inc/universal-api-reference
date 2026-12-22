# MoySklad: Get notification settings

Retrieves the notification settings from MoySklad.

```
POST https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-notification-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoySklad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-notification-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/get-notification-settings/run', {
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
      "groups": [
        {}
      ],
      "meta": {},
      "types": [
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
| `groups` | array<object> |  |
| `meta` | object |  |
| `types` | array<object> |  |

## Native endpoint

Through the native MoySklad API, this operation is `GET notification/settings` (base URL `https://api.moysklad.ru/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-notification-settings.md) for the provider-specific parameters and requirements.


# TgBooster: List Cabinets

Retrieves Telegram Ads cabinets from TgBooster.

```
POST https://connect.mindcloud.co/v2/universal/apps/tgBooster/actions/list-cabinets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TgBooster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tgBooster/actions/list-cabinets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tgBooster/actions/list-cabinets/run', {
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "photo": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Cabinet creation timestamp. |
| `id` | number | Cabinet ID. |
| `name` | string | Cabinet name. |
| `photo` | string | Cabinet photo value. |

## Native endpoint

Through the native TgBooster API, this operation is `POST /cabinets` (base URL `https://api.tgbooster.ru/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cabinets.md) for the provider-specific parameters and requirements.


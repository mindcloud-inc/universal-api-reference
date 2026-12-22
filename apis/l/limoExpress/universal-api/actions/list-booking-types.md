# LimoExpress: List Booking Types

Retrieves booking types from the LimoExpress organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/list-booking-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LimoExpress `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/list-booking-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/list-booking-types/run', {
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
      "code": "string",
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
| `code` | string | Booking type code, when available. |
| `id` | string | Booking type identifier. |
| `name` | string | Booking type display name. |

## Native endpoint

Through the native LimoExpress API, this operation is `GET /api/integration/booking-types` (base URL `https://api.limoexpress.me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booking-types.md) for the provider-specific parameters and requirements.


# Bookingmood: Delete Bookings

Deletes booking records from the Bookingmood API.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookingmood/actions/delete-bookings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookingmood `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookingmood/actions/delete-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookingmood/actions/delete-bookings/run', {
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
      "confirmed_at": "2026-05-07T12:00:00.000Z",
      "created_at": "2026-05-07T12:00:00.000Z",
      "creator_id": "string",
      "currency": "string",
      "display_currency": "string",
      "exchange_rate": 1,
      "id": "string",
      "method": "string",
      "organization_id": "string",
      "reference": "string",
      "secret": "string",
      "silent": true,
      "site_id": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "widget_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confirmed_at` | date |  |
| `created_at` | date |  |
| `creator_id` | string |  |
| `currency` | string |  |
| `display_currency` | string |  |
| `exchange_rate` | number |  |
| `id` | string |  |
| `method` | string |  |
| `organization_id` | string |  |
| `reference` | string |  |
| `secret` | string |  |
| `silent` | boolean |  |
| `site_id` | string |  |
| `updated_at` | date |  |
| `widget_id` | string |  |

## Native endpoint

Through the native Bookingmood API, this operation is `DELETE /bookings` (base URL `https://api.bookingmood.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-bookings.md) for the provider-specific parameters and requirements.


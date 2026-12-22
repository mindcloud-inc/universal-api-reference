# BoothBook: List Bookings

Retrieves bookings from BoothBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/list-bookings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoothBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/list-bookings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/list-bookings/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | date | no | Start date in ISO format (YYYY-MM-DD). Example: `2026-03-27`. |
| `end` | date | no | End date in ISO format (YYYY-MM-DD). Example: `2026-03-28`. |
| `scope` | string | no | Use minimal or full to control booking response detail. Default: `minimal`. Example: `minimal`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookings": {},
      "message": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookings` | object | Raw BoothBook booking map keyed by booking ID until runtime mapper verification is completed. |
| `message` | string |  |
| `result` | string | BoothBook result status. |

## Native endpoint

Through the native BoothBook API, this operation is `POST /api/v1/get/bookings` (base URL `https://mindcloud.boothbook.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bookings.md) for the provider-specific parameters and requirements.


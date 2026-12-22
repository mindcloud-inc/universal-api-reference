# Evenium: List Guest Accommodations

Retrieves guest accommodations from Evenium.

```
POST https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-guest-accommodations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evenium `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-guest-accommodations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": 1,
    "eventId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-guest-accommodations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": 1,
      "eventId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | number | yes | The Evenium Contact ID. |
| `eventId` | number | yes | The Evenium Event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkinDate": "2026-05-07T12:00:00.000Z",
      "checkoutDate": "2026-05-07T12:00:00.000Z",
      "roomId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkinDate` | date | Accommodation check-in date. |
| `checkoutDate` | date | Accommodation check-out date. |
| `roomId` | number | Booked room ID. |
| `status` | string | Accommodation status. |

## Native endpoint

Through the native Evenium API, this operation is `GET /events/:eventId/guests/:contactId/accommodations` (base URL `https://evenium.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-guest-accommodations.md) for the provider-specific parameters and requirements.


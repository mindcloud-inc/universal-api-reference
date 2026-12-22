# Orufy Bookings: Get Event Availability



```
POST https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-event-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orufy Bookings `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-event-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessLink": "https://example.com",
    "slug": "string",
    "timezone": "string",
    "start": "2026-05-07T12:00:00.000Z",
    "end": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orufyBookings/actions/get-event-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessLink": "https://example.com",
      "slug": "string",
      "timezone": "string",
      "start": "2026-05-07T12:00:00.000Z",
      "end": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessLink` | string | yes | The Orufy access link, for example `mindcloud`. |
| `slug` | string | yes | The public event slug, for example `30-min-intro-call`. |
| `timezone` | string | yes | An IANA timezone, for example `America/Sao_Paulo`. |
| `start` | date | yes | The start date to check availability for, in ISO format. |
| `end` | date | yes | The end date to check availability for, in ISO format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "countryCode": "string",
      "days": {},
      "isSuccess": true,
      "maximumEnd": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `countryCode` | string |  |
| `days` | object |  |
| `isSuccess` | boolean |  |
| `maximumEnd` | date |  |

## Native endpoint

Through the native Orufy Bookings API, this operation is `POST /website/dates` (base URL `https://bookings.orufy.com/api/v1/bookings`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-availability.md) for the provider-specific parameters and requirements.


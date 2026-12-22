# Trak Qr Automation: Get Partner Balance

Retrieves partner balance from Trak Qr Automation.

```
POST https://connect.mindcloud.co/v2/universal/apps/trakQrAutomation/actions/get-partner-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trak Qr Automation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trakQrAutomation/actions/get-partner-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trakQrAutomation/actions/get-partner-balance/run', {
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
| `startDate` | date | no | Optional attendee creation start date, inclusive, in ISO 8601 format. |
| `endDate` | date | no | Optional attendee creation end date, exclusive, in ISO 8601 format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendeesCount": 1,
      "eventId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendeesCount` | number | Number of attendees created so far. |
| `eventId` | string | Internal event ID used as correlation ID. |
| `title` | string | Event title. |

## Native endpoint

Through the native Trak Qr Automation API, this operation is `GET /events-partners/balance` (base URL `https://backend.trak.codes/api/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-partner-balance.md) for the provider-specific parameters and requirements.


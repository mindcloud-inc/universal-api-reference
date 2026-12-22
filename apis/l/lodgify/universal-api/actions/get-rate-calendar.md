# Lodgify: Get Rate Calendar

Retrieves a nightly rate calendar from Lodgify.

```
POST https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/get-rate-calendar/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lodgify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/get-rate-calendar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "propertyId": "779887",
    "roomTypeId": "847029",
    "startDate": "2026-03-13",
    "endDate": "2026-03-20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lodgify/actions/get-rate-calendar/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "propertyId": "779887",
      "roomTypeId": "847029",
      "startDate": "2026-03-13",
      "endDate": "2026-03-20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertyId` | number | yes | Property identifier from Lodgify. Example: `779887`. |
| `roomTypeId` | number | yes | Room type identifier from Lodgify. Example: `847029`. |
| `startDate` | string | yes | Start date for the rates calendar. Example: `2026-03-13`. |
| `endDate` | string | yes | End date for the rates calendar. Example: `2026-03-20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calendarItems": [
        {}
      ],
      "rateSettings": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendarItems` | array<object> |  |
| `rateSettings` | object |  |

## Native endpoint

Through the native Lodgify API, this operation is `GET /v2/rates/calendar` (base URL `https://api.lodgify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-rate-calendar.md) for the provider-specific parameters and requirements.


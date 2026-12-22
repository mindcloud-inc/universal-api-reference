# Beds24: List Room Calendar

Retrieves room calendar values from Beds24.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-room-calendar/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-room-calendar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "string",
    "startDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-room-calendar/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "string",
      "startDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | yes | Calendar range end date in YYYY-MM-DD format. |
| `startDate` | string | yes | Calendar range start date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calendar": {},
      "propertyId": 1,
      "roomId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendar` | object |  |
| `propertyId` | number |  |
| `roomId` | number |  |

## Native endpoint

Through the native Beds24 API, this operation is `GET /inventory/rooms/calendar` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-room-calendar.md) for the provider-specific parameters and requirements.


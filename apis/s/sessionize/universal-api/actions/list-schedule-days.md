# Sessionize: List Schedule Days

Retrieves event schedule days from Sessionize.

```
POST https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/list-schedule-days/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sessionize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/list-schedule-days/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endpointId": "jl4ktls0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sessionize/actions/list-schedule-days/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endpointId": "jl4ktls0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endpointId` | string | yes | Sessionize event API endpoint ID from URLs like https://sessionize.com/api/v2/{endpointId}/view/GridSmart. Default: `jl4ktls0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "isDefault": true,
      "rooms": [
        {}
      ],
      "timeSlots": [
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
| `date` | date | Schedule date. |
| `isDefault` | boolean | Whether this is the default schedule date. |
| `rooms` | array<object> | Rooms and sessions for the date. |
| `timeSlots` | array<object> | Time slots for the date. |

## Native endpoint

Through the native Sessionize API, this operation is `GET /api/v2/:endpointId/view/GridSmart` (base URL `https://sessionize.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-schedule-days.md) for the provider-specific parameters and requirements.


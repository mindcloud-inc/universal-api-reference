# Timekit: Get Unavailable Slots

Retrieves unavailable booking timeslots from Timekit.

```
POST https://connect.mindcloud.co/v2/universal/apps/timekit/actions/get-unavailable-slots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timekit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timekit/actions/get-unavailable-slots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timekit/actions/get-unavailable-slots/run', {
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
| `buffer` | string | no |  |
| `from` | string | no |  |
| `length` | string | no |  |
| `outputTimezone` | string | no |  |
| `projectId` | string | no |  |
| `resources[]` | array<string> | no |  |
| `timeslotIncrements` | string | no |  |
| `to` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": "2026-05-07T12:00:00.000Z",
      "resources": [
        {
          "id": "string",
          "name": "Ava Chen",
          "timezone": "string"
        }
      ],
      "start": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | date |  |
| `resources` | array<object> |  |
| `resources[].id` | string |  |
| `resources[].name` | string |  |
| `resources[].timezone` | string |  |
| `start` | date |  |

## Native endpoint

Through the native Timekit API, this operation is `POST /unavailable/slots` (base URL `https://api.timekit.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-unavailable-slots.md) for the provider-specific parameters and requirements.


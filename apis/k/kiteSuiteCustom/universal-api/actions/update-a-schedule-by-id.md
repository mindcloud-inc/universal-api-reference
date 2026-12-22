# Kite Suite: Update a schedule by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-schedule-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-schedule-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "body": {},
    "name": "Ava Chen",
    "timeFrom": "string",
    "timeTo": "string",
    "activeDays[]": [
      "string"
    ],
    "timezone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-a-schedule-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "body": {},
      "name": "Ava Chen",
      "timeFrom": "string",
      "timeTo": "string",
      "activeDays[]": ["string"],
      "timezone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The ID of the schedule to update. |
| `body` | object | yes | Request body |
| `name` | string | yes | The name of the schedule. |
| `timeFrom` | string | yes | Start time for the schedule. |
| `timeTo` | string | yes | End time for the schedule. |
| `activeDays[]` | array | yes | List of active days for the schedule. |
| `timezone` | string | yes | Timezone of the schedule. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "activeDays": [
        "string"
      ],
      "name": "Ava Chen",
      "timeFrom": "string",
      "timeTo": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `activeDays` | array<string> |  |
| `name` | string |  |
| `timeFrom` | string |  |
| `timeTo` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/campaign/schedule/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-a-schedule-by-id.md) for the provider-specific parameters and requirements.


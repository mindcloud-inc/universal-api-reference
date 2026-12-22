# Tailwind: List Timeslots

Retrieves publishing timeslots from Tailwind.

```
POST https://connect.mindcloud.co/v2/universal/apps/tailwind/actions/list-timeslots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tailwind `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tailwind/actions/list-timeslots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tailwind/actions/list-timeslots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Pinterest account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "dayPreference": 1,
      "id": "string",
      "sendAt": 1,
      "timePreference": "string",
      "timezone": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Pinterest account ID. |
| `dayPreference` | number | Day of week where 0 is Sunday. |
| `id` | string | Timeslot ID. |
| `sendAt` | number | Unix timestamp of the next scheduled send. |
| `timePreference` | string | Preferred time in HH:MM format. |
| `timezone` | string | Timezone name. |
| `type` | string | Timeslot type. |

## Native endpoint

Through the native Tailwind API, this operation is `GET /v1/accounts/:accountId/timeslots` (base URL `https://api-v1.tailwind.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-timeslots.md) for the provider-specific parameters and requirements.


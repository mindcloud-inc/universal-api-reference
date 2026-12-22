# Planyo: Do Reservation Action

Performs a reservation action in Planyo.

```
POST https://connect.mindcloud.co/v2/universal/apps/planyo/actions/do-reservation-action/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planyo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/do-reservation-action/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reservationId": 1,
    "action": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planyo/actions/do-reservation-action/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reservationId": 1,
      "action": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reservationId` | number | yes |  |
| `action` | string | yes |  |
| `customData` | string | no |  |
| `comment` | string | no |  |
| `adminId` | number | no |  |
| `isQuiet` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": 1,
      "userText": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | number |  |
| `userText` | string |  |

## Native endpoint

Through the native Planyo API, this operation is `GET /` (base URL `https://www.planyo.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/do-reservation-action.md) for the provider-specific parameters and requirements.


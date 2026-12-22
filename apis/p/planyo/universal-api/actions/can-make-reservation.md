# Planyo: Can Make Reservation

Checks whether a reservation can be made in Planyo.

```
POST https://connect.mindcloud.co/v2/universal/apps/planyo/actions/can-make-reservation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planyo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/can-make-reservation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceId": 1,
    "startTime": "string",
    "endTime": "string",
    "quantity": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planyo/actions/can-make-reservation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceId": 1,
      "startTime": "string",
      "endTime": "string",
      "quantity": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resourceId` | number | yes |  |
| `startTime` | string | yes |  |
| `endTime` | string | yes |  |
| `quantity` | number | yes |  |
| `assignment1` | string | no |  |
| `adminMode` | boolean | no |  |
| `wantsShare` | string | no |  |
| `userId` | number | no |  |
| `userEmail` | string | no |  |
| `excludedReservationId` | number | no |  |
| `returnAvailability` | boolean | no |  |
| `returnPrice` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isReservationPossible": true,
      "isResourceAvailable": true,
      "price": "string",
      "problemTime": "string",
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isReservationPossible` | boolean |  |
| `isResourceAvailable` | boolean |  |
| `price` | string |  |
| `problemTime` | string |  |
| `reason` | string |  |

## Native endpoint

Through the native Planyo API, this operation is `GET /` (base URL `https://www.planyo.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/can-make-reservation.md) for the provider-specific parameters and requirements.


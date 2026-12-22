# Sonderplan: Get Booking Clashes



```
POST https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-booking-clashes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sonderplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-booking-clashes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "end": "string",
    "start": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-booking-clashes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "end": "string",
      "start": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `end` | string | yes | End datetime for clash checking. |
| `start` | string | yes | Start datetime for clash checking. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": 1,
      "id": 1,
      "name": "Ava Chen",
      "start": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | number |  |
| `id` | number |  |
| `name` | string |  |
| `start` | number |  |

## Native endpoint

Through the native Sonderplan API, this operation is `GET /booking/checkclash` (base URL `https://api.sonderplan.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-booking-clashes.md) for the provider-specific parameters and requirements.


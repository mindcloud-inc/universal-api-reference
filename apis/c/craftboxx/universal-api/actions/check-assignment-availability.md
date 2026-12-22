# Craftboxx: Check Assignment Availability

Returns unavailable assignment master data for a date range from Craftboxx.

```
POST https://connect.mindcloud.co/v2/universal/apps/craftboxx/actions/check-assignment-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Craftboxx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/craftboxx/actions/check-assignment-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/craftboxx/actions/check-assignment-availability/run', {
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
| `end` | string | no | The interval end timestamp. |
| `exclude` | string | no | Optional assignment ID to exclude from the availability check. |
| `start` | string | no | The interval start timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "employees": [
        {}
      ],
      "tools": [
        {}
      ],
      "vehicles": [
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
| `employees` | array<object> | Unavailable employees in the requested interval. |
| `tools` | array<object> | Unavailable tools in the requested interval. |
| `vehicles` | array<object> | Unavailable vehicles in the requested interval. |

## Native endpoint

Through the native Craftboxx API, this operation is `GET assignments/check-availability` (base URL `https://api.craftboxx.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-assignment-availability.md) for the provider-specific parameters and requirements.


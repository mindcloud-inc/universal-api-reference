# Testomato: Uptime

Retrieves project uptime data from Testomato.

```
POST https://connect.mindcloud.co/v2/universal/apps/testomato/actions/uptime/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testomato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/uptime/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "start": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/uptime/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "start": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `start` | date | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "daysCount": 1,
      "from": "string",
      "isUptimeEnabled": 1,
      "to": "string",
      "uptime": {},
      "uptimeByDays": [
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
| `daysCount` | number |  |
| `from` | string |  |
| `isUptimeEnabled` | number |  |
| `to` | string |  |
| `uptime` | object |  |
| `uptimeByDays` | array<object> |  |

## Native endpoint

Through the native Testomato API, this operation is `GET /project/:id/uptime` (base URL `https://testomato.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/uptime.md) for the provider-specific parameters and requirements.


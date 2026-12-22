# Makeplans: List Service Slots

Retrieves available service slots from Makeplans.

```
POST https://connect.mindcloud.co/v2/universal/apps/makeplans/actions/list-service-slots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Makeplans `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/makeplans/actions/list-service-slots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serviceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/makeplans/actions/list-service-slots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serviceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serviceId` | number | yes | The Makeplans service ID. |
| `from` | date | no | Start date for slot lookup. Defaults to today. |
| `to` | date | no | End date for slot lookup. Defaults to today. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available_resources": [
        1
      ],
      "formatted_timestamp": "string",
      "formatted_timestamp_end": "string",
      "free": 1,
      "maximum_capacity": 1,
      "timestamp": "2026-05-07T12:00:00.000Z",
      "timestamp_end": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available_resources` | array<number> |  |
| `formatted_timestamp` | string |  |
| `formatted_timestamp_end` | string |  |
| `free` | number |  |
| `maximum_capacity` | number |  |
| `timestamp` | date |  |
| `timestamp_end` | date |  |

## Native endpoint

Through the native Makeplans API, this operation is `GET /services/:serviceId/slots` (base URL `https://{{credentials.accountDomain}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-service-slots.md) for the provider-specific parameters and requirements.


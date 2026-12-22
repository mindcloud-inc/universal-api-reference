# Datadog: Get Downtime

Retrieves a downtime from Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/get-downtime/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/get-downtime/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "downtimeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/get-downtime/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "downtimeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `downtimeId` | string | yes | The ID of the downtime. |
| `include` | string | no | Additional related resources to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "included": [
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
| `data` | object | Downtime record returned by the request. |
| `included` | array<object> | Related resources included by the response. |

## Native endpoint

Through the native Datadog API, this operation is `GET /api/v2/downtime/:downtime_id` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-downtime.md) for the provider-specific parameters and requirements.


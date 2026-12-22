# Cryptolens: Get Web API Log

Retrieves Web API logs from Cryptolens.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-web-api-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptolens `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-web-api-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptolens/actions/get-web-api-log/run', {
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
| `productId` | number | no | Product ID to filter on. |
| `key` | string | no | License key string to filter on. |
| `machineCode` | string | no | Machine code to filter on. |
| `friendlyName` | string | no | Friendly name filter. |
| `states` | string | no | JSON list of integer state codes to filter on. |
| `time` | string | no | JSON interval filter for request time. |
| `limit` | number | no | Maximum number of logs to return. |
| `startingAfter` | string | no | Cursor for logs after the given id. |
| `endingBefore` | string | no | Cursor for logs before the given id. |
| `orderBy` | string | no | Ordering value such as Id descending. |
| `anomalyClassification` | boolean | no | Whether to include anomaly classification details. |
| `v` | string | no | Method version. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "logs": [
        {}
      ],
      "message": "string",
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `logs` | array<object> | List of web API log entries returned by Get Web API Log. |
| `message` | string | Message returned by Get Web API Log. |
| `result` | number | Result code returned by Get Web API Log. |

## Native endpoint

Through the native Cryptolens API, this operation is `GET /api/ai/GetWebAPILog` (base URL `https://api.cryptolens.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-web-api-log.md) for the provider-specific parameters and requirements.


# Langbase: Get Trace



```
POST https://connect.mindcloud.co/v2/universal/apps/langbase/actions/get-trace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langbase/actions/get-trace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "traceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langbase/actions/get-trace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "traceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `traceId` | string | yes | Trace ID to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "documentName": "Ava Chen",
      "documentSize": 1,
      "documentType": "string",
      "duration": 1,
      "id": "string",
      "orgId": "string",
      "output": [
        "string"
      ],
      "parameters": {},
      "tokens": {},
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `documentName` | string |  |
| `documentSize` | number |  |
| `documentType` | string |  |
| `duration` | number |  |
| `id` | string |  |
| `orgId` | string |  |
| `output` | array<string> |  |
| `parameters` | object |  |
| `tokens` | object |  |
| `userId` | string |  |

## Native endpoint

Through the native Langbase API, this operation is `GET v1/traces/:traceId` (base URL `https://api.langbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trace.md) for the provider-specific parameters and requirements.


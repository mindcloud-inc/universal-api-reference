# Logit: Get Stack Diagnostics

Retrieves stack diagnostics from Logit.

```
POST https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-diagnostics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-diagnostics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stackId": "string",
    "page": 1,
    "pageSize": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-diagnostics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stackId": "string",
      "page": 1,
      "pageSize": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stackId` | string | yes |  |
| `component` | string | no |  |
| `level` | string | no |  |
| `searchTerm` | string | no |  |
| `timeRange` | string | no |  |
| `page` | number | yes |  |
| `pageSize` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "logEntries": [
        {}
      ],
      "resultsSkipped": true,
      "totalLogs": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `logEntries` | array<object> |  |
| `resultsSkipped` | boolean |  |
| `totalLogs` | number |  |

## Native endpoint

Through the native Logit API, this operation is `GET /api/stacks/:stackId/diagnostics` (base URL `https://dashboard.logit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stack-diagnostics.md) for the provider-specific parameters and requirements.


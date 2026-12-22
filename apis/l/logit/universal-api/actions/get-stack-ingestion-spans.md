# Logit: Get Stack Ingestion Spans

Retrieves stack ingestion spans from Logit.

```
POST https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-ingestion-spans/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-ingestion-spans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stackId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logit/actions/get-stack-ingestion-spans/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stackId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "avgSpanCount": "string",
      "maxSpanCount": "string",
      "points": [
        {}
      ],
      "receivingData": true,
      "todaysDataSent": "string",
      "todaysSpanCount": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgSpanCount` | string |  |
| `maxSpanCount` | string |  |
| `points` | array<object> |  |
| `receivingData` | boolean |  |
| `todaysDataSent` | string |  |
| `todaysSpanCount` | string |  |

## Native endpoint

Through the native Logit API, this operation is `GET /api/stacks/:stackId/ingestion/spans` (base URL `https://dashboard.logit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stack-ingestion-spans.md) for the provider-specific parameters and requirements.


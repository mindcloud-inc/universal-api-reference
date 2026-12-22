# Bland AI: List Calls

Retrieves calls from your Bland AI account.

```
POST https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/list-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bland AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/list-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blandAI/actions/list-calls/run', {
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
| `fromNumber` | string | no |  |
| `toNumber` | string | no |  |
| `from` | number | no |  |
| `to` | number | no |  |
| `limit` | number | no |  |
| `ascending` | boolean | no |  |
| `sortBy` | string | no |  |
| `startDate` | string | no |  |
| `endDate` | string | no |  |
| `createdAt` | string | no |  |
| `timezone` | string | no |  |
| `updateStartDate` | string | no |  |
| `updateEndDate` | string | no |  |
| `completed` | boolean | no |  |
| `batchId` | string | no |  |
| `answeredBy` | string | no |  |
| `inbound` | boolean | no |  |
| `durationGt` | number | no |  |
| `durationLt` | number | no |  |
| `campaignId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calls": [
        {}
      ],
      "count": 1,
      "status": "string",
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calls` | array<object> |  |
| `count` | number |  |
| `status` | string |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Bland AI API, this operation is `GET /v1/calls` (base URL `https://api.bland.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calls.md) for the provider-specific parameters and requirements.


# Diffbot: Download Enhance Bulkjob Coverage Report

Downloads the coverage report for a Diffbot Enhance bulk job.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffbot/actions/download-enhance-bulkjob-coverage-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffbot/actions/download-enhance-bulkjob-coverage-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bulkjobId": "string",
    "reportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffbot/actions/download-enhance-bulkjob-coverage-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bulkjobId": "string",
      "reportId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bulkjobId` | string | yes | Enhance bulkjob identifier. |
| `reportId` | string | yes | Coverage report identifier. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Diffbot API returns.

## Native endpoint

Through the native Diffbot API, this operation is `GET https://kg.diffbot.com/kg/v3/enhance/bulk/report/{bulkjobId}/{reportId}` (base URL `https://api.diffbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-enhance-bulkjob-coverage-report.md) for the provider-specific parameters and requirements.


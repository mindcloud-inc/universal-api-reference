# Verify550: Download Verification Results

Downloads verification result files from Verify550.

```
POST https://connect.mindcloud.co/v2/universal/apps/verify550/actions/download-verification-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verify550 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verify550/actions/download-verification-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verify550/actions/download-verification-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | Verify550 bulk verification job ID. |
| `categories[]` | array<string> | no | Optional result categories to include in the export. Accepts multiple values in one string, delimited by `,`. |
| `format` | string | no | Export file format. One of: `csv`, `xlsx`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Verify550 API returns.

## Native endpoint

Through the native Verify550 API, this operation is `GET /jobexport/:jobId` (base URL `https://app.verify550.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-verification-results.md) for the provider-specific parameters and requirements.


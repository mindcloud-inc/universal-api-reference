# ID Analyzer: Run a full ID verification scan

Creates a full ID verification scan in ID Analyzer.

```
POST https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/run-a-full-id-verification-scan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ID Analyzer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/run-a-full-id-verification-scan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "document": "string",
    "profile": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/run-a-full-id-verification-scan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "document": "string",
      "profile": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `document` | string | yes | Base64-encoded document image. |
| `profile` | string | yes | KYC profile ID or preset profile alias. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ID Analyzer API returns.

## Native endpoint

Through the native ID Analyzer API, this operation is `POST /scan` (base URL `https://api2.idanalyzer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-a-full-id-verification-scan.md) for the provider-specific parameters and requirements.

